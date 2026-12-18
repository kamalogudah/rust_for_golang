# 7. Ownership and borrowing

Every value has an owner. When the owner goes out of scope, Rust drops the value. Assigning a non-`Copy` value such as `String` to another binding moves ownership; the original binding can no longer be used. `clone()` explicitly makes another owned value. Small types such as integers implement `Copy` and are copied instead. Go assignments copy values too, but copying a Go slice, map, or pointer can leave both variables referring to shared underlying data.

```rust
fn append_suffix(text: &mut String) { text.push_str("!"); }
fn show(text: &str) { println!("{text}"); }
fn main() {
    let mut message = String::from("hello");
    show(&message);                 // shared borrow
    append_suffix(&mut message);   // exclusive borrow
    let moved = message;           // ownership transfers
    show(&moved);
}
```

At a given time Rust permits either shared references or one exclusive mutable reference to the same data, subject to the compiler's lifetime analysis. A borrow often ends at its last use, before its lexical scope ends. A reference cannot outlive its referent; the compiler rejects code that would leave a dangling reference. These rules apply even in single-threaded code.

Lifetimes describe relationships between references, not how long an allocation is forcibly kept alive. For example, `fn first<'a>(a: &'a str, _b: &str) -> &'a str { a }` says the result is tied to `a`. Often lifetime elision makes annotations unnecessary.

`Box<T>` owns a heap allocation. `Rc<T>` gives shared ownership on one thread; `Arc<T>` uses atomic reference counts and can share suitable values across threads. Neither makes arbitrary mutation safe: use suitable interior-mutability primitives (`RefCell` for checked single-threaded borrowing, `Mutex` for synchronization). Reference cycles can leak; use `Weak` to break them.

**Exercise:** Write a function that borrows a `Vec<String>` as `&[String]` and prints each element. Verify the caller can still use the vector afterwards. Then try taking `Vec<String>` by value and observe the move.
