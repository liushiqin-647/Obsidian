> [!info] 核心一句话
> **hip12（HiSilicon HIP12 / 鲲鹏 950）**是这份优化配置的目标芯片：`-mcpu=hip12` 一次性打开 SVE2、LSE 等**特性集合**，并选用 **TuneHIP12 调度模型**；它决定了 [[SVE Memcall]] 是否可行、原子操作是否直接用 LSE 单指令（见 [[Outline Atomics]]）。

## 关键术语

| 术语 | 一句话解释 | 与 hip12 的关系 |
|---|---|---|
| **SVE / SVE2** | Scalable Vector Extension，可伸缩向量扩展；向量寄存器宽度运行时确定（128~2048 位），一份代码适配不同宽度。SVE2 补齐整数/位操作等常用指令 | `-mcpu=hip12` 打开它，[[SVE Memcall]] 才能把 memcpy 展开成向量循环 |
| **LSE** | Large System Extension，Armv8.1 引入的硬件原子指令扩展（`ldaddal`、`swpal`、`casal` 等），单指令完成原子操作 | 决定原子操作直接用单指令落地；与 [[Outline Atomics]] 的外联开关无关 |
| **调度模型** | 决定指令如何排序、融合的规则，**不改变可用指令集** | hip12 对应 TuneHIP12，影响最终指令序列 |
| **driver / cc1** | driver 是用户接口（解析 `-mcpu` 等），cc1 是真正干活的编译器前端（消费 `-target-cpu`） | `-mcpu` 会被 driver 翻译成 `-target-cpu` 再传给 cc1 |

## hip12 是谁

