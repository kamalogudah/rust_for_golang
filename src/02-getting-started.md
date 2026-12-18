# 2. Getting started

Install the toolchain using the instructions at [rustup.rs](https://rustup.rs/). Then:

```sh
rustc --version
cargo --version
cargo new hello
cd hello
cargo run
cargo test
cargo fmt
cargo clippy
```

`cargo new` creates a package with `Cargo.toml` and `src/main.rs`. Cargo combines jobs familiar from `go mod`, `go build`, and `go test`. `cargo check` type-checks quickly without producing the final executable; `cargo run --release` runs an optimized build. As with Go modules, dependencies are declared in a manifest and a lockfile records resolved versions. Commit `Cargo.lock` for applications; library maintainers should follow their project's policy.

```rust
fn main() {
    let name = "Go developer";
    println!("Hello, {name}!");
}
```

`!` marks a macro invocation. Unlike a Go function call, `println!` checks its format string at compile time. Rust uses braces and semicolons; `fn main()` is the entry point.

**Exercise:** Create a program that prints your name and run it with Cargo. Run `cargo fmt --check` and `cargo clippy`.
