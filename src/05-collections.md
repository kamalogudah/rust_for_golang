# 5. Data structures and collections

A Rust tuple can combine different types and can be destructured. `[T; N]` is a fixed-size array whose length is part of its type. `Vec<T>` is a growable owned buffer; `&[T]` is a borrowed view. Go slices are descriptors referring to backing arrays and are commonly passed by value; a Rust slice reference is checked against the lifetime of its backing storage.

```rust
use std::collections::HashMap;

struct User { name: String, visits: u32 }
fn total(values: &[u32]) -> u32 { values.iter().sum() }
fn main() {
    let mut user = User { name: "Ada".into(), visits: 1 };
    user.visits += 1;
    let values = vec![1, 2, 3];
    let mut counts = HashMap::new();
    counts.insert(user.name, total(&values));
    println!("{:?}", counts.get("Ada"));
}
```

Structs resemble Go structs, but methods live in an `impl` block. Moving `user.name` above means the whole `user` cannot subsequently be used as a complete value. `HashMap::get` returns `Option<&V>`; indexing a missing key panics, unlike a Go map lookup's zero value. A `Vec` does not automatically share its backing storage when moved.

**Exercise:** Count words using `HashMap<String, usize>` and `entry(...).or_insert(0)`. Consider whether borrowed `&str` keys would be valid for your input's lifetime.
