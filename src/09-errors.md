# 9. Error handling

Like Go, Rust commonly represents recoverable errors as return values. `Result<T, E>` is `Ok(T)` or `Err(E)`, so a caller matches both cases or propagates the error. `?` returns early on `Err`, converting the error when a suitable `From` implementation exists. It also works with `Option` in functions returning `Option`.

```rust
use std::{fs, io};
fn read_port(path: &str) -> Result<u16, Box<dyn std::error::Error>> {
    let text = fs::read_to_string(path)?;
    Ok(text.trim().parse()?)
}
fn main() -> Result<(), Box<dyn std::error::Error>> {
    match read_port("port.txt") {
        Ok(port) => println!("port: {port}"),
        Err(err) => eprintln!("could not read port: {err}"),
    }
    let _ = io::Result::Ok(()); // an explicitly typed successful result
    Ok(())
}
```

Unlike `if err != nil`, `?` unwraps the success value on the continuing path. Libraries often expose a dedicated error enum; applications may use an error-reporting crate for context. `panic!` is for unrecoverable situations or violated assumptions, not routine I/O failures. `unwrap()` panics on an error or absent value; reserve it for cases where that behavior is justified.

**Exercise:** Return a descriptive error when a parsed port is zero. Choose an error type that can represent both parsing and validation failures.
