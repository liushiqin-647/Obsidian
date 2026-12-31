> [!info] 核心一句话
> `-mno-outline-atomics` = **禁止把原子操作降级成对运行时库 `__aarch64_*` 的调用**。它只管"要不要外联"，**不决定用不用 LSE 指令**——用 LSE（`ldaddal`）是目标特性 `+lse`（如 `-mcpu=hip12`）决定的，跟这个开关无关。

## 关键术语

| 术语 | 含义 |
|---|---|
| **原子操作** | 不可分割的读-改-写（如 `fetch_add`、CAS），多线程同步的基础 |
| **LL/SC** | Load-Linked / Store-Conditional，独占加载 + 条件存储 + 失败重试，Armv8.0 的方案 |
| **LSE** | Large System Extension，Armv8.1 起提供的单指令原子扩展（`ldaddal` 等）；由 `+lse` 目标特性决定 |
| **out-of-line atomics（外联原子）** | 把原子操作改写成对运行时库函数 `__aarch64_ldadd4_acq_rel` 的调用，而不是在调用点直接生成指令 |

## 背景：外联原子是为了跨代兼容

如果编译时按 **baseline（无 LSE）** 生成代码，但二进制要同时跑在 v8.0 和 v8.1+ 机器上，编译器可以生成对运行时库的调用：

```asm
bl __aarch64_ldadd4_acq_rel
```

库函数内部通过 HWCAP 检测 CPU 是否支持 LSE：

- 支持 → 走单指令 `ldaddal`
- 不支持 → 回退 LL/SC 循环

好处是**一份二进制跨代兼容**；代价是每次原子操作多一次函数调用（保存参数与链接寄存器、间接跳转、icache 压力）。

> [!tip] 相关链接库
> `__aarch64_ldaddN_*`、`__aarch64_casN_*`、`__aarch64_swpN_*` 等由 `compiler-rt` 或 `libgcc` 提供（见 [LLVM Atomics Guide](https://llvm.org/docs/Atomics.html)）。工具链缺这些符号时会报 `undefined reference to __aarch64_ldadd4_acq_rel`，临时解法之一就是加 `-mno-outline-atomics`。

## 与 `+lse` 的关系（关键）

> [!warning] 别把两件事混为一谈
> 是否生成 LSE 单指令，只看目标有没有 `+lse`；`-m{no-,}outline-atomics` 只决定"要不要包一层 libcall"。LLVM 文档明确写道：AArch64 目标一旦指定了 LSE 指令集，就不会生成 out-of-line 原子调用，直接使用单指令原子操作。

| 编译目标 | 外联设置 | 生成的原子操作 |
|---|---|---|
| `+lse`（如 `-mcpu=hip12`） | 默认 / `-moutline-atomics` | 直接 `ldaddal`，**不产生 `__aarch64_*` 调用** |
| `+lse` | `-mno-outline-atomics` | 同样是 `ldaddal`——开关在这里基本**不起作用** |
| 无 `+lse`（baseline v8.0） | `-moutline-atomics` | `bl __aarch64_ldadd4_acq_rel`，运行时 HWCAP 选 LSE 或回退 LL/SC |
| 无 `+lse` | `-mno-outline-atomics` | 内联 LL/SC 循环 `ldaxr`/`stlxr`，**不是 LSE 指令** |

**结论**：`ldaddal` 是 `+lse` 带来的，不是 `-mno-outline-atomics` 带来的。带 `+lse` 的目标上这个开关冗余；它真正有意义的场景是**无 LSE 的目标**上避免 libcall 开销。

## 这份配置里为什么还写着它

配置里已经有 `-mcpu=hip12`（带 `+lse`），原子操作本来就走 `ldaddal`。所以这里的 `-mno-outline-atomics` 更多是**保险 / 显式声明**：锁死"不外联"这一策略，不受不同发行版默认策略影响（有的系统默认开 outline atomics）。但它**不是** hip12 能生成 `ldaddal` 的原因。

## 什么时候需要 / 不需要

> [!warning] 注意
> - **目标带 `+lse`**：原子指令直接落地，`-mno-outline-atomics` 可有可无。
> - **目标无 `+lse`、但要兼容新旧机器**：保留 `-moutline-atomics`（libcall 运行时检测），不要关。
> - **目标无 `+lse`、确定只跑旧机器、想省 libcall 开销**：加 `-mno-outline-atomics`，代价是 LL/SC 循环，且失去跨代自动适配。
> - 关掉后链接报 `__aarch64_*` 未定义，通常说明版本 / 库不匹配，需检查 compiler-rt / libgcc，而不是继续硬关。

## 验证

```bash
# 看原子操作是 LSE 单指令、LL/SC 循环，还是 libcall
llvm-objdump -d a.out | grep -E 'ldaddal|swpal|casal|ldaxr|stlxr|__aarch64_'
nm -D a.out | grep __aarch64_

# 确认 -mcpu=hip12 确实打开了 +lse
clang++ -mcpu=hip12 -### -c test.cpp 2>&1 | grep -E 'target-feature|target-cpu'
```

## 与其他选项的关系

- `-mcpu=hip12`（[[hip12]]）：提供 `+lse`，这才是原子操作直接生成 `ldaddal` 的原因；与外联开关是两件事
- `-fno-plt`（[[PLT]]）：削减的是普通动态函数调用的 PLT 跳转；外联原子是**原子库函数本身**的调用，对象不同
- `-flto=thin`（[[编译器/优化/LTO]]）：LTO 可能把 libcall 内联，但运行时检测逻辑通常仍在，不能替代 `-mno-outline-atomics`

## 相关笔记

- 总入口：[[编译选项速查]]
- 提供 `+lse` 的目标：[[hip12]]
- 同为削减热路径间接跳转、但对象不同：[[PLT]]
- 链接期优化：[[编译器/优化/LTO]]

## 一句话总结

`-mno-outline-atomics` 只负责"别把原子操作包成 `__aarch64_*` 库调用"；**用不用 LSE 由 `+lse` 决定，和它无关**。在 hip12（`+lse`）上 `ldaddal` 本来就会生成，这个开关是冗余的保险；它真正有用的地方是没有 LSE 的目标。
