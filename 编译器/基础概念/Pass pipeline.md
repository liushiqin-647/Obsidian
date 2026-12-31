> [!info] 这篇讲什么
> 编译器不会把优化写成一个巨型函数，而是拆成几十上百个 **pass**，再由 pass manager 按 IR 层级嵌套，串成 **pipeline**；一次构建里还有中端、LTO、codegen 几条 pipeline 接力。这篇讲这条流水线本身，命令怎么敲见 [[观测 Pass 后的 IR]]。

## 1. pass：最小的变换单元

一个 pass 只做一件事：读 IR、改 IR、交出去。

| pass | 干的事 |
|---|---|
| `instcombine` | 化简指令，`add i32 %x, 0` → `%x` |
| `gvn` | 消除重复计算（全局值编号） |
| `inline` | 把被调函数展开到调用点 |
| `loop-vectorize` | 把循环体改成向量指令 |

pass 有两种角色，pipeline 的调度规则就是围绕它们定的：

| 角色 | 做什么 | 例子 |
|---|---|---|
| transform | 改 IR | `instcombine`、`inline` |
| analysis | 只算不改，结果被缓存复用 | `DominatorTree`、`LoopInfo` |

transform 要先声明自己会用到哪些分析、会保留哪些；改坏了缓存就失效，下一个 pass 再重算。所以"顺序不能随便换"不是风格问题，而是正确性与收益问题。

另外两点决定 pipeline 的形状：

- **粒度不同**：有的 pass 作用在整个 module 上，有的只作用在单个函数或单个循环上。
- **有依赖**：循环优化要先拿到 `LoopInfo`、`DominatorTree`，内联要先有调用图。

## 2. pipeline：把 pass 串成流水线

**pipeline** 是一条有序的 pass 列表：按顺序执行，后一个看到的是前一个处理完的 IR。顺序直接影响结果。

- `-O2` 不是一个开关，而是 LLVM 里一条 pipeline 的名字：`default<O2>`。driver 把 `-O2` 交给 cc1，`PassBuilder` 按这个名字把 pass 列表组装出来。
- pipeline 是一等对象，可以直接写出来交给 `opt`：`opt -passes='default<O2>'`、`opt -passes='function(gvn,instcombine)'`。
- 名字也不是 LLVM 专属：GCC 把 `-O2` 展开成一组 `-f*` 开关、再由 `passes.def` 组装 pass 列表，MSVC 的 `/O2` 又是另一条——三者的"O2"不能互相类比。

## 3. 形状：嵌套的 pass manager

pipeline 不是一个平铺的列表，pass manager 按 IR 的层级组织它们：

```
module
└─ CGSCC（内联在这一层，需要看到调用图）
   └─ function（大多数优化在这里）
      └─ loop（LICM、展开、向量化）
```

分层是跟着 pass 的粒度走的：内联要跨函数看调用图，所以放 CGSCC；循环优化要 `LoopInfo`，所以放 loop；其余大多数在 function 层。

所以 dump 里同一个 pass 名会反复出现几十次：`function(instcombine)` 在每个函数上各跑一遍。读 dump 时先认层级，再看 pass 名。

## 4. 一次构建里有几条 pipeline

pipeline 不是中端专属。同一个程序会经过下面几条（LTO 那条只在开了 `-flto` 时存在），各在**不同时机**处理**不同形态**的代码：

| pipeline | 何时跑 | 处理什么 | 由什么决定 | 详见 |
|---|---|---|---|---|
| 中端优化 | 每编译一个模块就跑一遍 | IR | `-O1`/`-O2`/`-O3` 选预设 | 第 5 节 |
| LTO | 链接期，把各模块合起来再跑一遍 | bitcode / GIMPLE | 是否 `-flto`，full 还是 thin | [[编译器/优化/LTO]] |
| codegen | 最后降到机器码 | IR → 机器指令 | 目标架构与 ABI 为主，`-O` 影响细节 | [[前端 vs 后端]] |

三者的 pass 集合不一样，所以能做的事也不一样：

- **中端**：机器无关优化，语言无关、目标无关，新语言新架构都复用这一套。
- **LTO**：同一个 `-O` 级别的骨架，加上只有全局视野才能做的 pass（函数导入、`WholeProgramDevirt`、全局死代码消除）。所以 `-O2 -flto=thin` 是**两条 pipeline 串联**：编译期按 O2 跑一条（产物是 bitcode），链接期再跑一条。
- **codegen**：指令选择、指令调度、寄存器分配、代码发射，几乎只由目标决定。

`-O` 只决定第一条怎么组装。后两条**不由它选**：LTO 由 `-flto` 触发，codegen 由目标决定；同一个级别会传下去影响它们怎么组装，`-O0` 则给函数打 `optnone`、让中端 pipeline 几乎空转——但不会把 LTO 或 codegen"换成另一条 pipeline"。

## 5. `-O` 只是中端 pipeline 的预设

三档用的是同一条骨架，真实顺序随 LLVM 版本和目标变化：

```text
简化(SROA/EarlyCSE/SimplifyCFG) → 内联 → 循环(LICM/indvars/unroll/vectorize) → 标量(GVN/instcombine) → 收尾
```

