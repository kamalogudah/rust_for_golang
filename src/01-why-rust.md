# 1. Why Rust?

Go and Rust both compile to native code and support static types and concurrency. Go favors a small language, fast builds, garbage collection, and lightweight goroutines. Rust emphasizes explicit ownership, predictable destruction, and compile-time checks for memory safety and many data races. Both can produce fast services; benchmark your workload rather than assuming a winner.

Rust can be a good fit when a component needs tight control over allocations, stable latency without GC pauses, low-level access, or strong guarantees around shared state. Go can be a better fit when operational simplicity, a team's experience, or fast development matters more. Rust's learning curve and compile times are real costs. Rust is not automatically faster, and safe Rust does not prevent logic errors, deadlocks, or resource exhaustion.

A useful mental shift: in Go, the runtime keeps reachable values alive. In Rust, each value has an owner, and references must not outlive the value they refer to. You will make ownership decisions when designing APIs.

**Exercise:** Pick a service you know. Identify one component where allocation behavior matters and one where development speed matters more. What measurements would inform the choice?
