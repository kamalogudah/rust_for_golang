# 6. Enums and pattern matching

Go commonly models alternatives with constants, interfaces, or a struct with several optional fields. Rust enums can carry differently shaped data in each variant, and `match` checks that all variants are handled.

```rust
#[derive(Debug)]
enum Event { Connected, Message(String), Disconnected { reason: String } }
fn describe(event: Event) -> String {
    match event {
        Event::Connected => "connected".into(),
        Event::Message(text) => format!("message: {text}"),
        Event::Disconnected { reason } => format!("disconnected: {reason}"),
    }
}
fn main() { println!("{}", describe(Event::Message("hi".into()))); }
```

`Option<T>` is either `Some(T)` or `None`: callers must handle absence. Go's `(value, ok)` convention is a useful comparison, but `Option` is a single typed value and composes with other APIs. `if let Some(value) = option` is convenient when only one variant needs attention. Matching by value can move fields; use `match &value` to borrow instead.

**Exercise:** Define `enum Command { Add(String), List }` and write an exhaustive match. Add a variant and observe the compiler identify the missing case.
