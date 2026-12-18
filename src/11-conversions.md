# 11. Conversions

`From<T>` expresses an infallible conversion into a type. Implementing `From<T> for U` also provides `Into<U> for T`. `TryFrom` and `TryInto` return `Result` for conversions that can fail. `as` is useful for certain primitive casts but can truncate or otherwise change values; it is not a general checked conversion.

```rust
use std::convert::TryFrom;
fn main() {
    let small = u8::try_from(255_u16).expect("in range");
    assert!(u8::try_from(256_u16).is_err());
    let owned = String::from("hello");
    let parsed: u32 = "42".parse().expect("valid number");
    println!("{small} {owned} {parsed}");
}
```

`Display` controls user-facing formatting, while `Debug` is for developer diagnostics. Implementing `Display` gives a type `to_string()`. `FromStr` powers `.parse()`. Compared with Go's explicit conversions and `strconv`, these traits make conversion capabilities available in generic APIs.

**Exercise:** Implement `TryFrom<i32>` for a `Positive(i32)` newtype and reject zero and negative inputs.
