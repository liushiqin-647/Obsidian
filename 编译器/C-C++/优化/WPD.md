> [!info] 核心一句话
> 这三个开关是一套组合拳：`-fvisibility=hidden` 让**符号封闭**、`-fwhole-program-vtables` 让**虚表封闭**、`-fstrict-vtable-pointers` 让**类型稳定**，共同把"运行时才知道目标的虚调用"变成"编译期就能证明的直调"。**LTO 要求不同**：`-fwhole-program-vtables` 硬性要求 [[编译器/优化/LTO]]（不开直接报错），`-fstrict-vtable-pointers` 不需要 LTO，单文件编译就生效。

## 关键术语

| 术语 | 含义 |
|---|---|
| **虚表（vtable）** | C++ 多态类的一张函数指针表；对象里有个隐藏指针（vptr）指向它 |
| **虚调用** | 通过 vptr 查表找到实际函数再跳转的间接调用，目标运行时才知道 |
| **去虚拟化（devirtualization）** | 把虚调用证明成唯一目标后改写成直调，从而能内联 |
| **DSO** | 动态共享对象，也就是 `.so` 共享库；外部 DSO 可能带来本程序看不到的子类 / 虚表 |

## 三者分工（含 LTO 要求）

| 选项 | 提供的前提 | 让编译器敢做什么 | 是否需要 LTO |
|---|---|---|---|
| `-fvisibility=hidden` | 符号不会被外部 DSO 覆盖/查找 | 跨模块直接调用、减少 PLT/GOT、缩小动态符号表 | 不需要 |
| `-fwhole-program-vtables` | 虚表不会被外部代码覆盖 | LTO 可证明调用点唯一实现 → 去虚拟化 + 内联 | **硬性要求**：不开 LTO 直接报错（Clang.cpp L7859-7863） |
| `-fstrict-vtable-pointers` | 对象的动态类型在运行期稳定 | 基于类型的别名分析、虚函数调用优化更激进 | **不需要**：代码生成开关，单文件编译生效 |

> [!warning] 别把三者的 LTO 要求混为一谈
> 只有 `-fwhole-program-vtables` 离不开 LTO，而且是**硬性的**——不开 LTO 不是"没效果"，而是**编译直接报错**。`-fstrict-vtable-pointers` 只是控制代码生成的开关，不需要 LTO，单文件编译就能生效。

效果链（前两步与 LTO 无关，第三步才依赖 LTO）：

```
hidden visibility        →  程序边界封闭          （单文件即可）
strict-vtable-pointers   →  类型信息可信          （单文件即可）
        ↓
whole-program-vtables    →  虚表集合封闭          （必须 LTO）
        ↓
LTO 调用图分析  →  唯一目标  →  直调  →  内联 / 常量传播
```

## 用一个例子看懂区别

```cpp
// shape.hpp
struct Shape {
  virtual double area() const = 0;
  virtual ~Shape() = default;
};
struct Circle : Shape {
  double r;
  double area() const override { return 3.14159 * r * r; }
};

// b.cpp（另一个编译单元）
double twice(const Shape* s) {
  return s->area() + s->area();   // 两次虚调用
}
```

**默认情况**下编译器对 `s->area()` 的判断是：

> `s` 可能是 `Circle`，也可能是另一个 `.so` 里的 `Triangle`；`area()` 的实现可能被外部 DSO 覆盖；两次调用之间 `s` 的 vptr 也可能被改写。
> → 只能生成 `ldr vptr → ldr 函数指针 → blr`，查两次表。

三个选项各自**关掉一条不确定性**：

| 选项 | 关掉的不确定性 | 直觉类比 |
|---|---|---|
| `-fvisibility=hidden` | "外部 DSO 能替换我的函数符号" | 锁**符号表** |
| `-fwhole-program-vtables` | "外部 DSO 能定义新子类 / 覆盖虚表" | 锁**虚表集合** |
| `-fstrict-vtable-pointers` | "对象的 vptr 会在运行中偷偷变" | 锁**对象类型** |