| 维度 | `-O1` | `-O2` | `-O3` |
|---|---|---|---|
| 内联 | 小函数、只调用一次的函数 | 小函数 + 调用频次启发式 | 更高预算，更多跨函数内联 |
| 循环 | 基本不动 | 有限度展开 | 展开 / 剥离 / 交换 / 分布、if-unswitch |
| 向量化 | 不做 | SLP；GCC 12 起含循环向量化（`very-cheap`） | 动态成本模型，更愿意生成宽指令 |
| 编译耗时 | 短 | 中 | 长 |
| 代码体积 | 中 | 中 | 偏大 |
| 可调试性 | 好 | 一般 | 差 |

差别只在**哪些 pass 组会跑、内联/展开的阈值、向量化的成本模型**，不是三条完全不同的 pipeline。

- `-O1`：基础标量优化 + 保守内联，编译快、体积稳，适合日常构建。
- `-O2`：补上内联启发式、GVN/PRE、LICM、DSE、尾调用、SLP 和有限展开；不确定就先用它。
- `-O3`：更高内联预算 + 更激进的循环变换 + 动态向量化成本模型；热循环可能更快，大程序可能更慢。

同一条预设，换个条件结果也不一样：

- **成本模型**：同样 `-march=x86-64-v3`，GCC 16.2 的 `-O2` 仍生成标量循环，`-O3` 才出 AVX——两档的阈值和成本模型不同。
- **编译器与版本**：Clang 19 和 GCC 16 的 `-O2` 不是同一套 pass，换版本也可能换结果。
- **目标特性**：`-march=` / `-mcpu=` 决定可用指令；没有 AVX / SVE，向量化 pass 也无从下手，见 [[hip12]]。
- **profile**：PGO 用真实执行数据替换内联、布局上的启发式猜测，见 [[PGO]]。

## 6. 把 pipeline 打出来并验证

```bash
# 每个 pass 后的 IR 打到 stderr，banner 顺序就是执行顺序
clang -O2 -mllvm -print-after-all hello.c -o hello 2> passes.log

# 只看“谁改了 IR”，噪音最小
clang -O2 -mllvm -print-changed hello.c -o hello 2> changed.log

# 绕开 driver，直接在 .ll 上跑一条命名 pipeline
opt -passes='default<O2>' -print-after-all hello.ll -disable-output 2> passes.log
```

第 3 条需要一个未优化的 `.ll`：`clang -O0 -Xclang -disable-O0-optnone -S -emit-llvm hello.c -o hello.ll`（去掉 `optnone`，否则 pass 会全部跳过）。按函数过滤、`-print-before/after`、读 IR 判断"该发生的优化发生了没"，见 [[观测 Pass 后的 IR]]。

两个练习：

```bash
# 练习 1：同一份源码跑三条预设，diff 最终 IR，看从哪一步开始分叉
clang -O1 -S -emit-llvm hello.c -o hello.O1.ll
clang -O2 -S -emit-llvm hello.c -o hello.O2.ll
clang -O3 -S -emit-llvm hello.c -o hello.O3.ll
diff hello.O1.ll hello.O3.ll

# 练习 2：单跑一个 pass，看它到底改了什么
opt -passes='function(gvn)' -print-changed hello.O2.ll -disable-output
```

练习 2 把 `gvn` 换成 `instcombine`、`licm`、`loop-unroll` 再试，就能体会"每个 pass 只干一件事"。没有任何输出也是有效结果：说明这个 pass 在这份 IR 上没找到机会。

## 7. 易错点

> [!warning] 容易踩的点
> - **`-O` 不是"优化总开关"**：它只选中端那条 pipeline；跨模块能力要开 `-flto` 才会在链接期出现，见 [[编译器/优化/LTO]]。
> - **pass 跑了 ≠ 优化发生**：成本模型和代码形态决定它会不会真的动手。比如循环不规整、别名不清、虚调用不封闭时，pipeline 再长也优化不动。
> - **三档不是三条 pipeline**：同一个骨架、不同参数，所以 `-O3` 不保证更快（膨胀、寄存器溢出、icache 都可能反噬）。
> - **命令行顺序有意义**：`-O3 -O2` 等于 `-O2`，最后一个生效。

## 8. 相关笔记

- [[观测 Pass 后的 IR]]：命令手册，怎么看 dump、怎么定位嫌疑 pass
- [[中间表示]]：pass 加工的对象
- [[前端 vs 后端]]：三条 pipeline 各自在整条编译链的哪一段
- [[编译器/优化/LTO]]：链接期那条 pipeline
- [[编译选项速查]]：`-mllvm`、LTO、内联阈值等具体开关
- [[PGO]]：用运行数据替代盲目提级
- [[Inline Threshold]]：`-O3` 更激进的内联预算
- [[clang 与 rustc 编译开关对照]]：同一套 LLVM pipeline，两边怎么传参
- 外部：[LLVM Passes](https://llvm.org/docs/Passes.html)、[GCC Optimize Options](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)、[Compiler Explorer](https://godbolt.org/)
