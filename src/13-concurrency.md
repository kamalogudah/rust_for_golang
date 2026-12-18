# 13. Concurrency and async

Go goroutines are lightweight tasks scheduled by the Go runtime. `std::thread::spawn` creates an OS thread; Rust's standard library does not provide a built-in goroutine-equivalent scheduler. Async tasks need an executor, usually supplied by a library such as Tokio. Spawning a thread normally requires captured data to satisfy `Send + 'static`; `move` transfers captured ownership but does not magically make borrowed data `'static`.

```rust
use std::{sync::{Arc, Mutex}, thread};
fn main() {
    let count = Arc::new(Mutex::new(0));
    let handles: Vec<_> = (0..4).map(|_| {
        let count = Arc::clone(&count);
        thread::spawn(move || { *count.lock().unwrap() += 1; })
    }).collect();
    for handle in handles { handle.join().unwrap(); }
    println!("{}", *count.lock().unwrap());
}
```

`Send` means a value can be transferred between threads; `Sync` means shared references to it can be shared between threads. These traits help prevent data races in safe Rust, but do not guarantee freedom from deadlocks. A poisoned standard mutex reports an error after a panic while locked; production code should choose an explicit recovery policy. Channels are available in `std::sync::mpsc` and other libraries, with different capabilities from Go channels.

Calling an `async fn` creates a future; it does not run to completion by itself. An executor polls futures, and `.await` yields while a future is pending. Avoid blocking executor threads with long blocking work. Dropping a future can cancel it, so consider partially completed operations and cleanup. Unlike Go, Rust async has no single built-in runtime or `select` statement; executor libraries offer their own tools.

**Exercise:** Send numbers from a spawned thread using `std::sync::mpsc`, receive them until the sender closes, and join the thread.