**逐步看效果**

1. **只加 `-fvisibility=hidden`**：`Circle::area` 不再导出，模块内部调用不必走 PLT/GOT。但 `s->area()` **仍然是虚调用**——编译器还是不知道 `s` 是不是 `Circle`，也不排除 `dlopen` 进来的插件定义新子类。它只是把边界收干净，为后两条铺路。
2. **加 `-fstrict-vtable-pointers`**（不需要 LTO，单文件生效）：编译器知道两次调用之间没人改 `s` 的 vptr，别名分析可以排除"vptr 被中途改写"，基于类型的优化更激进。
3. **再加 `-fwhole-program-vtables` + LTO**（这里才必须有 LTO）：LTO 看到全程序只有 `Circle` 继承 `Shape`，这条保证外部也没有别的虚表 → 编译器终于能证明 `s->area()` 的唯一目标是 `Circle::area`，改成直调 `bl Circle::area`，甚至内联进 `twice`。

**各自被破坏时会怎样**

- 缺 hidden：外部 DSO 可定义 `Triangle : Shape`，LTO 再聪明也看不到它 → 不敢直调。
- 缺 whole-program-vtables：即使真的只有 `Circle`，编译器默认仍要考虑 `dlopen` 插件 → 不敢证明唯一目标。
- 缺 strict-vtable-pointers：代码用 placement new 把 `s` 指向的对象原地换成 `Triangle` → 第二次 `area()` 目标变了，依赖"类型不变"的优化就会出错。

## 1. `-fvisibility=hidden`

**做什么**：把编译单元里所有符号的默认 ELF 可见性改成 `hidden`，即不导出到动态符号表、不会被其他共享库解析到。

**收益**

- 模块内部调用变成直接调用（不走 PLT/GOT），与 [[PLT]] 互补
- 动态符号表变小、加载更快
- 是 whole-program devirtualization 的必要条件之一：如果虚表/函数对外可见，编译器不能假设没有外部覆盖

**坑**

> [!warning] 注意
> - 需要导出的 API 要显式标注 `__attribute__((visibility("default")))`，或单独编译这些文件、用 version script 控制；忘了标会导致插件/`dlopen` 场景链接/运行失败。
> - 对静态库影响不大；对共享库边界要逐个核对导出清单。

## 2. `-fwhole-program-vtables`

**做什么**：告诉编译器"这些虚表在整个程序中是封闭的，不会有外部模块覆盖"。Clang 会给 vtable 附加 `llvm.wholeprogramdevirt` 元数据，让 LTO 的 WholeProgramDevirt pass 做全程序推导：

- 调用点目标唯一 → 改成直调
- 可以配合类型检查做条件去虚拟化
- 虚表本身也可被裁剪（去掉没人调用的函数指针）

**前提：硬性要求 LTO**

- **不开 LTO 直接报错**，不是"加了没效果"。dep_21 源码依据：Clang.cpp L7859-7863。必须用 `-flto=thin` 或 `-flto=full`（见 [[编译器/优化/LTO]]）。
- 需要 `-fvisibility=hidden` 或等效的封闭性保证
- 不能有动态插件/共享库在运行时覆盖这些虚表；Clang 支持用 blacklist 文件排除有风险的 vtable
- 这是 **Clang 特性**；GCC 没有同名选项（GCC 用 `-fwhole-program` / `-fdevirtualize-at-ltrans` 等近似手段）

**三种场景小结**（共同前提：**必须开 LTO**；不开直接报错，因为没有全程序视野，下面的判断一个都做不了）

| 场景 | 编译器的判断 | 汇编结果 | 收益 |
|---|---|---|---|
| 单子类 | 全程序只有 `Derived` 一个实现 | `b Derived::f`，一条跳转 | 省掉取 vptr + 取函数地址；还能继续内联 |
| 多子类 + 虚函数返回固定值 | 每个实现的结果编译期都能算出来，可直接放进虚表 | `ldur w0, [x8, #-20]`，直接读表 | 连“跳过去执行”都省了 |
| 多子类 + 各自实现不同 | 无法统一成唯一目标或统一结果 | `ldr x8, [x0]` / `ldr x1, [x8]` / `br x1` | 无，等于白开 |

