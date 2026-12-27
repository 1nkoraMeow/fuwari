---
title: Algodoo Thyme 脚本完全指南（v2.2.4）
published: 2026-12-27
description: 从 Algodoo.exe 逆向、官方 cfg 与 388 个真实场景中整理的 Thyme 语言与场景脚本参考：语法、内置库、实体字段、碰撞回调、zDepth 与常见报错。
tags: [Algodoo, 逆向]
category: 技术
draft: false
---

Algodoo（前身 Phun）里的一切脚本都跑在一门叫 **Thyme** 的自制语言上。它没有正式的语法手册，官方说明散落在安装目录的 `thyme.cfg`、`autoexec.cfg` 和 `README.txt` 的更新日志里，社区教程大多年久失修。这份指南来自对 `Algodoo.exe`（v2.2.4）的逆向分析，配合 388 个真实场景的统计整理而成。

这份指南面向**写场景脚本的人**：不聊解释器实现，只聊「怎么写、写了会发生什么」。

:::note[关于来源标注]
文中每条结论后面都标了出处，方便你判断可信度：

- `【官方】`：安装目录里的 `thyme.cfg`、`autoexec.cfg`、`README.txt` 更新日志；
- `【二进制】`：`Algodoo.exe` 里的报错原文与字符串；
- `【语料】`：388 个真实 `.phz` 场景（旧语料 308 个 + 下载夹 80 个 50M 系列，约 4.3 亿字符）的统计，括号里是出现次数。

个别标为「推断」的条目（比如某些字段的确切含义）建议以游戏内实测为准。
:::

## 0. 一分钟速查

先给急着动手的人一张小抄，后面每一节都会展开。

| 行为 | 写法 |
|---|---|
| 声明 / 赋值 | `x := 1;`  `x = 2;` |
| 条件 | `cond ? { 真分支 } : { 假分支 }` |
| 循环 n 次 | `for(n, (i)=>{ ... })` |
| 函数 | `f := (a, b)=>{ a + b };`（最后一条表达式即返回值） |
| 列表（向量） | `v := [3, 4];`  `v(0)` → 3  `v * 2` → `[6, 8]` |
| 列表拼接 | `[1] ++ [2, 3]` |
| 字符串拼接 / 幂 | `"red" + "ball"` / `2 ^ 10` → 1024 |
| 场景全局变量 | `Scene.my._score := 0;` |
| 动态按名字取变量 | `eval("scene.my._" + color + "d")` |
| 建实体（顶层） | `Scene.addBox { pos := [0, 0]; size := [1, 1] }` |
| 建实体（脚本里） | `scene.addCircle({ pos := [0, 0]; radius := 0.1 })` |
| 碰撞回调 | `onCollide := (e)=>{ e.other._isball ? { ... } : {} }` |
| 每步 / 每帧回调 | `postStep := (e)=>{ ... }`（每仿真步）/ `update := (e)=>{ ... }`（每帧） |
| 按 ID 找实体 | `Scene.entityByID(id)` |
| 按 HSV 设色 | `color = math.HSV2RGB([h, s, v]) ++ [a]` |

## 1. 语言总览

先看官方在 `thyme.cfg` 里怎么定义自己：

> Thyme is the homebrew scripting language in Algodoo/Phun. There are four atom types in thyme: **Int, Float, Bool and String**. These types can then be used to construct aggregate types, such as **Lists**, and **Functions**. Identifiers are declared using operator `:=` and changed using operator `=`. **An identifier is typeless.**

翻译成人话，有几个要点值得先记住：

