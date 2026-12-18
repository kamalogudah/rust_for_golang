# 17. Capstone: a task manager

Build `rustdo`, a CLI with `add <description>`, `list`, and `done <id>` commands. This capstone is intentionally a project specification: implement the pieces yourself and use the checkpoints below to test them.

1. Create a Cargo binary. Model each task with an ID, description, and completion state. Represent commands as an enum; parse arguments into `Result<Command, Error>` so missing or invalid arguments are reported.
2. Store tasks in a `Vec<Task>`. Give task operations clear borrowing signatures: listing can take `&[Task]`; marking complete can take `&mut [Task]`. Return an error for an unknown ID.
3. Add durable storage using `serde` and `serde_json`, declaring both dependencies in `Cargo.toml` and enabling Serde's derive feature. Load a missing file as an empty list only when the error is actually `NotFound`; propagate other I/O and parse errors. Write to a temporary file in the same directory and rename it after a successful write, accounting for your platform's replacement semantics.
4. Test parsing, adding, completing an existing task, an unknown ID, malformed storage, and a save/load round trip. Use a unique temporary directory per test and clean it up. Avoid tests that depend on the user's real data.
5. Run `cargo fmt --check`, `cargo clippy`, and `cargo test`. Try the CLI across separate invocations to verify persistence.

A useful starting model:

```rust
#[derive(Debug, PartialEq)]
struct Task { id: u64, description: String, done: bool }

enum Command { Add(String), List, Done(u64) }

fn complete(tasks: &mut [Task], id: u64) -> Result<(), String> {
    let task = tasks.iter_mut().find(|task| task.id == id)
        .ok_or_else(|| format!("unknown task: {id}"))?;
    task.done = true;
    Ok(())
}
```

Stretch goals: reject empty descriptions, add filtering, expose a library API, and handle concurrent writers with an appropriate locking strategy. Think through the crash and durability guarantees of your storage implementation instead of assuming rename alone provides every guarantee.
