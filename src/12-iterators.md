# 12. Closures, iterators, and macros

Rust closures capture their environment and may borrow, mutably borrow, or take ownership of captured values. `move` forces capture by value, useful when a closure must outlive the current stack frame. Iterators are lazy: adapters such as `map` and `filter` do nothing until consumed by `collect`, `sum`, a loop, or another consumer.

```rust
fn main() {
    let numbers = vec![1, 2, 3, 4];
    let squares: Vec<i32> = numbers.iter()
        .filter(|&&n| n % 2 == 0)
        .map(|&n| n * n)
        .collect();
    println!("{squares:?}; original: {numbers:?}");
}
```

`iter()` yields shared references, `iter_mut()` yields mutable references, and `into_iter()` consumes an owned collection when called on it. Go's `range` loops are often the clearest analogue, though Go also supports iterator functions. Closure capture and iterator item ownership affect what can be used afterward.

Macros such as `vec!` and `println!` expand code at compile time. They are distinct from functions and can accept syntax that ordinary functions cannot. Prefer functions when a function suffices.

**Exercise:** Use an iterator to sum the lengths of nonempty strings in a `Vec<String>` without consuming it.
