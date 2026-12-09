> [!info] 核心一句话
> `-fno-plt` = **不再通过 PLT 跳板调用动态库函数，而是直接从 GOT 取函数地址调用**，省掉一次间接跳转和 PLT 代码，代价是失去惰性绑定（启动解析成本上升）。

## 关键术语

| 术语 | 含义 |
|---|---|
| **PLT** | Procedure Linkage Table，过程链接表；一小段跳板代码，负责惰性解析并从 GOT 取地址跳转 |
| **GOT** | Global Offset Table，全局偏移表；存放动态符号真实地址的数据表，由动态链接器运行时填入 |
| **惰性绑定** | 第一次调用时才解析符号的机制；`-fno-plt` 后通常在加载期完成，启动变慢 |

## 传统 PLT 调用 vs `-fno-plt`

调用动态库里的 `foo()` 时，默认生成：

```asm
bl foo@plt          ; 跳到 PLT 表项
# PLT 表项大致是：
ldr x16, [x17, #:got_lo12:foo]   ; 从 GOT 取真实地址
br  x16
```

打开 `-fno-plt` 后，在调用点直接完成取地址 + 调用：

```asm
ldr x16, [x16, #:got_lo12:foo]   ; 直接从 GOT 取地址
blr x16                          ; 少一次跳转
```

openEuler 官方描述一致：传统动态库调用需经过 PLT（过程链接表）跳转，带来额外内存访问和跳转指令；该选项优化为直接使用 GOT 中的函数地址调用，消除 PLT 跳转开销。支持 C/C++，后端 AArch64/X86。

## PLT 与 GOT 分别是什么

> [!info] 一句话
> **GOT（Global Offset Table，全局偏移表）**存放动态符号的**真实地址**，由动态链接器在运行时填入；**PLT（Procedure Linkage Table，过程链接表）**是一小段**跳板代码**，负责第一次调用时触发解析、之后从 GOT 取地址跳转。

| | GOT | PLT |
|---|---|---|
| 本质 | 数据表（`.got` 节，数据段） | 跳板代码（`.plt` 节，代码段） |
| 存什么 | 外部符号的最终地址 | 几条跳转/解析指令 |
| 谁修改 | 动态链接器加载/解析时写入 | 运行时基本不变 |
| 作用 | 让位置无关代码（PIC）间接拿到绝对地址 | 实现惰性绑定（lazy binding）和统一跳转入口 |

**为什么两者都需要**：共享库的加载地址到运行时才确定，代码段又只读且要求位置无关（PIC），指令里不能写死绝对地址。于是链接器给每个外部符号在 GOT 里留一个槽，运行时填入真实地址，代码通过 GOT 间接访问；PLT 则在这层间接访问之上加了一个"第一次调用时去解析符号"的跳板。

一次动态函数调用的完整路径（AArch64，未开 `-fno-plt`）：

```text
调用点   bl foo@plt
  → PLT 表项
      ├─ 首次：跳进 PLT0 → 动态链接器解析 foo → 地址写进 GOT[foo] → 跳到 foo
      └─ 后续：ldr x16, [GOT[foo]] ; br x16 → 跳到 foo
```

打开 `-fno-plt` 后：

```text
调用点   ldr x16, [GOT[foo]] ; blr x16   → 直接到 foo
```

**GOT 依然存在**（地址总得从某处拿），消失的是 **PLT 这层跳板和惰性解析**——这就是"少一次跳转"的来源，也是启动变慢的原因。

> [!tip] 相关概念
> - **惰性绑定（lazy binding）**：默认第一次调用才解析符号；`-fno-plt` 后通常在加载期完成。用 `-z now` / `LD_BIND_NOW` 也能强制立即绑定，但仍走 PLT，与 `-fno-plt` 不是同一件事。
> - **重定位类型**：`JUMP_SLOT`（函数符号，常对应 PLT）、`GLOB_DAT`（数据符号）、`RELATIVE`（模块内地址）。`-fno-plt` 下函数符号的重定位仍在，但不再为这些调用生成 PLT 表项；具体表现随架构/链接器而异，用 `readelf -r` 核对。

## 收益

- 热调用路径少一次跳转，少一次 PLT 入口的 icache 占用
- 动态符号查找不再依赖 PLT 的惰性解析机制，调用延迟更稳定
- 与 `-fvisibility=hidden`（[[WPD]]）叠加：本模块内部符号直接 `bl`，外部符号走 `-fno-plt` 的 GOT 直调，两头都省

## 代价与边界

> [!warning] 注意
> - **惰性绑定失效**：原本第一次调用时才解析符号，现在通常在加载/启动时完成解析 → 启动变慢，尤其动态库多、符号多时。
> - 若调用非常多但都很冷（启动期一次性调用），收益可能抵不过启动开销。
> - 与 `LD_PRELOAD` / 符号拦截、某些 `dlopen` 插件机制的交互需要实测；不要假定所有平台行为一致。
> - 需要链接器配合生成正确的 GOT 重定位；老工具链支持不完整时要验证。

## 与 `-fvisibility=hidden` 的分工

| 机制 | 作用对象 | 结果 |
|---|---|---|
| `-fvisibility=hidden` | 自己编译出来的**内部符号** | 不导出 → 链接器可直接绑定 → 根本不生成 PLT/GOT 调用 |
| `-fno-plt` | 需要调用的**外部动态符号** | 保留 GOT 间接，但绕开 PLT 跳板 |

所以两者是互补的："内部符号不出去，外部符号少跳一次"。

hidden 还是 C++ 去虚拟化的第一步——和 `-fwhole-program-vtables`、`-fstrict-vtable-pointers` 合起来才能把虚调用变成直调，完整分工见 [[WPD]]。

## 实操与验证

```bash
clang++ -O2 -fno-plt -fvisibility=hidden -flto=thin -fuse-ld=lld -o app ...

# 看 PLT 相关节区/重定位是否减少
readelf -S a.out | grep plt
readelf -r a.out | grep JUMP_SLOT
objdump -d a.out | grep '@plt'

# 对比启动时间与稳态性能（启动变慢是否可接受）
hyperfine --warmup 3 './a.out' './a_noplt.out'
```

> [!tip] 判断标准
> 用 `perf` 看稳态热路径里 `bl ...@plt` / `br` 的占比（见 [[perf report]]）；如果本来就没有动态库调用，这个选项基本无效。

## 相关笔记

- 总入口：[[编译选项速查]]
- 互补机制（内部符号不出去）：[[WPD]]
- 验证工具：[[perf report]]

## 一句话总结

`-fno-plt` 把"调用 → PLT → GOT → 函数"缩短为"调用 → GOT → 函数"，适合动态库调用频繁且热的服务程序；代价是启动解析变重，且对纯静态/无外部调用的程序没有意义。
