# 14. Unsafe, FFI, and testing

`unsafe` permits specific operations such as dereferencing raw pointers and calling unsafe functions. It does not turn off the borrow checker everywhere or make undefined behavior acceptable. Encapsulate a small unsafe implementation behind a safe API whose invariants are documented and enforced. For detailed rules, consult the [Rustonomicon](https://doc.rust-lang.org/nomicon/).

Go and Rust can interoperate via a C-compatible ABI, for example using cgo to call an exported Rust `extern "C"` function. Define ownership, buffer lengths, encoding, error representation, and which side frees each allocation. Avoid passing Rust `String`, `Vec`, trait objects, or Go-managed pointers as if their layouts and lifetimes were a stable C ABI. Panics must not accidentally cross a non-unwinding FFI boundary. Process boundaries or a network protocol may be simpler than FFI.

Rust unit tests commonly live alongside implementation; integration tests live under `tests/`. Run `cargo test` as you would `go test ./...`.

```rust
pub fn double(n: i32) -> i32 { n * 2 }
#[cfg(test)]
mod tests {
    use super::*;
    #[test]
    fn doubles_positive_values() { assert_eq!(double(4), 8); }
}
```

`#[cfg(test)]` includes the module for tests. Rust also supports documentation tests in examples embedded in library documentation. `cargo fmt --check` and `cargo clippy` complement tests.

**Exercise:** Add a test for zero and a negative input, then run `cargo test`.
