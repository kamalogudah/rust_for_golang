# 10. Traits and generics

Traits describe shared behavior, much like Go interfaces, but implementations are declared explicitly using `impl Trait for Type`. Generic bounds select operations available to a type. Rust typically monomorphizes generic code, generating concrete implementations as needed; trait objects such as `&dyn Trait` use dynamic dispatch when the trait supports it.

```rust
trait Describe { fn describe(&self) -> String; }
struct User { name: String }
impl Describe for User {
    fn describe(&self) -> String { format!("user: {}", self.name) }
}
fn print_description<T: Describe>(value: &T) { println!("{}", value.describe()); }
fn print_dynamic(value: &dyn Describe) { println!("{}", value.describe()); }
fn main() {
    let user = User { name: "Ada".into() };
    print_description(&user);
    print_dynamic(&user);
}
```

`&self` borrows the receiver, `&mut self` borrows it exclusively, and `self` takes it by value. Unlike Go's implicit interface satisfaction, a Rust implementation must be written or derived. Rust's coherence rules restrict implementing an external trait for an external type; a local newtype wrapper is a common workaround. Not every trait can be used as `dyn Trait`.

**Exercise:** Implement a `Summary` trait for two structs, then write a function accepting `&dyn Summary`.
