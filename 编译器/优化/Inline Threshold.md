> [!info] 核心一句话
> `-mllvm -inline-threshold=1050` 是**直接抬高 LLVM 内联器的成本预算**：原本"不划算"的大函数也变成"可以内联"，属于激进调参，必须用 profile/实测兜底。

## 关键术语

| 术语 | 含义 |
|---|---|
| **内联（inlining）** | 把被调函数体直接嵌到调用点，省掉调用开销并打开跨函数优化 |
| **InlineCost** | LLVM 内联器给每个调用点估的"成本分"，低于预算才内联 |
| **icache** | 指令缓存；代码膨胀会让热代码装不下，反而变慢 |
| **PGO** | 先跑程序采集真实执行数据、再据此重新编译的优化方式，见 [[PGO]] |

## 选项与拼写

```bash
-mllvm -inline-threshold=1050     # 正确
-mllvm -inline-threashold=1050    # 错误：threashold 拼错，工具链不认
```

- `threshold` = 阈值/预算，注意没有 `a`。
- 它经 `-mllvm` 透传给 LLVM，落在 `CodeGenOptions::inline_threshold`；老版本 Clang 曾有驱动级 `-inline-threshold=` 别名，新版本统一走 `-mllvm` 更稳妥。
- 打开方式：`clang++ -O2 -mllvm -inline-threshold=1050 ...`

## 内联预算是什么

LLVM 内联器对每个调用点估算一个 **InlineCost**（指令数、栈帧、分支、不可内联因素等），再与预算比较：

```
estimated cost  <  threshold   →  内联
estimated cost  >= threshold   →  保留 call
```

预算不是唯一变量，还会被这些因素修正：

- `inline` / `always_inline` / `noinline` 属性给 cost 加减分
- PGO 热点调用点拿到更高预算（热路径愿意付出代码体积）
- 递归、可变参数函数、跨函数调用等有惩罚项
- `-O` 级别给出基线预算

**基线有多大**：LLVM 主线 `-inlinedefault-threshold` 默认是 **225**；不同 `-O` 级别、不同版本会覆盖（较新的 LLVM 在 `-O3` 对间接调用用到约 621 的更高预算）。所以 **1050 明显高于常规 `-O2`/`-O3` 预算**，大致是把内联闸门放宽 2~5 倍，属于激进档位。以你实际工具链的 `-mllvm -help-hidden` / `InlineCost.cpp` 为准。

## 1050 会带来什么

**收益**

- 原来卡在阈值边缘的中等函数被内联 → 省调用开销、暴露跨函数常量传播与死代码消除
- 与 [[编译器/优化/LTO]] 配合时，预算作用于跨模块调用点，收益面更大
- [[ICP]] / [[WPD|去虚拟化]] 把间接调用变成直调后，这些新调用点才有机会被内联——阈值太低会浪费前面这些优化

**代价**

- 代码膨胀 → icache miss 上升、页错误和加载时间增加；对大程序可能是净负收益
- 寄存器压力、栈帧变大，可能诱发 spill
- 编译时间变长

## 与 PGO / 冷代码的关系

- PGO 下热调用点本来就有额外预算，抬高基线会叠加，热路径可能膨胀得更快；冷路径建议保持保守。
- LLVM 源码注释指出：**显式指定 `-inline-threshold` 后，cold threshold 不再自动从它推导**；如果冷路径行为异常（该冷的没冷下来），需要显式设置 `-inlinecold-threshold`。
- 因此更稳的做法是：**先做 PGO**，让预算按真实频率分配，再小幅上调基线，而不是一上来就 1050。见 [[PGO]]。

## 与其他选项的协同 / 区别

| 搭配 | 效果 |
|---|---|
| `-flto=thin` | 预算作用于跨模块调用点，内联范围从"单文件"扩到"全程序" |
| `-fwhole-program-vtables` / `-fstrict-vtable-pointers` | 先把虚调用变成直调，再靠预算内联 |
| `-profile-summary-cutoff-hot` + ICP（见 [[ICP]]） | ICP 提升出直调 → 内联接手，形成完整链路 |
| `-mllvm -enable-aggressive-inline=true`（openEuler 自定义） | 连源码里的 `__attribute__((noinline))` 都忽略，比单纯抬阈值更激进，谨慎使用 |

## 实操与验证

```bash
# 编译并让 LLVM 打印内联成功的 remark
clang++ -O2 -mllvm -inline-threshold=1050 -Rpass=inline -c app.cpp

# 对比体积（膨胀是否可接受）
size a_before.out a_after.out

# 看某个热点函数是否真的被内联
llvm-objdump -d a.out | less
```

调参建议：

1. 先用默认阈值 + PGO 建立基线
2. 用 `perf` 确认瓶颈是调用开销而非访存（见 [[perf report]]、[[topdown]]）
3. 阶梯式上调（如 400 → 650 → 1050），每档跑同一基准并对比 `cycles / instructions / cache-misses` 与二进制大小
4. 只有少数函数需要强内联时，优先用 `[[clang::always_inline]]` 定点，而不是全局抬高阈值

## 相关笔记

- 总入口：[[编译选项速查]]
- 提供跨模块视野：[[编译器/优化/LTO]]；按真实频率分配预算：[[PGO]]
- 把间接调用变成可内联直调：[[WPD]]、[[ICP]]
- 验证工具：[[perf report]]、[[topdown]]

## 一句话总结

`-inline-threshold=1050` 就是"把内联的成本上限调高约 4 倍"：让更多函数被内联、给去虚拟化和 ICP 铺路，但代价是体积和 icache；**先 PGO、再小步试探**，别把它当万能加速开关。