- openEuler 文档中的映射：**鲲鹏 950 ↔ `hip12`**（openEuler LLVM 17/18/19/20 支持）；同一表里还有 `tsv110`（鲲鹏920）、`hip09`、`hip10c`、`hip11`
- 上游 LLVM 于 **2026-06 合入初始支持**（[PR #203446](https://github.com/llvm/llvm-project/pull/203446/changes)），GCC 16 也加入了 `hip12` 的 `-mcpu`/`-mtune` 支持
- **特性集合**（来自上游补丁定义）：Armv9.2-A 基线，`SVE / SVE2 / SVEBitPerm / SVEAES / SVE2SM4 / SVE2SHA3`、`LSE`、`BF16`、`DotProd`、`MatMulInt8`、`CRC`、`PAuth`、`RAS/RCPC/RCPC3`、`LS64`、`SPE/ETE/TRBE` 等
- **调度模型**（TuneHIP12）：`CmpBccFusion`、`FuseAES`、`PostRAScheduler` 等，影响指令融合与调度顺序

> [!tip] 版本差异
> 不同工具链对 hip12 的基础架构定义可能不同（例如 DPDK 中把 hip12 配成 `armv8.5-a+crypto+sve`）。这是历史配置差异，**以你正在用的编译器为准**，用 `-###` 看最终传给 cc1 的 feature 列表。

## `-mcpu=hip12` 打开的特性与调度模型

| 层面 | hip12 带来的东西 | 直接受益的本组选项 |
|---|---|---|
| 特性集合 | SVE / SVE2 | [[SVE Memcall]]：memcpy/memset 可展开为内联 SVE 循环 |
| 特性集合 | `FEAT_LSE`（Armv8.1 单指令原子） | 原子操作直接生成 `ldaddal` 等，不需要外联开关（见 [[Outline Atomics]]） |
| 特性集合 | Armv9.2-A / BF16 / DotProd / MatMulInt8 等 | 向量、矩阵类代码有更多指令可选 |
| 调度模型 | TuneHIP12（指令融合、流水线、PostRA 调度） | 影响所有选项生成代码的**最终指令序列** |

```mermaid
flowchart LR
    CPU["hip12"] --> FEAT["特性集合<br/>SVE2 / LSE / BF16 / ..."]
    CPU --> TUNE["TuneHIP12<br/>调度模型"]
    FEAT --> SVE["SVE Memcall 可行"]
    FEAT --> ATOM["原子操作直接用 LSE 单指令<br/>（与外联开关无关）"]
    TUNE --> CODE["最终指令序列更贴合芯片"]
```

## 怎么指定 hip12

### `-mcpu` / `-march` / `-mtune` 的分工

| 选项 | 决定什么 | 典型用法 |
|---|---|---|
| `-march=armv9.2-a+sve` | **能用哪些指令**（架构特性集合） | 跨同架构不同芯片的通用二进制 |
| `-mtune=hip12` | **只调调度/流水线**，指令集不变 | 已知跑在哪款芯片上 |
| `-mcpu=hip12` | **两者都要**：特性集合 + 调度模型 | 目标确定、追求极致性能 |

所以指定 hip12 最贴合的做法是 `-mcpu=hip12`。

### `-mcpu` 与 `--target-cpu`（driver vs cc1）

> [!tip] 一句话区分
> 两者不是并列选项，而是**同一件事的上下游**：`-mcpu` 是给 Clang 驱动（driver）的用户层输入，`-target-cpu` 是驱动翻译之后传给 cc1 / LLVM 后端的底层选项。

**层级关系**

```
你写的：        clang++ -mcpu=hip12 ...
                    │  驱动解析（getCPUName）
                    ▼
实际传给 cc1：  clang -cc1 ... -target-cpu hip12 [-target-feature ...]
                    │
                    ▼
后端 TargetMachine / MCSubtargetInfo 选中 hip12 的指令集 + 调度模型
```

`-###` 可以直接看到这个翻译过程。Clang 源码也印证了这一点：`-mcpu=` 属于 driver 的 `m_Group` 选项，而 `target_cpu` 在 `Options.td` 中标为 **CC1Option**（只供 cc1 使用）；驱动通过 `getCPUName()` 把它展开成 `-target-cpu` 再往下传。

| 维度 | `-mcpu=hip12` | `--target-cpu hip12` |
|---|---|---|
| 层级 | 驱动层（用户写） | cc1 / 后端层（内部用） |
| 谁解析 | Clang driver | cc1 / LLVM（`cl::opt` 单双横线都接受） |
| 额外能力 | `native` 探测、按架构裁决 `-march`/`-mtune` 优先级、把 CPU 传给 LTO 插件（`-plugin-opt=mcpu=`） | 只是"把 CPU 字符串设成 hip12"，没有驱动的那些特化处理 |
| 典型出现位置 | Makefile / CMake / 命令行 | `-###` 输出、`clang -cc1` 直调、`llc` 等工具内部 |
| 建议 | **日常就用它** | 不要手写在构建系统里 |

**容易踩的点**

- `--target-cpu hip12` 和 `-target-cpu hip12` 只是 LLVM 的单/双横线写法差异，语义一样；后端只看最终这个字符串。
- 驱动层的 `-mcpu` 有 `-target-cpu` 做不到的能力：`-mcpu=native` 由驱动探测本机 CPU 再展开成具体值（直接写 `-target-cpu native` 后端不认）；LTO 时驱动还会把 CPU 透传给链接期优化。
- 其他选项走的通道不同，别混：`-march=armv9.2-a+sve` → `-target-feature +sve`；`-mtune=hip12` → `-tune-cpu hip12`。
- **架构相关坑**：AArch64 上 `-mcpu=hip12` = 特性集合 + 调度模型；但 **x86 上 `-mcpu` 传统上只是 `-mtune` 的别名，不打开新指令集**。
- 不要绕过驱动写 `clang -cc1 -target-cpu hip12`：triple、include 路径、标准库都得自己补，只适合调试工具链。

**结论**：日常构建写 `-mcpu=hip12`；在 `compile_commands.json` 或 `-###` 输出里看到 `--target-cpu hip12`，那只是同一件事被驱动展开后的样子，不是另一个需要单独调的选项。

## 实操与验证

```bash
# 看驱动最终传给 cc1 的 target-cpu / target-feature
clang++ -mcpu=hip12 -### -c test.cpp 2>&1 | grep -E 'target-cpu|target-feature'

# 工具链是否认识 hip12
clang++ -mcpu=hip12 -c test.cpp && echo OK

# 查看生成代码是否用到 SVE / LSE
llvm-objdump -d a.out | grep -E 'ldaddal|swpal|whilelo|ld1b|st1b'
```

## 使用前提与坑

> [!warning] 注意
> - 编译器版本太老会直接报 `unknown CPU`；这时退而求其次用 `-march=armv9.2-a+sve+lse -mtune=...`。
> - 用 hip12 编译出的二进制如果在**不支持这些特性的旧机器**上运行，可能直接 illegal instruction；部署前确认目标机器。
> - `-mcpu` 会隐含一批 feature，再手写 `-march`/`-mno-xxx` 可能互相覆盖；用 `-###` 核对最终展开结果，别靠猜。
> - 不要同时指定互相矛盾的 `-mcpu` 与 `-march+features`，除非你明确知道后者的优先级。

## 相关笔记

- 总入口：[[编译选项速查]]
- 建立在 hip12 之上：[[SVE Memcall]]、[[Outline Atomics]]
- 编译器结构背景：[[前端 vs 后端]]、[[中间表示]]、[[编译目标三元组]]、[[指令调度模型]]

## 一句话总结

**hip12（鲲鹏 950）是这份配置的地基**：它决定能用 SVE2/LSE 和如何调度——SVE2 让 [[SVE Memcall]] 可行，`+lse` 让原子操作直接落为单指令（见 [[Outline Atomics]]）；版本和目标机器不匹配时，它也是最容易出问题的选项。
