# 16. Idioms and reference

Accept borrowed inputs such as `&str` and `&[T]` when a function only needs to read them; return owned values when the result must stand alone. Avoid cloning just to silence the borrow checker before considering whether a different ownership boundary would be clearer. Derive useful traits where appropriate, model meaningful alternatives with enums, and use `Result` for expected failures.

| Goal | Go | Rust |
| --- | --- | --- |
| Format a string | `fmt.Sprintf` | `format!` |
| Print a line | `fmt.Println` | `println!` |
| Optional lookup | `v, ok := m[k]` | `m.get(&k)` |
| Convert string to integer | `strconv.Atoi(s)` | `s.parse::<i32>()` |
| Append | `append(xs, x)` | `xs.push(x)` |
| Test | `go test ./...` | `cargo test` |
| Format | `gofmt` | `cargo fmt` |
| Static checks | `go vet` | `cargo clippy` |

These are starting points, not exact semantic equivalents. In particular, Rust's ownership and Go's sharing behavior can change the design of an API.

Continue with [The Rust Programming Language](https://doc.rust-lang.org/book/), [Rust by Example](https://doc.rust-lang.org/rust-by-example/), and [the standard library](https://doc.rust-lang.org/std/). For production unsafe code consult the Rust Reference and Nomicon, and for async behavior consult your chosen runtime's documentation.

**Exercise:** Rewrite a small Go function that reads and validates input. Explain where its Rust inputs are borrowed, where its result is owned, and how failures are returned.
