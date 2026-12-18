# 3. Values, types, and strings

Bindings are immutable by default. `let mut count = 0;` permits reassignment; `let count = count + 1;` instead creates a new binding through shadowing. This is different from Go's short declaration, which may reuse variables in the same scope. Rust infers many local types but function signatures specify them.

Common types include `bool`, `i32`, `u64`, `f64`, and `usize`. Integer sizes are explicit except for pointer-sized `usize` and `isize`. `char` is a Unicode scalar value, not a byte; Go's `rune` has a similar role. Integer overflow behavior depends on compiler settings; use methods like `checked_add` or `wrapping_add` when the behavior matters.

`String` owns a growable UTF-8 buffer; `&str` borrows a UTF-8 string slice. Go's `string` is an immutable byte sequence and may contain invalid UTF-8, so it is not identical to either Rust type. Rust strings cannot be indexed by integer because indexing a UTF-8 byte offset might split a character.

```rust
fn greet(name: &str) -> String {
    format!("Hello, {name}")
}
fn main() {
    let name = String::from("世界");
    println!("{}", greet(&name));
    for c in name.chars() { println!("{c}"); }
}
```

Use `.bytes()` for bytes, `.chars()` for Unicode scalar values, and a Unicode segmentation library if you need user-perceived characters.

**Exercise:** Write a function accepting `&str` that counts Unicode scalar values. Hint: `s.chars().count()`.
