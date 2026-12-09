> [!info] 核心一句话
> 这两个选项试图把 `memcpy` / `memset` 的**库函数调用替换成内联的 SVE 循环**，省掉调用开销。**dep_21 核实**：源码里没有任何 `sve-*-mem-call-*` 选项，这两个开关在 dep_21 上会被当作未知参数；想达到类似效果只能靠编译期常量长度、`always_inline`，或移植下游补丁。

## 关键术语

| 术语 | 含义 |
|---|---|
| **SVE** | Scalable Vector Extension，Arm 的可伸缩向量扩展，向量宽度运行时可变（128~2048 位），一份代码适配不同宽度 |
| **谓词（predicate）** | SVE 里标记"哪些向量 lane 有效"的掩码，`whilelo` 按剩余长度生成它 |
| **mem call** | 指 `memcpy` / `memset` / `memmove` 这类标准库函数调用 |
| **VL（vector length）** | 当前 SVE 向量位宽，运行时决定 |

## dep_21 选项核实

> [!warning] 选项不存在
> 全仓库没有任何 `sve-*-mem-call-*` 选项。这两个参数应来自某个下游分支（如 ARM 或华为内部版本），dep_21 未带入。直接写进构建脚本会得到 **unknown argument**，编译失败。

| 你写的选项 | dep_21 情况 | 替代方案 |
|---|---|---|
| `-mllvm -sve-enable-mem-call-inlining=true` | 不存在 | 见下 |
| `-mllvm -sve-expand-mem-call-threshold=64` | 不存在 | 见下 |

可行的替代路径：

1. **长度写成编译期常量**：让后端自己决定是否内联展开（如 `memcpy(dst, src, 64)`）
2. **加 `__attribute__((always_inline))`**：对包装函数强制内联
3. **移植对应补丁**：从你实际使用的下游 LLVM 分支引入这两个选项

## 思路背景：上游相关工作

> [!info] 仅供理解设计思路，不是 dep_21 可用选项
> 这些上游工作说明"把 memcall 展开成 SVE 循环"这个方向确实存在，但不代表 dep_21 有对应开关。

- [RFC: Lower memcpy into SVE load/stores when size is statically unknown but mostly small](https://discourse.llvm.org/t/rfc-lower-memcpy-into-sve-load-stores-when-the-memcpy-size-is-statically-unknown-but-mostly-small/88688)：运行时检查长度，小于阈值走 SVE 内联，否则回退 libc
- [PR #165585: VP-based lowering for memcpy/memmove/memset](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20251027/1766029.html)：可扩展向量架构上的内联展开
- openEuler 提供语义相近的 `-mllvm -inline-memcpy-threshold=<num>`（长度小于阈值走内联版本，0 表示关闭）；这同样不是 dep_21 的选项

## 如果下游工具链支持：大致怎么做

概念形式（以"小尺寸走内联"为例）：

```c
if (len < Threshold) {
    // 内联 SVE 循环：whilelo 生成谓词，ld1b/st1b 搬运
} else {
    memcpy(dst, src, len);   // 回退到高度优化的 libc 实现
}
```

SVE 的向量宽度运行时可变，循环用 `whilelo` + 谓词寄存器控制边界，不需要为每个 VL 编译一份代码。

## 收益（若可用）

- 消除小/中块拷贝的调用开销（参数传递、跳转、返回）
- 避免库函数入口的分支/探测逻辑
- 在 VL 较大的机器上单轮迭代能搬运更多字节；VL 自适应

## 风险与边界

> [!warning] 注意
> - **libc 的 memcpy 通常已高度优化**（如 ARM optimized-routines 的 SVE 版本），内联 SVE 循环未必更快，必须用真实负载对比。
> - **阈值方向不确定**：设错会让最该走库调用的大块拷贝被内联展开，反而变慢。
> - 代码膨胀：每个调用点都可能生成一份内联循环。
> - 对齐与地址空间：`STRICT_ALIGNMENT`、非 16 字节对齐常会阻止内联展开；`memmove`（有重叠语义）在很多实现里不被内联。
> - 依赖 SVE 硬件：需要 `-mcpu=hip12`（[[hip12]]，含 SVE / SVE2），否则选项无意义。

## 验证

```bash
# 先确认选项在你工具链里是否存在
clang -mllvm -help-hidden | grep -i -E 'sve|mem-call|inline-memcpy'

# 若存在，看是否生成内联 SVE 序列，还是仍在调用 memcpy
llvm-objdump -d a.out | grep -E 'whilelo|ld1b|st1b|bl.*memcpy|bl.*memset'

# 确认目标特性包含 SVE
clang++ -mcpu=hip12 -### -c test.cpp 2>&1 | grep sve
```

调参建议：按典型长度分布测（16 / 32 / 64 / 128 / 1KB / 10KB），分别记录 `cycles` 与 `cache-misses`（`perf stat`）；只对收益为正的长度区间保留内联。

## 相关笔记

- 总入口：[[编译选项速查]]
- 提供 SVE 特性与调度模型：[[hip12]]、[[指令调度模型]]
- 验证工具：[[perf report]]、[[topdown]]

## 一句话总结

dep_21 不支持这两条 SVE mem-call 选项；先用编译期常量长度或 `always_inline` 替代，不要把它们写进构建脚本；如确需此优化，先确认你的工具链分支是否包含对应实现。
