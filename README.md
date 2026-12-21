# Rust ↔ Go Conversion Reference

A practical side-by-side guide for translating code between Rust and Go, in both directions.

## What this is

This document distills everything you need to know when porting code between Rust and Go — syntax, error handling, types, memory, concurrency, JSON/HTTP, project layout, and more. It was originally an AI Mode conversation transcript, cleaned up and restructured into a single scannable reference.

## What's inside

| Section | Covers |
|---|---|
| **Overview** | Why automated conversion is hard, practical approaches (AI-assisted, manual rewrite, FFI) |
| **Go → Rust** | Full syntax cheat sheet: variables, control flow, structs, pointers, iterators, enums, closures, concurrency, tooling — plus a word-counter example |
| **Rust → Go** | Type system, memory patterns, enum→interface (sealed interface) example |
| **Error Handling** | `Result`/`Option` vs `(T, error)`, `?` vs `if err != nil`, `anyhow`/`thiserror` vs `fmt.Errorf`/`errors.Is` |
| **Generics & Traits** | Implicit vs explicit contracts, static vs dynamic dispatch, generics, trait superpowers |
| **Smart Pointers** | `*T` → `Box`/`Rc`/`Arc`/`RefCell`/`Mutex` translation map, with side-by-side examples |
| **JSON & HTTP** | `serde` vs `encoding/json`, `reqwest` vs `net/http`, `axum` vs `ServeMux` |
| **Concurrency** | Goroutines/channels vs Tokio threads/async, worker pool examples |
| **HTTP Servers** | `net/http` vs `axum` — a complete mini REST API in both |
| **Project Layout** | `go.mod`/packages vs `Cargo.toml`/modules, visibility, testing |
| **Quick-Reference Cheat Sheet** | Mental shifts, syntax translator, stdlib→crate map, 3-step Rust workflow |

## Who this is for

- **Go developers learning Rust** — understand the borrow checker, ownership, lifetimes, and how to stop fighting the compiler
- **Rust developers learning Go** — understand interfaces, error handling, goroutines, and the "simpler runtime" trade-offs
- **Anyone porting code** between the two languages, in either direction

## How to use it

Browse the table of contents at the top of `rust-go-conversion.md`, or jump straight to the [quick-reference cheat sheet](rust-go-conversion.md#quick-reference-cheat-sheet) for fast lookups. Each section includes side-by-side code examples so you can see the exact same logic expressed in both languages.

## Key takeaways

- **No reliable 1-to-1 transpiler exists.** Conversion usually requires manual rewriting or AI-assisted translation followed by careful refactoring.
- **Go → Rust:** You must design ownership and lifetimes from scratch. Clone first, optimize later. Run `cargo clippy` constantly.
- **Rust → Go:** You give up strict compile-time guarantees (enums, traits, ownership) for simpler runtime abstractions. Resist over-engineering types.
- **Errors:** Rust uses `Result<T, E>` + `?`; Go uses `(T, error)` + `if err != nil`. You can't accidentally ignore an error in Rust.
- **Memory:** Go has one pointer (`*T`) and a GC. Rust splits it into `&T`, `Box<T>`, `Rc<T>`, `Arc<T>`, `RefCell<T>`, `Mutex<T>`, etc.
- **Concurrency:** Go has goroutines and channels built in. Rust uses OS threads (`std`) and external runtimes like Tokio for async.

## File

- [`rust-go-conversion.md`](rust-go-conversion.md) — the full reference guide