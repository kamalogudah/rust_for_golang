# 4. Control flow and functions

Rust conditions must be `bool`, as in Go. `if` is an expression when both branches produce compatible types. `loop` repeats until `break`; `while` and `for` are also available. Ranges such as `0..3` exclude the upper bound, while `0..=3` include it.

```rust
fn label(n: i32) -> &'static str {
    if n >= 0 { "nonnegative" } else { "negative" }
}
fn main() {
    for n in 0..3 { println!("{n}: {}", label(n)); }
    let answer = loop { break 42; };
    println!("{answer}");
}
```

The last expression in a block becomes its value when it has no trailing semicolon. Adding `;` makes it a statement producing `()`, Rust's unit type. Rust does not implicitly return the last *statement*; use `return` for an early exit.

**Exercise:** Write `fn sum_even(limit: u32) -> u32` that sums even numbers from zero through `limit`. Hint: use a mutable accumulator and `0..=limit`.
