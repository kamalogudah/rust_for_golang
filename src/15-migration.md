# 15. Migration patterns

Start with a measured problem and a narrow boundary. A command-line tool, batch processor, or independent network service lets you adopt Rust without coupling two runtimes. For an in-process library, agree on a stable C ABI and test ownership and failure paths from both languages. Keep the Go implementation as an oracle while comparing outputs, then measure latency, throughput, memory, build complexity, and operational cost.

Useful translations:

| Go | Rust | Consideration |
| --- | --- | --- |
| `[]T` | `Vec<T>` or `&[T]` | Owned buffer versus borrowed view |
| `map[K]V` | `HashMap<K, V>` | Missing lookup returns `Option` |
| `(T, error)` | `Result<T, E>` | `?` propagates errors |
| `(T, bool)` lookup | `Option<T>` | Absence is represented in the type |
| interface | trait / `dyn Trait` | Implementations are explicit |
| goroutine | async task or OS thread | Choose an executor or thread deliberately |
| `defer` | scope-based `Drop` | Destructors run when values are dropped; timing follows ownership |

Common crates include `serde` for serialization, `clap` for CLI parsing, and `tokio` for async applications. Select dependencies based on maintenance, compatibility, and actual needs. Do not introduce an async runtime for code that is adequately served by synchronous I/O.

**Exercise:** Choose one Go package and write down its public data ownership, cancellation, errors, and concurrency contracts before translating any code.
