# Rust for Go Developers

You already know compiled binaries, static types, interfaces, slices, explicit errors, and concurrency. This book uses those ideas as starting points for learning Rust. The largest adjustment is ownership: Rust checks how values are moved and borrowed, instead of relying on a tracing garbage collector for ordinary heap allocations.

Work through chapters 1–6 for the syntax, then give ownership and borrowing in chapter 7 extra time. Chapters 8–12 cover everyday Rust APIs; chapters 13–16 explore concurrency, integration, and idioms. Chapter 17 brings the pieces together. Try the exercises before reading their hints, and use `cargo check` and compiler diagnostics as feedback.

Code blocks labelled `rust` are independent examples unless stated otherwise; include imports shown with each example. Blocks marked `text` illustrate errors or commands, not Rust programs. Dependencies mentioned in a chapter must be added to your project's `Cargo.toml`.

This is an adaptation of the learning sequence of [Rust for Python Programmers](https://microsoft.github.io/RustTraining/python-book/) from Microsoft's [RustTraining](https://github.com/microsoft/RustTraining) project. The explanations and examples here are rewritten for Go developers. The upstream project is distributed under the MIT and CC BY 4.0 licenses; see [attribution and licensing](attribution.md).
