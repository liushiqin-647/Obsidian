> [!info] 核心一句话
> ICP（Indirect Call Promotion）= 根据 profile 把最热的间接调用改写成"比较 + 条件直调"，直调随后可被内联。**dep_21 核实**：没有 `-profile-summary-cutoff-hot-icp` 这个选项；收紧判热门槛用 `-profile-summary-cutoff-hot`，调 ICP 相对热度用 `-sample-profile-icp-relative-hotness`。

## 关键术语

| 术语 | 含义 |
|---|---|
| **ICP** | Indirect Call Promotion，间接调用提升：把间接调用改写成"比较 + 条件直调"的优化 |
| **间接调用** | 目标地址到运行时才确定的调用（C++ 虚调用、C 函数指针），CPU 难预测、编译器看不到目标 |
| **profile summary** | PGO 采集的执行计数汇总；hot / 冷按 count 分位判定 |
| **hot 百分位** | 第 99% 分位 ≈ top 1% 的 count 算热；数值越大门槛越高、越少的点算热 |

## 原理：间接调用为什么慢

```cpp
obj->vtable->run(obj);     // C++ 虚调用
fp(arg);                   // C 函数指针
```

编译后是间接跳转：硬件难以预测目标 → 分支预测失败惩罚 + 编译器看不到目标 → 无法内联、无法做跨函数优化。

ICP 用运行数据找出这个调用点最常落到哪个目标，生成守卫：

```c
// 优化前
fp(x);

// 优化后（概念形式）
if (fp == HotTarget)
    HotTarget(x);   // 直调 → 可内联、可预测
else
    fp(x);          // 兜底，保留原间接调用
```

收益有两层：

1. 减少间接分支预测失败
2. **更关键**：把间接调用变成直调，打开内联和过程间优化的空间（见 [LLVM DevMtg 2015 幻灯片](https://www.llvm.org/devmtg/2015-10/slides/Baev-IndirectCallPromotion.pdf)）

## dep_21 选项核实

> [!warning] 重要更正
> `-mllvm -profile-summary-cutoff-hot-icp=999990` 在 dep_21 源码中**不存在**。仓库里只有 `-profile-summary-cutoff-hot`（默认 990000）和 `-profile-summary-cutoff-hot-cold`（999999）。

可用的替代方案：

| 目的 | 参数 | 依据 |
|---|---|---|
| 收紧全局判热门槛 | `-mllvm -profile-summary-cutoff-hot=999990` | 源码存在，语义与原意图一致 |
| 调 ICP 的相对热度 | `-mllvm -sample-profile-icp-relative-hotness=25` | SampleProfile.cpp L231 |

### 参数语义

profile summary 里记录了所有执行的 count。LLVM 用**百分位**定义 hot：

```
isHotCountNthPercentile(P, C): C ≥ 达到第 P 百分位所需的最小 count
```

- `-profile-summary-cutoff-hot` 默认 **990000（99%）**，即约 top 1% 的 count 被视为 hot
- 设成 **999990 = 99.999%**，只有约 **top 0.001%** 的调用点算 hot → 更保守、覆盖更少但更精准

> [!warning] 方向别搞反
> 这是**百分位**，数值越大 → 门槛越高 → 被判定为 hot 的调用点**越少**，不是"超过多少次算热"的绝对计数。

## 生效前提

> [!warning] 必须有 profile
> 没有 PGO / AutoFDO 数据就没有 profile summary，ICP 无的放矢。

```bash
clang++ -O2 -fprofile-instr-generate -o app.train ...
./app.train < 代表性负载
llvm-profdata merge -o app.profdata default.profraw
clang++ -O2 -fprofile-instr-use=app.profdata \
  -mllvm -profile-summary-cutoff-hot=999990 \
  -mllvm -sample-profile-icp-relative-hotness=25 ...
```

> [!warning] LTO 下的 `-mllvm` 陷阱
> `-mllvm` 是给 cc1（编译前端）的参数。开 `-flto=thin` 后，大量内联发生在**链接阶段**的 LTO 后端。只在编译命令写 `-mllvm`，链接那一遍可能拿不到这些值。**编译和链接两处都带同样的 `-mllvm`**，或通过 `-Wl,-mllvm,...` 传给链接器。

其他前提：

- 目标函数必须有定义可见；跨模块目标在 LTO 下 ICP 能力更强（[[编译器/优化/LTO]] 的摘要信息能反哺 ICP）
- 具体可用选项用 `-mllvm -help-hidden` 和 `-Rpass` remark 确认

## 与"静态去虚拟化"的区别

|  | ICP | [[WPD\|Whole-program devirtualization]] |
|---|---|---|
| 依据 | 运行时 profile（真实目标及次数） | 静态全程序分析（证明唯一实现） |
| 前提 | PGO 数据 | `-fwhole-program-vtables` 硬性要求 LTO + hidden visibility；`-fstrict-vtable-pointers` 不需要 LTO（见 [[WPD]]） |
| 覆盖 | 运行中确实出现过的目标 | 编译器能证明的目标 |
| 副作用 | 生成守卫代码、可能膨胀 | 直接改写成直调，无守卫 |

## 相关优化

- **vtable 比较**：除了比较函数指针，还可以比较 vptr / 虚表地址，把 vtable load 移出关键路径（见 [RFC: Dynamic Type Profiling](https://discourse.llvm.org/t/rfc-dynamic-type-profiling-and-llvm/74600)）
- **ICP 候选数**：`-icp-max-num-vp-candidates` / `-icp-cutoff` 等控制每个调用点最多提升几个目标
- 与 [[Inline Threshold]] 联动：提升出来的直调要跨过内联预算才能真正内联

## 实操与验证

```bash
clang++ -O2 -fprofile-instr-use=app.profdata \
  -mllvm -profile-summary-cutoff-hot=999990 \
  -mllvm -sample-profile-icp-relative-hotness=25 \
  -Rpass=pgo-icp -c app.cpp
# remark 中出现 "Promoted ... with count ..." 说明生效

llvm-objdump -d a.out | grep -E 'blr|br |cbnz'
```

调参顺序：

1. 先跑默认 990000，记录性能和体积
2. 若代码膨胀 / icache miss 明显，上调到 999000 / 999990 收紧 hot 集合
3. 完全没效果时，先确认 profile 已加载、目标函数可见、选项名在你工具链里存在

## 相关笔记

- 总入口：[[编译选项速查]]
- 前提（提供 profile）：[[PGO]]
- 静态去虚拟化对照：[[WPD]]；LTO 视野：[[编译器/优化/LTO]]
- 后续内联：[[Inline Threshold]]

## 一句话总结

dep_21 里没有 `-profile-summary-cutoff-hot-icp`：用 `-profile-summary-cutoff-hot=999990` 收紧判热门槛、`-sample-profile-icp-relative-hotness=25` 调 ICP 相对热度；**没做 PGO 就别加**，开 LTO 时记得编译和链接两头都带 `-mllvm`。
