# 公共接口设计规范

> 适用于公共函数、类和模块接口的设计与重构；HTTP 接口文档的格式要求见 [接口文档规范](api-documentation.md)。

## 设计原则

- 公共接口优先表达外部调用者的意图；参数应对应调用者需要做出的选择。
- 不要仅为内部代码复用而扩大公共接口、暴露内部控制参数或实现细节。需要共享实现时，优先提取私有函数，由公共入口分别委托。
- 是否提取共享实现取决于实际重复和维护收益；不为消除少量重复而强行增加抽象，也不机械地把所有 boolean 参数改成 enum。
- 公共函数之间可以调用；审查重点是公共契约是否合理，而不是是否存在公共函数调用公共函数。

## 内部复用与便捷接口

❌ 如果调用者只需选择两个明确操作，不应为了内部复用，让其中一个公共入口暴露控制开关：

```rust
pub fn foo() {
    bar(true);
}

pub fn bar(frobnicate: bool) {
    // 根据开关执行不同操作
}
```

✅ 两个公共入口表达调用者意图，共享的模式选择留在私有实现：

```rust
pub fn foo() {
    helper(Mode::Frobnicate);
}

pub fn bar() {
    helper(Mode::Transmogrify);
}

enum Mode {
    Frobnicate,
    Transmogrify,
}

fn helper(mode: Mode) {
    match mode {
        Mode::Frobnicate => {
            // 逻辑 A
        }
        Mode::Transmogrify => {
            // 逻辑 B
        }
    }
}
```

便捷接口（shortcut API）是合理例外：提供默认配置的入口可以直接调用可配置的公共入口，两者都服务于外部调用者。

```rust
pub fn connect() {
    connect_with_config(Config::default());
}

pub fn connect_with_config(config: Config) {
    // 建立连接
}
```

## 测试与 Mock

- 不仅为方便 Mock 而扩大公共接口或暴露实现细节；优先替换 I/O 等外部依赖，通过可观察行为验证契约。
- 对稳定性要求较高的公共接口，测试应覆盖默认行为、错误语义及必要的兼容性约束，而不是绑定内部函数的调用关系。
- 其他测试约束见 [通用测试规范](testing-standards.md)。
