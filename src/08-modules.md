# 8. Crates and modules

A Cargo package contains a manifest and one or more crates: a library crate, binary crates, or both. A crate is a compilation unit. Modules organize names within a crate; `pub` controls visibility. Go packages and Rust modules solve related problems, but their boundaries and visibility rules differ. Rust names are private by default, including struct fields.

```rust
mod math {
    pub fn double(n: i32) -> i32 { n * 2 }
}
fn main() { println!("{}", math::double(21)); }
```

A larger project can put `mod math;` in `src/lib.rs` and the module in `src/math.rs`. `use` brings a path into scope; it does not declare a dependency. Add external crates under `[dependencies]` in `Cargo.toml`, or use `cargo add crate-name`. Library APIs are typically exposed from `src/lib.rs`; binaries start at `src/main.rs`.

**Exercise:** Move the `math` module to its own file and make a second, private helper. Confirm the helper is inaccessible from outside the module.