- **动态类型**：变量不声明类型，随时可以换成别的类型。
- **大小写不敏感**（`README.txt`："Thyme is now case insensitive"）：`Scene.my` 和 `scene.my` 是同一个东西，`colorhsva` 和 `colorHSVA` 也是。
- **一切皆表达式**：`{...}` 是零参内联函数；`for`、`if` 是库函数，不是语法关键字。
- **图灵完备**靠的是 `cond ? a : b` 三元表达式（`README.txt` 原文提到）。
- **执行时机**：启动时先加载 `thyme.cfg`（`for`、`if`、`math.vec` 等库）和 `autoexec.cfg`（`print`/`exit` 别名、按键绑定）→ 打开场景时执行 `scene.phn` 顶层代码 → 仿真中触发实体回调（见[第 12 节](#12-事件回调与实际行为)）。

## 2. 字面量与类型

| 形式 | 例子 | 说明 |
|---|---|---|
| Int / Float | `42`、`3.14`、`1e-3` | 数字；`^` 是幂 |
| 十六进制 / 二进制 | `0x1F`、`0b101011` | 【官方】README |
| Bool | `true` `false` | |
| String | `"hello\n"` | 转义 `\n \t \r \" \\` |
| 原始字符串 | `@"C:\path"` | 不处理转义、可跨行（【二进制】`Consider using @" string literals`；README："C# style string literals"） |
| List | `[1, "a", [2, 3]]` | 可异构、可嵌套；`==` `!=` 可用（README） |
| 特殊值 | `undefined`、`NaN` | |
| 注释 | `// 行注释`、`/* 块注释 */` | |

:::warning[普通字符串不能换行]
普通 `"..."` 里出现换行会直接报错（【二进制】`Newline in string literal`），多行文本请用 `@"..."`。
:::

## 3. 变量与作用域

```thyme
x := 1;       // 声明（同作用域重复 := 报错）
x = 2;        // 赋值
y = 3;        // 未声明直接赋值 → 就近新建（thyme.cfg 里 ret = 0; 就是这么写的）
```

> **直白说**：`:=` 是**第一次定义**，`=` 是**改值**。第 3 行的 `y` 之前没定义过，直接写 `=` 也能跑——Thyme 会就地把它建出来（偷懒少写 `:=` 也行；同作用域里重复 `:=` 会报错，改值请用 `=`）。

| 规则 | 说明 |
|---|---|
| 作用域 | 函数/块内 `:=` 是局部变量，离开作用域失效 |
| 场景全局 | `Scene.my.xxx` 是跨实体、跨帧的全局状态，**随场景存档**（【官方】README："closure Scene.my ... serialized with the scene"）；存档时声明写在场景文件顶部（【语料】） |
| 只读 | 内置命名空间成员不可赋值（【二进制】`Cannot set read-only variable`） |
| 扩展命名空间 | `math.max = (a,b)=>{...}` 允许（`thyme.cfg` 自己就这么加） |
| 重名 | 同作用域重复声明报错（【二进制】`" already declared in this scope`） |

## 4. 运算符

| 优先级（高→低） | 运算符 | 说明 | 示例 |
|---|---|---|---|
| 1 | `f(x)` `v(i)` `a.b` `{...}` | 调用 / 列表下标 / 成员 / 块调用 | `v(0)` `pos(0)` |
| 2 | `^` | **幂**（右结合） | `2^10` → 1024 |
| 3 | `-` `!` | 一元负号 / 逻辑非（【语料】`!` 1628 次） | `!flag` |
| 4 | `*` `/` `%` | 乘除取模；可链式不加括号（README：`4/2*2`） | `n % 2` |
| 5 | `+` `-` | 加、减；`+` 也做字符串拼接 | `"a" + "b"` |
| 6 | `++` | 列表拼接 | `[1] ++ [2,3]` |
| 7 | 自定义中缀 | 如 `..`（官方示例优先级 5） | `1..5` |
| 8 | `<` `<=` `>` `>=` | 比较 | |
| 9 | `==` `!=` | 相等（列表也可用） | |
| 10 | `&&` | 逻辑与（短路） | |
| 11 | `\|\|` | 逻辑或（短路） | |
| 12 | `? :` | 三元（**惰性执行分支块**） | `c ? {a} : {b}` |
| 13 | `:=` `=` | 声明 / 赋值（右结合） | |
| — | `=>` | 函数字面量 | `(a)=>{...}` |
| — | `->` | 间接：右侧必须是函数（【二进制】`foo -> {bar}`） | |

:::tip
这张优先级表是按官方示例和语料归纳出的经验值，**拿不准就加括号**，永远不会错。
:::

**列表逐元素运算**（向量算术）：

```thyme
[3,4] * 2          // [6, 8]
[3,4] + [1,1]      // [4, 5]
[3,4] - [1,1]      // [2, 3]
```

> **直白说**：列表（即向量）做加减乘除时，是**每个分量分别算**——`[3,4] * 2` 就是 x、y 各乘 2，不用自己拆开。`pos`、`vel` 可以直接写 `pos + vel * 0.016` 这种式子。

**自定义中缀**（【官方】`thyme.cfg` 原文）：

```thyme
inclusive_range = (min, max)=>{ min > max ? [] : {[min] ++ inclusive_range(min + 1, max)} };
infix 5 left: _ .. _ => inclusive_range;      // 之后 1..5 → [1,2,3,4,5]
```

> **直白说**：第一行定义递归函数 `inclusive_range(a, b)`：从 a 数到 b，每层把 `a` 接到递归结果前面，凑成列表。第二行把它**注册成 `..` 运算符**（优先级 5、左结合），之后写 `1..5` 就等于调 `inclusive_range(1, 5)`，得到 `[1,2,3,4,5]`。想加自己的运算符就照这个格式写。

语法是 `infix <优先级数字> <left|right>: <模式，_ 为占位符> => <函数名>;`。它按「关键字 + 参数个数」注册、可重载、按优先级匹配（【二进制】`Multiple matching infix functions found`）。

## 5. 控制流

**条件 = 三元 + 块**（没有 `if/else` 语句）：

```thyme
x % 2 == 0 ? { print("even") } : { print("odd") };
x > 0 ? { y = 1 } : {};                 // 没有 else 就写空块
```

> **直白说**：第一行判断 `x` 是不是偶数：是就打印 even，不是就打印 odd。第二行是「只有条件成立才做事」的写法——不成立时执行空块 `{}`，什么也不干。花括号里的代码**只有被选中才会执行**。

:::note
`{...}` 是**零参内联函数**（【二进制】`must be an inline function with zero arguments (i.e.: Scene.addFoo {...} )`），`? :` 只执行被选中的那个块。`if(c, {...})` 也是可用的库函数（【官方】`thyme.cfg`）。
:::

**循环 = `for(n, fn)`**，`i` 从 `0` 到 `n-1`：

```thyme
sum := 0;
for(5, (i)=>{ sum = sum + i });          // 0+1+2+3+4 = 10
```

> **直白说**：`for(5, (i)=>{...})` 把大括号里的代码跑 5 遍，`i` 依次是 0、1、2、3、4。这里每遍把 `i` 加到 `sum` 上，最后 `sum = 0+1+2+3+4 = 10`。

`for` 在 `thyme.cfg` 里就是一个递归函数：

```thyme
for = (n, what)=>{ n <= 0 ? false : { for(n - 1, what); what(n-1) } };
```

> **直白说**：这是 `for` 的「源码」——它本身不是语法，就是用 Thyme 写的递归函数：`n <= 0` 时停下；其余情况先递归跑 `n-1` 次，再调一次 `what(n-1)`。看懂它就知道为什么 `for` 的第一个参数是次数、第二个必须是函数。

Thyme **没有 `while`**。需要条件循环时写递归函数，或用 `for` 加守卫提前空转。

## 6. 函数

```thyme
isEven := (n)=>{ n % 2 == 0 };                     // 最后一条表达式 = 返回值
fact   := (n)=>{ n <= 1 ? {1} : { n * fact(n - 1) } };   // 递归
makeAdder := (k)=>{ (x)=>{ x + k } };               // 闭包
add5 := makeAdder(5);  add5(3)                      // 8
```

> **直白说**：`(n)=>{...}` 是函数字面量，大括号里**最后一条表达式**就是返回值。`isEven` 判断偶数；`fact` 用递归算阶乘（`n<=1` 返回 1，其余情况返回 `n` 乘 `fact(n-1)`）；`makeAdder(5)` 返回一个新函数 `add5`，记住了 `k=5`，`add5(3)` 得 8。

| 特性 | 说明 |
|---|---|
| 返回值 | 函数体块的最后一条表达式 |
| 闭包 | 函数字面量捕获定义处作用域 |
| `f { ... }` | 等价 `f({ ... })`，把块当零参函数传入 —— `Scene.addBox { ... }` 即此语法 |
| 递归 | 支持；深度过大会 `Stack overflow! Please don't make too deep function calls` |
| 参数 | 形参只能是标识符（【二进制】`Argument list must consist of Identifiers`） |

## 7. 列表与向量

```thyme
v := [3, 4];
v(0)                // 3      列表用 () 取下标
string.length(v)    // 2      长度
v * 2               // [6, 8]
[1] ++ [2, 3]       // [1, 2, 3]

math.vec.len(v)     // 5      （thyme.cfg 自带向量库）
math.vec.lenSq(v)   // 25
math.vec.dist([0,0], v)   // 5
```

> **直白说**：`v := [3, 4]` 建了个向量；`v(0)` 取第一个分量（3），`string.length(v)` 取长度（2）；`v * 2` 每个分量乘 2 得 `[6, 8]`；`[1] ++ [2, 3]` 把两个列表拼成 `[1, 2, 3]`。下面三行是 `thyme.cfg` 附带的向量库：`len` 是模长（√(3²+4²)=5），`lenSq` 是模长平方（25），`dist` 是两点距离（`[0,0]` 到 `[3,4]` 也是 5）。

`math.vec.*` 由 `thyme.cfg` 用 Thyme 实现（`math.vec = alloc; math.vec.lenSq = ...`），属于官方脚本库，不算 C++ 内置；启动时加载，所有场景可用。向量就是普通列表：`pos`、`vel`、`color` 都是 `[x, y]` 形式的列表。

`set.insert(list, value)` 是集合式插入：返回插入后的列表，元素已存在时内容不变（【语料】642 次）。常见写法 `set.insert(scene.my._shan, materialname) == scene.my._shan` 用来判断「是否已在集合中」。

## 8. 字符串与动态求值

```thyme
name := "red";
string.length(name)          // 3
name + "ball"                // "redball"
toInt("42") + 1              // 43
toFloat("3.5") * 2           // 7
toString(123)                // "123"
```

> **直白说**：`string.length` 量长度；`+` 把两个字符串粘在一起；`toInt` / `toFloat` 把字符串转成数字（转完才能做算术）；`toString` 反过来把数字变回字符串。

**`eval(str)` 把字符串当代码执行**（【语料】39,771 次），典型用法是动态拼变量名：

```thyme
// 真实场景（TUW）：按 materialname（red/yellow/green/blue/pink）动态读写场景变量
e.other._pdsz < eval("scene.my._" + materialname + "dun") ? {
    eval("scene.my._" + materialname + "dun=scene.my._" + materialname + "dun-e.other._pdsz")
} : {}
```

> **直白说**：`eval("scene.my._" + materialname + "dun")` 先拼出变量名字符串（比如 `"scene.my._reddun"`），再把它当代码执行，等于**按名字去读** `Scene.my._reddun`。第二行同理，拼出一条赋值语句把那个变量减去 `e.other._pdsz`。五种颜色共用一份代码。

相关元函数（【官方】README）：

| 函数/关键字 | 作用 |
|---|---|
| `eval(s)` | 在当前作用域求值字符串 |
| `geval(s)` | 在根作用域求值（"always evaluates in the root scope/closure"） |
| `readable x` | 读实体的「易变」属性（如 `(readable e.other).pos(0)`） |
| `owner` | 表达式属性 `{...}` 里取所属实体的作用域 |
| `entity` | 表达式属性 `{...}` 里取所属实体（取代旧 `owner` 关键字） |

:::caution
`eval` 里拼错的名字**不会报错**，只会得到 `undefined`。真实翻车案例：`_ltwl` 把 `false` 拼成了 `flase`，排查了半天。用 `eval` 时一定仔细核对字符串拼出来的结果。
:::

## 9. 内置命名空间参考

括号里是 388 个场景中的使用次数；`【二进制】` 表示在 `Algodoo.exe` 中能找到该注册名；`【官方】` 表示 README 或 cfg 里明确提到。

### 9.1 `math`（C++ 内置，【二进制】）

`sin` `cos` `tan` `asin` `acos` `atan` `atan2` `sqrt` `log` `log10` `abs` `floor` `ceil` `round` `pow` `mod` `negate` `pi` `toInt` `toBool` `toFloat` `toString`

语料里最常用的几个：`toInt` 98,913、`sin` 13,425、`cos` 13,260、`log` 11,214、`sqrt` 9,732、`pi` 8,058、`mod` 3,208、`atan2` 1,605。`log` / `log10` 分别是自然对数和常用对数（【官方】）。

### 9.2 `math.*` 扩展（【官方】`thyme.cfg` 用 Thyme 写的）

| 成员 | 作用 |
|---|---|
| `math.max(a,b)` / `math.min(a,b)` | 最大/最小 |
| `math.sum(v)` | 列表求和 |
| `math.vec.lenSq(v)` / `math.vec.len(v)` | 长度平方 / 长度 |
| `math.vec.distSq(a,b)` / `math.vec.dist(a,b)` | 距离平方 / 距离 |
| `math.HSV2RGB([h,s,v])` / `math.RGB2HSV` / `math.HSL2RGB` / `math.RGB2HSL` | 颜色空间转换（README 推荐的设色写法：`color = math.HSV2RGB([h,s,v]) ++ [a]`） |

### 9.3 `string`

| 成员 | 说明 | 来源 |
|---|---|---|
| `string.length(x)` | 字符串或列表长度 | 【二进制】【语料】240 |
| `string.Split(s, sep)` | 切分 | 【官方】README |

### 9.4 `Console`

`print(...)`（`autoexec.cfg` 里的别名 `print = {Console.print}`）、`clear`、`fade`、`delay`、`screenSize`、`maxCharacters`（【二进制】）。

:::tip
在 Algodoo 里按 **F10** 打开 Console，可以直接执行 Thyme 代码，这是最常用的调试入口。
:::

### 9.5 `Keys`

`Keys.bind("F12", {System.screenshot})`、`Keys.unbind(...)`、`Keys.isDown(key)`（【官方】【二进制】）。

### 9.6 `System`

| 成员 | 说明 | 来源 |
|---|---|---|
| `System.time` | 时间（秒） | 【官方】 |
| `System.screenshot` / `System.regularScreenshots` | 截图 / 每 N 步截图 | 【官方】README |
| `System.exit` | 退出 | 【官方】 |
| `System.WriteToFile` / `System.ReadWholeFile` | 文件读写 | 【官方】README |
| `System.zDepth` / `System.depth` / `System.vSync` / `System.fullscreen` / `System.resolution` | 图形设置（`config.cfg` 用，**不是**实体的 `zDepth`） | 【官方】README |

### 9.7 `Sim`（`physics::Simulation`，反射对象）

| 成员 | 说明 | 来源 |
|---|---|---|
| `Sim.tick` | 当前仿真步数（`sim.tick % 1800 == 0` 做周期任务） | 【语料】5,256 |
| `Sim.time` | 仿真时间（秒） | 【官方】 |
| `Sim.running` | 是否在运行；`Sim.running = false; App.Step` 单步 | 【官方】`autoexec` |
| `Sim.frequency` | 步频（场景里常见 30 / 60） | 【二进制】【语料】 |
| `Sim.gravity` | 重力 | 【二进制】 |
| `Sim.stepsPerFrame` | 每帧步数 | 【官方】README |
| `Sim.scriptUpdatesEveryStep` | 表达式属性是否每步求值（默认 true；false 时每帧） | 【官方】README |
| `Sim.collideCallbacksEveryStep` | `onCollide` 是否每步调用（默认 true；false 时每帧一次） | 【官方】README |
| `Sim.multipleContactEventPerPair` | 同一对几何体每步可多次 `onCollide`，带冲量信息 | 【二进制】 |
| `Sim.limit*` | 位置/速度硬上限 | 【官方】README |
| `Sim.cables` | 链条缆索求解开关 | 【官方】README |

### 9.8 `Rand`

| 成员 | 说明 | 来源 |
|---|---|---|
| `Rand.Uniform01` | 0~1 随机数（当**属性**用：`rand.uniform01 - 0.5`） | 【语料】12,887 |
| `Rand.direction2D` | 随机单位向量 | 【语料】2,210 |
| `Rand.uniform` / `Rand.uniformR01` | 另两个随机成员（场景里按 `2 * rand.uniformR01 - 1` 用，推断为 0~1 均匀实数） | 【语料】8 / 4 |

### 9.9 `Scene`

| 成员 | 说明 |
|---|---|
| `Scene.my` | 场景全局变量命名空间（可任意读写新字段，随场景存档） |
| `Scene.Camera.zoom` / `Scene.Camera.pan` | 镜头缩放 / 平移（【语料】各 480 次） |
| `Scene.entityByID(id)` | 按 `entityID` 取实体（【语料】41,143 次；README 例：`(Scene.entityByID(21)).color`） |
| `Scene.entityByGeomID(id)` | 按 `geomID` 取实体（【官方】README） |
| `Scene.RemoveEntity(e.other)` | 移除实体（README 例：`onCollide = (e)=>{Scene.RemoveEntity(e.other)}`） |
| `Scene.MakeModern` | 把旧场景的物理设置升级到现代版本（【官方】README） |
| `Scene.addBox`、`addCircle`、`addPolygon`、`addPlane`、`addSpring`、`addHinge`、`addFixJoint`、`addPen`、`addLaserPen`、`addThruster`、`addLineEndPoint`、`addWidget`、`addGroup`、`addLayer` | 创建对象，见[第 11 节](#11-实体参考) |
| `Scene.setBodyAttrib { id := ...; vel3 := [...] }` | 设置刚体属性（【语料】796 次） |
| `Scene.addWater` `Scene.addContact` `Scene.setFilter` `Scene.cloneEntityTo` `Scene.Open` `Scene.SaveAs` | 【二进制】/README |

:::caution[SaveAs 已被禁用]
`Scene.SaveAs` 出于安全考虑被官方禁用了（README："Disabled Thyme command Scene.SaveAs due to security concerns"），别在脚本里依赖它。
:::

### 9.10 `App` / `GUI` / `God` / `Resources` / `SPH`

| 成员 | 说明 | 来源 |
|---|---|---|
| `App.Step` | 单步推进 | 【官方】`autoexec` |
| `App.mousePos` | 鼠标位置 | 【官方】README |
| `App.AddUndoPoint` | 加撤销点（游戏存档点） | 【官方】README |
| `App.FreeUpMemory` | 手动释放内存 | 【官方】README |
| `App.Background.skyColor`、`App.fadeColor`、`App.fadeTranslate`、`App.fadeRotate` | 背景/渐变效果 | 【官方】`autoexec` |
| `App.GUI`、`App.Grid`、`App.GUI.Forces`、`App.HQPolygons`、`App.borders`、`App.maxUndo` | 设置项 | 【语料】/【二进制】 |
| `App.waterColor` | 水的颜色 `[r,g,b,a]`（`App -> { waterColor = [...] }` 与 `app.watercolor = ...` 都出现） | 【语料】852 |
| `GUI.skin.opacity` | 皮肤不透明度（`gui.skin.opacity = 0` 隐藏界面） | 【语料】12 |
| `Tools.DragTool` | 设置块：`Tools.DragTool -> { drawStrength = false; ... }` | 【语料】77 |
| `GUI.Scale`、`GUI.touchSlackDistance`、`GUI.touchSlackTime` | 界面缩放/触控 | 【二进制】 |
| `God.AddCheckbox`、`AddLabeledButton`、`AddSlider`、`AddTexturedButton`、`AddWebBrowser`、`SetGodWidgetPosition` | 教程/菜单 UI 绑定 | 【二进制】 |
| `Resources.ListFonts`、`Resources.reloadTextures` | 资源 | 【二进制】 |
| `SPH.radius`、`SPH.unilateral` | 流体参数 | 【语料】/【二进制】 |

## 10. 场景文件结构（`scene.phn` 顶层）

一个 `.phz` 解压后是 `scene.phn`（UTF-8 带 BOM 的 Thyme 源码）加上 `thumb.png`、`textures/` 和 `checksums.txt`。`scene.phn` 从上到下的结构基本固定：

```thyme
// FileVersion 21
// Algodoo scene created by Algodoo v2.2.4

Scene.my.xxx := ...;        // ① 场景全局变量（存档时写在最前，便于后面引用）

FileInfo -> { title; author; version }        // ② 场景元信息
Sim -> { ... }                                 // ③ 仿真设置（见下表）
Palette -> { ... }                             // ④ 调色板
App -> { ... }                                 // ⑤ 应用/显示设置
Scene -> { gravityRotationOffset; textures; sounds }

Scene.addBox { ... };                          // ⑥ 实体（每个一个块）
Scene.addCircle { ... };
...
Scene.setBodyAttrib { id := 183; vel3 := [...] };   // ⑦ 刚体初始速度等
Scene.addGroup { name := "selected" };              // ⑧ 分组
Scene.addWidget { widgetID := "ScriptMenu"; ... };  // ⑨ 脚本面板
```

> **直白说**：`scene.phn` 就是一份从上往下执行的 Thyme 脚本。开头是注释，下一段是场景全局变量（`Scene.my.*`）；`FileInfo -> {...}`、`Sim -> {...}`、`Palette -> {...}`、`App -> {...}`、`Scene -> {...}` 这几个块用 `->` 一次性给对应对象设一堆属性（重力、步频、配色、背景色等）；往下每个 `Scene.addBox { ... }` 是场景里一个物体，按顺序摆好；末尾的 `setBodyAttrib` 给指定物体补初始速度，`addWidget` 挂上脚本面板。

**`Sim -> { ... }` 里与脚本行为最相关的字段**（来自真实场景）：

| 字段 | 含义 |
|---|---|
| `gravitySwitch` / `gravityStrength` / `gravityAngleOffset` | 重力开关 / 强度（默认 9.8）/ 方向偏移 |
| `airSwitch` / `airFrictionMultiplier` / `airFrictionLinear` / `airFrictionQuadratic` / `airDensity` / `windStrength` / `windAngle` | 空气阻力与风 |
| `frequency` | 步频（场景里 30 或 60；默认 60） |
| `timeFactor` | 时间倍率（慢动作/加速） |
| `legacyMode` | 旧场景物理兼容模式 |
| `collideCallbacksEveryStep` | **`onCollide` 是否每仿真步调用**（true）还是每帧一次（false） |
| `scriptUpdatesEveryStep` | **表达式属性是否每仿真步求值**（true）还是每帧一次（false） |
| `multipleContactEventPerPair` | 同一对几何体每步是否可多次 `onCollide`（true 时事件带冲量信息） |
| `geomAttraction` | 几何体间引力（吸引）开关 |
| `cables` | 链条/缆索求解 |
| `direct_lcp` / `direct_friction` / `directSolveIters` / `solveIter` / `mlcp_tolerance` / `mlcp_maxIter` / `targetPenetration` / `limitAngVel` | 求解器参数（直接法/迭代法） |
| `positionsLast` / `dsFirst` / `dsLast` / `iterativeContactsToo` 等 | 求解顺序开关 |

:::note[小观察]
TUW（The Ultimate War）场景里是 `gravitySwitch = false; airSwitch = false; frequency = 30.0`——一个纯脚本驱动的球赛，重力是关掉的。

下载夹 80 个场景的统计：`frequency` 60(41) / 30(36)，`gravitySwitch` true(41) / false(36)，`airSwitch` false(49) / true(28)，`legacyMode` 全为 2，`collideCallbacksEveryStep`/`scriptUpdatesEveryStep` 全为 true，`multipleContactEventPerPair` 全为 false。
:::

## 11. 实体参考

### 11.1 创建函数与专有字段

| 函数 | 实体 | 专有字段 |
|---|---|---|
| `Scene.addBox` | 方框 | `size := [w,h]` |
| `Scene.addCircle` | 圆 | `radius` |
| `Scene.addPolygon` | 多边形 | `surfaces := [[x,y],...]`、`polyTrans`、`polyMeshResolution`、`forceVertexDrawing` |
| `Scene.addPlane` | 无限平面 | — |
| `Scene.addSpring` | 弹簧 | `constant`、`dampingFactor`、`length`、`lineEndPoint0/1`、`disableCollisions`、`totImp`、`legacyMode`、`allowDirectSolve`、`forceDirectSolve` |
| `Scene.addHinge` | 铰链 | `geom0/1`、`geom0Pos`/`geom1Pos`、`hingeConstant`、`bendConstant`、`bendTarget`、`bend`、`motor`、`motorSpeed`、`motorTorque`、`ccw`、`autoBrake`、`autoBend`、`impulseLimit`、`distanceLimit`、`totImp3`、`legacyMode`、`allowDirectSolve`、`forceDirectSolve` |
| `Scene.addFixJoint` | 固定关节 | `geom0/1`、`geom0Pos`/`geom1Pos`（把两个几何体焊死，【语料】252 次） |
| `Scene.addLaserPen` | 激光笔 | `geom`、`relPoint`、`followGeometry`、`rotation`、`collideWater`、`showLaserBodyAttrib`、`cutter`、`fadeDist`、`maxRays`、`maxCuts`、`velocity`、`legacyMode`、`onLaserHit`（【语料】135 次） |
| `Scene.addThruster` | 推进器 | `geom`、`relPoint`、`followGeometry`、`rotation`、`force`、`size`（【语料】22 次） |
| `Scene.addPen` | 画笔/激光笔 | `geom`、`relPoint`、`followGeometry`、`rotation`、`fadeTime`、`size` |
| `Scene.addLineEndPoint` | 线段端点 | `geom`、`relPoint`、`followGeometry`、`rotation` |
| `Scene.addWidget` | 脚本面板 | `widgetID := "ScriptMenu"`、`entityIDs := [id,...]`、`title`、`pos`、`size`、`visible`、`minimized`、`snappedParentMin`、`snappedParentMax` |
| `Scene.addGroup` | 分组 | `name`、`entityIDs` |
| `Scene.addLayer` | 图层 | `id`、`visible`、`dynamic`、`color` |

```thyme
// 顶层声明式
Scene.addBox {
    pos := [0, 1.5];  size := [2, 1];  density := 2;
    onSpawn := (e)=>{ print("spawn") }
};
// 脚本里命令式（【语料】scene.addCircle 15,214 次）
for(10, (i)=>{ scene.addCircle({ pos := [i*0.5, 0]; radius := 0.1; postStep := (e)=>{ vel = vel * 0.8 } }) });
```

> **直白说**：上半段是「声明式」——直接写 `Scene.addBox { 字段 := 值; ... }`，花括号里就是这个方框的全部属性（位置、尺寸、密度、出生回调）。下半段是「命令式」——在脚本里用 `for` 跑 10 遍，每遍调 `scene.addCircle({...})` 生成一个小圆，每个圆自带 `postStep`：每步把速度乘 0.8（减速）。

下载夹 80 个场景里的新函数写法：

- `Scene.addFixJoint { geom0 := 101; geom0pos := [-0.085, -0.090]; geom1 := 69; geom1pos := [-0.184, -0.162] }`：焊死两个几何体，连接点相对各自几何体；
- `Scene.addLaserPen { geom := 150; relPoint := [7.5, 2.0]; maxRays := 1000; maxCuts := 100; cutter := false }`：挂激光笔（`geom := -1` 独立放置），被照到的物体触发 `onLaserHit`；
- `Scene.addThruster { geom := 306; relPoint := [...]; rotation := -1.57; force := 4.235 }`：沿 `rotation` 方向施加大小 `force` 的推力。

### 11.2 实体字段（含实际行为）

**变换 / 运动**

| 字段 | 说明 |
|---|---|
| `pos` | 位置 `[x, y]`；`pos(0)` 取 x |
| `vel` | 速度 `[vx, vy]` |
| `angle` | 角度（弧度） |
| `angvel` | 角速度 |
| `controllerAcc` / `controllerInvertX/Y` / `controllerReverseXY` | 操控器（方向键控制）的加速度与方向设置 |

**物理属性**

| 字段 | 说明 |
|---|---|
| `density` | 密度（质量 = 密度 × 面积）；`density := +inf` 常用于固定不动的背景/面板（无限质量，按用法归纳） |
| `area` | 面积（只读计算属性，存档时写回；【语料】84,636 次） |
| `friction` | 摩擦系数 |
| `restitution` | 弹性/恢复系数（0 不弹，1 完全弹性） |
| `adhesion` | 粘附 |
| `glued` | 粘在背景上（不参与动力学） |
| `heteroCollide` | 是否与其他碰撞组碰撞 |
| `collideWater` | 是否与液体碰撞 |
| `airFrictionMult` | 空气阻力倍率 |
| `velocityDamping` | 速度阻尼 `[x, y, z]` |
| `inertiaMultiplier` | 转动惯量倍率 |
| `attraction` / `attractionType` | 几何体间吸引力大小/类型 |
| `reflectiveness` / `refractiveIndex` | 激光反射/折射 |
| `materialName` / `materialVelocity` | 材质名（脚本里常按它分支）/ 材质速度 |

**碰撞与生死**

| 字段 | 说明 |
|---|---|
| `collideSet` | **10 位碰撞位掩码（0~1023）**。两个几何体相撞当且仅当 `(a.collideSet & b.collideSet) != 0`（【二进制】`(m_collisionSet->Get() & geom->GetCollideSet()) != 0`）。默认 1；`0` = 不碰任何东西（装饰/文字/面板，语料中 0 出现 27,422 次）；`1023` = 全开；`512` 常给粒子/特效单独一组。下载夹 80 个场景里：`1` 29,051 次、`0` 21,137 次、`31`（=1|2|4|8|16 五组全开）11,022 次、`16` 8,281 次、`512` 7,509 次，另有 `256`/`768`/`784`/`80`/`32`/`33`/`36`/`15`/`17`/`3`/`9`/`64`/`68`/`478`/`502`/`494`/`508`/`511` 等按位组合 |
| `immortal` | 不灭（不会被 `killer` 或清除规则移除） |
| `killer` | **接触即销毁对方**（README："killer geometries, that removes anything they touch from the simulation"）；默认 killer planes 就是世界边界 |
| `timeToLive` | 剩余寿命（`+inf` 永久；**设 0 即销毁**，粒子淡出常用） |
| `entityID` / `geomID` / `body` | 实体 / 几何体 / 刚体编号（`Scene.entityByID` / `entityByGeomID` 用） |
| `resources` | 附加资源列表 |

:::tip[collideSet 怎么选组]
把 `collideSet` 想成 10 个开关位：两个物体**有任意一个共同亮着的位**就会碰撞。想让某组粒子只和同组相撞、不和墙/球纠缠，给它们统一设成 `512` 这类独立的位就行。
:::

**外观与层级**

| 字段 | 说明 |
|---|---|
| `color` | `[r, g, b, a]`，0~1（存档只存 `color`） |
| `colorHSVA` | `[h, s, v, a]`，h 0~360。**不随场景序列化**（README），脚本设色推荐 `color = math.HSV2RGB([h,s,v]) ++ [a]` |
| **`zDepth`** | **绘制深度：数值越大画得越靠前（盖在上面）**。用于重叠时的前后关系：语料中与图形重合的文字标签，标签 zDepth 更高的情况 2901 : 846；TUW 场景里玩家名牌的 zDepth 在 273~276（最上层）；编辑器新建实体默认拿递增的 zDepth；菜单命令 `ScrambleZOrder`（"Re-arrange the z order of all entities"）会重排所有实体的 zDepth；渲染侧 `DepthTagEntities` 按深度做批处理。下载夹 80 个场景里 zDepth 取 0~5008 连续递增（编辑器默认逐个 +1），图形中位数 494、带文字实体中位数 257（文字标签不一定更高，重叠时由具体 zDepth 决定） |
| **`layer`** | 所属图层 id（默认 0）。图层由 `Scene.addLayer { id := 0; visible := true; dynamic := true; color := [...] }` 定义：`visible := false` 隐藏整层；`dynamic` 为动态层。语料里约 98.5% 实体在 layer 0，其它层 id 见过 1~18；下载夹 80 个场景的 107,913 个 `layer` 赋值全部为 0（这批场景不用图层） |
| `texture` / `textureMatrix` / `textureClamped` | 贴图路径 / 纹理矩阵 / 是否钳制 |
| `drawBorder` / `opaqueBorders` / `edgeBlur` / `drawCake` / `borderWidth` | 描边、不透明边框、边缘模糊、画「饼」（扇形）、边框宽度 |
| `protractor` | 是否显示量角器（圆/多边形，存档默认 `protractor := false`；【语料】23,351 次） |
| `text` / `textFont` / `textFontSize` / `textColor` / `textScale` / `textConstrained` | 实体上的文字（`text` 常写成表达式属性，见[第 13 节](#13-表达式属性)） |
| `showVelocity` / `showMomentum` / `showForceArrows` / `ruler` | 调试可视化开关 |

:::warning[两个 zDepth 别搞混]
`config.cfg` 里的 `System.zDepth` 是 OpenGL 深度缓冲的位深，和实体的 `zDepth`（绘制前后顺序）**没有关系**。写脚本想让文字盖在物体上，调的是实体字段 `zDepth`。
:::

## 12. 事件回调与实际行为

| 回调 | 何时触发 | 事件对象 `e` | 来源 |
|---|---|---|---|
| `onSpawn := (e)=>{...}` | 实体被创建时 | — | 【官方】README |
| `onCollide := (e)=>{...}` | 两个几何体**发生接触**时（见下） | `e.other` `e.this` `e.pos` `e.normal` | 【官方】README |
| `postStep := (e)=>{...}` | **每个仿真步之后**（每实体每步） | — | 【官方】README；【语料】26,504 次 |
| `update := (e)=>{...}` | **每帧**（不是每步） | — | 【官方】README（2.1.0） |
| `onClick := (e)=>{...}` | 用户点击该实体（编辑模式） | `e.clickCount` | 【官方】README；【二进制】`Sending OnClick, e.clickCount = ` |
| `onKey := (e)=>{...}` | 每次按键 | — | 【官方】README |
| `onDie := (e)=>{...}` | 实体被销毁（killed）时 | — | 【官方】README |
| `onHitByLaser := (e)=>{...}` / `onLaserHit` | 被激光击中（**仅仿真运行时**） | `e.hsv`、`e.geom`、`e.laser` | 【官方】README；【语料】`onHitByLaser` 84,911 次 / `onLaserHit` 135 次（`addLaserPen` 的字段名是 `onLaserHit`，`GeomEntity` 注册的是 `onHitByLaser`） |

### 12.1 `onCollide` 的实际行为

1. **触发条件**：两个几何体真正接触（`collideSet` 按位与 ≠ 0、几何相交）。只是靠近不触发。
2. **频率**：
   - 默认每个仿真步都调用（`Sim.collideCallbacksEveryStep = true`，新场景默认；旧场景为 false → 每帧最多一次）【官方】
   - 同一对几何体每步默认只回调一次（README："only calling onCollide for one contact per geometry pair per time step"）
   - `Sim.multipleContactEventPerPair = true` → 同一对几何体每步可多次回调，事件里带冲量信息（`impulseN` / `impulseT`）【二进制】
3. **事件对象 `e`**（README 原文："It has an event argument e with members `e.pos`, `e.normal`, `e.other` and `e.this`"）：
   - `e.other`：碰撞的另一方实体（可读它的一切字段：`e.other.pos(0)`、`e.other.entityid`、`e.other.collideset`、`e.other._自定义字段`）
   - `e.this`：自己（等价于当前实体）
   - `e.pos`：接触点
   - `e.normal`：法线，**永远指向 `e.other`**（README："the normal will always point towards the other object"）
   - `e.geom`：事件涉及的几何实体（`onLaserHit` / `onCollide` 里可读写其字段，如 `e.geom._hp = e.geom._hp - ...`、`e.geom.vel = ...`）【语料】
   - `e.laser`：发射激光的激光笔实体（`e.laser.color`，`onLaserHit` 里用）【语料】
   - `e.dt`：`postStep` / `update` 里的时间增量（`vel = vel + _side * (_curve / sim.frequency) * e.dt`）【语料】
4. **实际写法**（TUW 真实代码）：用自定义字段做类型标记 → 守卫链过滤 → 改 `Scene.my` 计数 → 改对方属性 → 生成/销毁粒子：

```thyme
onCollide := (e)=>{
    e.other._isball ? {                                   // 对方是球吗
        collideset == _collideset ? {                     // 同一碰撞组才处理
            eval("scene.my._" + materialname + "dun") == 0 ? {
                eval("scene.my._" + materialname + "=scene.my._" + materialname + "-1");
                _pd2(eval("scene.my._" + materialname + "d"), true, false, false, false)
            } : {}
        } : {}
    } : {}
};
```

> **直白说**：这段是球被撞时的处理逻辑，一层层 `? :` 就是在做「如果……才……」。① `e.other._isball`：撞过来的是球吗？不是就什么都不做（`{}`）。② `collideset == _collideset`：属于同一碰撞组吗？不是就跳过。③ 用 `eval` 拼出该颜色的「护盾值」变量，判断它是否已经为 0。④ 为 0 时：把该颜色的计数减 1、调用 `_pd2(...)` 做后续处理（扣血/生成特效等）。

5. **注意**：
   - 回调里**可以**直接读 `e.other` 的字段；在表达式属性 `{...}` 里读别的实体的易变属性要写 `(readable e.other).pos(0)`【官方】
   - 回调里调 `Scene.RemoveEntity(e.other)` 可直接销毁对方【官方】
   - 被移除的几何体不会再触发 `onCollide`（README 修过的 bug）
   - `e.this` 与直接写实体自身属性等价；`entity` 是表达式属性里取「属性所属实体」

### 12.2 `postStep` 与 `update` 的区别

| | `postStep` | `update` |
|---|---|---|
| 触发频率 | 每个**仿真步**之后（`Sim.frequency` 决定，30/60 次每秒） | 每**渲染帧**（随帧率） |
| 典型用途 | 物理相关的持续更新：推力、计时、检测、生成粒子 | 与帧同步的逻辑：镜头跟随、界面刷新、`_kj` 之类的开关 |
| TUW 里的用法 | 写球赛主循环（`sim.tick % 1800 == 0` 做周期事件） | 改 `Scene.Camera.zoom/pan`、退出逻辑 |

:::note[暂停时谁还在跑]
仿真暂停（`Sim.running = false`）时 `postStep` 不跑，`update` 仍可能每帧跑；想单步推进就写 `Sim.running = false; App.Step`。
:::

## 13. 表达式属性

**写法**：把实体属性赋成一个 `{ 表达式 }` 块，不写固定值。这个块会在每次更新时重新求值，属性值 = 块的结果。

```thyme
// 官方 README 例子：速度永远等于位置的负值 → 弹簧效果
vel = { - pos };

// 官方 README 例子：属性块里用 owner / readable 拿实体位置
color = { p := (readable owner).pos; [p(0), p(1), 1, 1] };

// 真实场景（hide-and-seek.phz）：文字实时显示剩余球数
text = { "剩余球数：" + scene.my.marbles };

// 真实场景：文字实时显示剩余时间
text = { "      " + math.toint(timetolive) };

// 真实场景（50M 系列）：属性块里直接 scene.addBox 生成附属子实体（血条/光效）
_pzcsxs = { scene.addbox({ _entityid := entityid; size := [1, 2]; pos := pos + [math.sin(angle), math.cos(angle)] }) };

// 真实场景（50M 系列）：铰链马达按正弦来回摆
motorspeed = { math.sin(sim.time) * 8 };
```

> **直白说**：`vel = { - pos }` 意思是「速度不写死，每次更新都重新算成 `-pos`」——物体离原点越远就被拉得越用力，像个弹簧。`color = { ... }` 同理：每次取当前实体的位置 `p`，返回 `[p(0), p(1), 1, 1]` 当作颜色。两个 `text = { ... }` 是真实场景用法：每次更新都把 `"剩余球数："` 和 `scene.my.marbles` 拼起来显示，文字跟着变量自动变。最后两段来自 50M 系列场景：`_pzcsxs` 不存数字，每次求值顺手 `scene.addbox` 生成一个带 `_entityid` 标记的小方块，用来做血条、光效这类跟着父实体动的东西（语料 673 次）；`motorspeed = { math.sin(sim.time) * 8 }` 让铰链马达按正弦来回摆（语料 74 次以上）。

| 规则 | 说明 |
|---|---|
| 求值频率 | `Sim.scriptUpdatesEveryStep = true`（默认）→ 每仿真步；false → 每帧【官方】 |
| 作用域 | 块里直接写实体自己的属性名（`pos`、`timetolive`…）即可；`entity` 取所属实体，`owner` 取所属实体作用域【官方】 |
| 读别人 | `(readable e.other).pos(0)` —— `readable` 用于读取易变属性【官方】 |
| 常见用法 | `text` 显示动态文本、`color` 动态改色、`angle`/`vel` 做联动、属性块里直接 `scene.addBox` 生成附属实体（血条/光效，语料 673 次） |
| 注意 | 属性块别写死循环/重计算；会被高频调用（每步或每帧） |

:::warning
表达式属性块是高频求值的：每步（默认 60 次/秒）或每帧都会重算一遍。在里面做重计算、递归，很容易把帧率拖垮。
:::

## 14. 常用写法（Idioms，全部摘自真实场景）

```thyme
// ① onCollide 守卫链（见 §12.1）
onCollide := (e)=>{
    e.other._isball ? {
        collideset == _collideset ? { ... } : { ... }
    } : {}
};

// ② 一次性初始化：sim.tick == 0
sim.tick == 0 ? { scene.my._yellowhdpos = [0, 0] } : {};

// ③ 周期任务：每 1800 步（30 秒 @60Hz）
sim.tick % 1800 == 0 ? { ... } : {};

// ④ 脚本里批量生成粒子
for(10, (i)=>{
    scene.addCircle({
        pos := pos;  radius := (Rand.Uniform01 + 1) / 10;
        vel := Rand.direction2D * (Rand.Uniform01 + 1) * 4;
        postStep := (e)=>{ vel = vel * 0.8; radius = radius - 0.005; radius < 0.005 ? { timeToLive = 0 } : {} }
    })
});

// ⑤ eval 动态数据表
eval("scene.my._" + materialname + "dun")

// ⑥ 实体自更新（每步）
postStep := (e)=>{ vel = vel * 0.99; pos = pos + vel * 0.016; angle = angle + angvel };

// ⑦ 按 ID 找实体
target := Scene.entityByID(Scene.my._greenkjballentityid);

// ⑧ 属性分量重建（改色/改位置）
colorhsva = [colorhsva(0), colorhsva(1), colorhsva(2), 0];
pos = pos + [0, 0.1];

// ⑨ 表达式属性：动态文字
text = { "剩余球数：" + scene.my.marbles };

// ⑩ 给实体打标记，别人读
Scene.addCircle { entityID := 42; _isball := true; _pdsz := 5 };
// 另一个实体：e.other._isball ? { ... e.other._pdsz ... } : {}
```

> **直白说**：这 10 段各是一句话能说明白的套路：① 碰撞回调里层层判断「对方是谁、是不是同组」；② 只在第 0 步做一次初始化；③ 每 1800 步（60Hz 下 30 秒）做一次周期任务；④ 一次性生成 10 个会减速、缩小、消失的粒子；⑤ 用 `eval` 按材质名拼出对应变量；⑥ 每步自己更新速度、位置、角度；⑦ 按 ID 拿到另一个实体；⑧ 把颜色的第 4 个分量（透明度）改成 0，位置往上挪 0.1；⑨ 文字自动显示剩余球数；⑩ 给实体打上 `_isball` 等自定义标记，别的实体在碰撞时靠 `e.other._isball` 认出它。

## 15. 报错速查

下面这些报错原文都来自 `Algodoo.exe` 的字符串表（【二进制】），按「现象 → 原因 → 解决」整理：

| 报错 / 现象 | 原因 | 解决 |
|---|---|---|
| 变量得到 `undefined` | 拼写错；`eval` 里名字拼错 | 检查大小写与下划线（真实案例：`flase`） |
| `Variable "..." already declared in this scope` | 同作用域重复 `:=` | 改用 `=` |
| `Cannot set read-only variable` / `Cannot re-declare read-only variable` | 给内置成员赋值 | 别改 `math.pi` 之类 |
| `Function call applied to non-function:` | 把非函数当函数调用 | 检查是否漏了 `:=` 或名字错 |
| `List index out of bounds` / `Bad index in list:` | `v(i)` 越界 | 先 `string.length(v)` 判断 |
| `Too few arguments to infix function` | 自定义中缀参数不足 | 按模式传参 |
| `Multiple definitions of same infix function` / `Multiple matching infix functions found` | 中缀重名/歧义 | 换优先级或去重 |
| `Newline in string literal` | 普通字符串换行 | 改 `@"..."` |
| `Stack overflow!` | 递归过深/死循环 | 加终止条件 |
| `Bad right hand side of assignment` | 赋值右侧非法 | 检查表达式 |
| `Bad indirection (->)` | `->` 右边不是函数 | 写 `foo -> {bar}` |
| `Bad variable name: "` | 变量名非法 | 只用字母数字下划线 |
| `Expected boolean, got` | 该给布尔的地方给了别的 | 用比较表达式 |
| `Expected vector of length` | 向量长度不对 | 检查 `[x, y]` |
| `Entity PostStep error:` / `Entity::OnCollide event` | 回调里抛异常 | 看 Console 里的完整报错行 |

### `[BAD]` 是怎么来的

在 Script Menu 里看到属性值显示成 `[BAD]`，这代表 Thyme 的**求值失败值**，和场景损坏无关。解释器里有一个专门表示「坏对象 / 错误对象」的值（`BadObject` / `ErrorObject`），某个表达式算不出来时就会落到它上面，脚本面板把它显示成 `[BAD]`[^bad]。

常见诱因：

- 访问了 `undefined` 的成员或下标（比如 `eval` 拼错名字、列表越界）；
- 类型对不上（拿字符串做算术、把非函数当函数调）；
- 表达式属性块里引用了不存在的实体或字段。

排查方法：打开 Console（F10），里面会有对应的 `Failed to evaluate:` 或回调报错原文，按上面的速查表对号入座即可。

### 记忆体溢位（OutOfMemory）是怎么来的

中文界面里的「记忆体溢位」对应语言文件 `data/language/简体中文.cfg` 第 148 行的 `OutOfMemory`（英文版原文："Out of memory! Save your scene (as .phn if you cannot save it as .phz) and restart Algodoo!"）。它来自底层 C++ 的 `std::bad_alloc`——**内存分配失败**，不是脚本语法错误。

典型原因：

- 实体/粒子数量太多（尤其是 `postStep` 里无节制地 `scene.addX`）；
- 列表越滚越大、递归没有终止条件；
- 撤销历史占满内存（`App.maxUndo` 相关）。

应对办法：

- 先按提示保存场景，能存 `.phz` 就存 `.phz`，存不了就存 `.phn`，重启 Algodoo；
- 脚本里调用 `App.FreeUpMemory` 手动释放（【官方】README）；
- 给生成实体的循环加上限和生命周期（`timeToLive`），别让粒子只生不死；
- 调低 `App.maxUndo`，减少撤销历史占用。

## 16. 调试与性能

- **调试**：按 F10 打开 Console，直接敲 Thyme 代码；`print(...)` 输出；`System.time` 测耗时；出错时 Console 会给出报错原文（对照[第 15 节](#15-报错速查)）。
- **性能**：
  - `postStep` 每个实体每步都会调用——别放重活；用 `sim.tick % N == 0` 降频。
  - `update` 每帧调用（帧率越高越频繁），只放与帧相关的逻辑。
  - `Sim.collideCallbacksEveryStep = false` 可把 `onCollide` 降到每帧一次；不需要冲量信息时别开 `multipleContactEventPerPair`。
  - `Sim.scriptUpdatesEveryStep = false` 可把表达式属性降到每帧求值。
  - `eval` 拼变量名有解析成本（语料 39,771 次说明可接受，热路径可换显式分支）。
  - 大量生成实体用 `for` + `scene.addX({...})`；别在 `postStep` 里无节制生成。
  - `Sim.running = false` 时 `postStep` 不跑，适合做暂停菜单。
  - 内存紧张时用 `App.FreeUpMemory`【官方】。

## 17. 数据来源

| 来源 | 内容 |
|---|---|
| `thyme.cfg`（官方） | 语言定义、`for`/`if`/`inclusive_range`/`math.max/min/sum/vec` |
| `autoexec.cfg`（官方） | `print`/`exit` 别名、按键绑定、`clamp`/`lerp`、`App.fade*` 示例 |
| `README.txt`（官方更新日志） | 回调列表、`onCollide` 事件成员、`Sim.*` 开关、`readable`/`owner`/`entity`、`geval`、表达式属性例子、`System.*`、`Scene.*` 新命令、二进制字面量等 |
| `Algodoo.exe` 字符串/RTTI | 报错原文、`collideSet` 按位与判断、`multipleContactEventPerPair` 说明、`e.clickCount`、`ScrambleZOrder`、`DepthTagEntities`、`impulseN/impulseT` |
| 308 个旧 `.phz` + 80 个下载夹场景（共 388 个，约 4.3 亿字符） | 字段/事件/内置成员使用频次、`zDepth` 与文字标签关系、`collideSet` 取值 0~1023、`layer` 分布、表达式属性实例；下载夹 80 个 50M 系列场景补充了 `addFixJoint`/`addLaserPen`/`addThruster`、`e.geom`/`e.laser`/`e.dt`、`protractor`、`area`、`set.insert`、`Rand.uniform*`、`App.waterColor`、`Sim` 开关分布、属性块里 `scene.addBox` 等，均已并入前文对应章节 |

> 标注为「推断」的条目（如个别字段含义）请以 Algodoo 内实测为准。统计口径提示：存档里实体默认带一批空回调（`onSpawn/onClick/onKey/onDie/postStep/update/onHitByLaser := (e)=>{}`）与 `colorHSVA`/`color`/`area`/`geomID`/`body` 等字段，频次统计包含这些序列化默认值；下载夹 80 个场景另有 2 组重复文件（`50M55标准淘汰赛 (1).phz`、`快速抽球 (1).phz` 各与原件相同），统计未去重。

Algodoo 的脚本系统比看上去强大得多——没有 `while`、没有 `if` 语句，靠三元表达式和闭包照样能写出完整的球赛 AI。祝你在 Algodoo 里玩得开心喵～

[^bad]: `[BAD]` 的显示含义参考了 B 站教程文章 [cv31149411](https://www.bilibili.com/read/cv31149411)，结合 `Algodoo.exe` 内的错误对象类型与 `data/language` 语言文件核对。
