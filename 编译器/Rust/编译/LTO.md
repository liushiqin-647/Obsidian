
四种LTO模式
```rust
pub enum Lto {
    No,
    /// 全 crate 图（跨 crate）ThinLTO，对应 -C lto=thin
    Thin,
    /// 只对当前 crate 内部的多个 CGU 做 ThinLTO，对应默认优化构建
    ThinLocal,
    /// 全 crate 图 fat LTO，对应 -C lto / -C lto=fat / -C lto=yes
    Fat,
}
```



```rust
问题 1：这次 LTO 由谁来做？
├─ 链接器来做（-C linker-plugin-lto，即 linker_does_lto = true）
│    ├─ Thin / ThinLocal：rustc 跳过，返回 No
│    └─ Fat：rustc 仍然自己做，返回 Fat（如果本次是最终产物）
└─ rustc 来做（linker_does_lto = false）
     │
     问题 2：本次编译的产物是最终产物，还是只编 rlib？
     ├─ 只编 rlib（is_rlib = true）
     │    ├─ Thin / Fat：推迟到最终链接，返回 No
     │    └─ ThinLocal：现在就做，返回 Thin
     └─ 最终产物（is_rlib = false）
          ├─ Thin / ThinLocal → 返回 Thin
          └─ Fat → 返回 Fat
```