也就是说，它不是开关一开就一定快：只有前两种场景能拿到收益；第三种只是多了 LTO 编译/链接成本。

**验证**

```bash
clang++ -flto=thin -fvisibility=hidden -fwhole-program-vtables \
  -Rpass=wholeprogramdevirt -c a.cpp
llvm-objdump -d a.out | grep 'blr'   # 虚调用是否减少
```

## 3. `-fstrict-vtable-pointers`

**做什么**：给编译器一条更强的前提——对象的动态类型在整个生命周期内（除构造/析构阶段）不会改变，vptr 只会在构造/析构时被写入。基于这条假设：

- 通过基类指针调用时，编译器可以更放心地推断实际类型
- 别名分析能排除"vptr 被中途改写"的可能，从而允许更激进的优化
- 类型轮廓（type profile）与去虚拟化的配合更可靠

**LTO 要求：不需要**

这只是**代码生成开关**，单文件编译就生效，不依赖 LTO。它和 `-fwhole-program-vtables` 是两条独立的路径：前者让类型信息更可信，后者靠 LTO 证明目标唯一。

**坑**

> [!warning] 注意
> - 如果你的代码用 placement new 复用对象、`memcpy` 覆盖带虚函数的对象、或手写修改 vptr，这条前提就被破坏，行为不再受保护。
> - 跨共享库边界的对象要确认构造/析构语义完整。
> - 收益依赖代码形态：虚函数多、继承层次深的项目更明显；纯 C 或无虚函数的代码无效。

## 组合示例

```bash
# 完整链路：全程序视野 + 封闭边界 + 去虚拟化 + 后续内联
# 注意：-fwhole-program-vtables 必须配 -flto=thin；-fstrict-vtable-pointers 可单独用
clang++ -O2 -flto=thin -fuse-ld=lld \
  -fvisibility=hidden \
  -fwhole-program-vtables -fstrict-vtable-pointers \
  -mllvm -inline-threshold=1050 \
  -o app a.cpp b.cpp

# 只想用 strict-vtable-pointers 时，不需要 LTO：
clang++ -O2 -fstrict-vtable-pointers -c a.cpp
```

再加 PGO 时，[[ICP]] 能处理静态证明不了的剩余间接调用，形成"静态去虚拟化 + 动态提升"的闭环。

## 排查清单

| 现象 | 可能原因 |
|---|---|
| 加了 `-fwhole-program-vtables` **直接报错** | 没开 LTO（硬性要求，Clang.cpp L7859-7863）；源码须有 `-flto=thin` / `-flto=full` |
| `-fwhole-program-vtables` 编译通过但没效果 | 链接时不是同一套 bitcode；或有外部可见虚表 / 插件 |
| 虚调用还在 | 目标不唯一；调用点太冷（PGO 下不会强内联）；`-Rpass=wholeprogramdevirt` 看具体原因 |
| 链接/运行报符号找不到 | `-fvisibility=hidden` 隐藏了该导出的 API |
| 行为异常 | 代码破坏了 strict-vtable-pointers 前提（placement new / 手写 vptr 等） |

## 相关笔记

- 总入口：[[编译选项速查]]
- 硬性前提（仅 `-fwhole-program-vtables`）：[[编译器/优化/LTO]]（全程序视野）
- 动态调用侧互补：[[PLT]]
- 静态证明不了的间接调用交给：[[ICP]]；变成直调后的内联：[[Inline Threshold]]

## 一句话总结

`-fvisibility=hidden` 划边界、`-fwhole-program-vtables` 封虚表（**必须配 LTO，否则直接报错**）、`-fstrict-vtable-pointers` 稳类型（**不需要 LTO，单文件生效**）；三者一起用才能把虚调用尽可能变成直调并为 [[Inline Threshold]] 铺路，但别把两者的 LTO 要求搞混。
