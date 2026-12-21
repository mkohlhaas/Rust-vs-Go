# Converting Between Rust and Go

A side-by-side reference for translating code between Rust and Go, in both directions.

> **Bottom line:** It is possible to convert code between Rust and Go, but there are no reliable, fully automated 1-to-1 transpilers. Because the two languages have fundamentally different memory models and type systems, conversion usually requires manual rewriting or AI-assisted translation followed by careful refactoring.

---

## Why Automated Conversion Is Hard

Converting between Rust and Go isn't just changing syntax; it requires translating how the program thinks about memory, errors, and concurrency.

| Feature | Rust | Go | Conversion Challenge |
|---|---|---|---|
| **Memory** | Ownership, borrowing, and lifetimes (no Garbage Collector). | Garbage Collected (GC). | **Go → Rust:** You must design ownership and lifetimes from scratch. **Rust → Go:** Lifetimes disappear, making the code simpler, though low-level pointer tricks break. |
| **Error Handling** | `Result<T, E>` and enums. | Explicit `if err != nil` checks and `nil` pointers. | Requires restructuring control flow and error propagation patterns. |
| **Type System** | Rich generics, traits, algebraic data types (sum types). | Simpler interfaces, basic generics, no sum types. | **Rust → Go:** Complex Rust enums and traits have to be flattened into Go interfaces and structs. |
| **Concurrency** | `async`/`await` runtimes (e.g., Tokio) or OS threads. | Goroutines and channels built into the runtime. | Async state machines in Rust must be redesigned into Go's CSP (goroutine) model. |
| **Macros** | Heavy use of metaprogramming (`println!`, `serde`). | Code generation (`go generate`), no macros. | Rust macros expand into complex code that has no direct Go equivalent. |

### Practical Ways to Convert Code

1. **LLM / AI-Assisted Translation** (best for small-to-medium modules)
   - Tools like Claude, ChatGPT, or GitHub Copilot are currently the best way to translate functions or files.
   - Caveat: AI often produces "unidiomatic" code (e.g., writing Go that looks like Rust, or triggering endless borrow-checker errors when going from Go to Rust). You still need to understand both languages to fix edge cases.

2. **Manual Rewrite** (best for production systems)
   - For large codebases, teams rewrite the _architecture_ rather than translating line-by-line. You port the business logic while embracing the target language's strengths (e.g., replacing Rust's patterns with Go channels).

3. **Interoperability Instead of Conversion (FFI)**
   - If you just need to use a Rust library inside a Go project (or vice versa), you don't need to convert it. Both languages support C-style Foreign Function Interfaces via **CGo** in Go and `extern "C"` in Rust, allowing them to call each other's compiled binaries.

---

## Translating for Learning

Translating code manually between Rust and Go is one of the best ways to deeply understand how both languages work. They solve the same problems (systems programming, backend services, CLI tools) with completely opposite philosophies.

- **Go → Rust (the "Hard Mode" lesson):** You will quickly learn why Rust has a borrow checker. In Go, you freely pass pointers around and let the GC clean up. When you rewrite that in Rust, you have to explicitly decide who owns every piece of data and how long it lives.
- **Rust → Go (the "Simplicity" lesson):** You will see how much boilerplate disappears when a runtime manages memory for you. However, you will also miss Rust's safety nets—like `Option` and `Result`—as you have to manually guard against `nil` pointers and write `if err != nil`.

### Starter Projects to Translate

1. **A CLI file parser:** Reads a CSV or JSON file, filters data, and writes an output (teaches error handling, file I/O, and string manipulation).
2. **A concurrent web scraper:** Fetches 10 URLs at the same time (teaches Go's goroutines/channels vs. Rust's `tokio` async/await).
3. **An in-memory key-value cache:** Stores data safely across multiple threads (teaches Go's `sync.Mutex` vs. Rust's `Arc<Mutex<T>>`).

---

## Go → Rust: Syntax Cheat Sheet

### Variables, Types & Strings

| Concept | Go | Rust | Key Difference |
|---|---|---|---|
| Immutable Var | `const x = 5` (compile-time only) | `let x = 5;` | Variables in Rust are immutable by default. |
| Mutable Var | `x := 5` or `var x int = 5` | `let mut x = 5;` | Must explicitly opt-in to mutability with `mut`. |
| String (Owned) | `s := "hello"` | `let s = String::from("hello");` | Go strings are immutable GC-managed slices; Rust separates owned heap strings (`String`) from borrowed string views (`&str`). |
| String Slice | `sub := s[0:2]` | `let sub: &str = &s[0..2];` | `&str` is a fat pointer (pointer + length) borrowing UTF-8 bytes. |
| Dynamic Array | `nums := []int{1, 2, 3}` | `let mut nums = vec![1, 2, 3];` | Go's slice maps to Rust's owned `Vec<T>` or borrowed `&[T]`. |
| Hash Map | `m := map[string]int{"a": 1}` | `let mut m = HashMap::from([("a", 1)]);` | Requires `use std::collections::HashMap;`. |

### Control Flow & Functions

| Concept | Go | Rust | Key Difference |
|---|---|---|---|
| If / Else | `if x > 0 { ... }` | `if x > 0 { ... }` | No parentheses in either; Rust `if` is an expression (can return a value). |
| For Loop (Range) | `for i := 0; i < 5; i++` | `for i in 0..5` | Rust has no C-style 3-part `for` loop; everything uses iterators. |
| For Loop (Slice) | `for i, v := range items` | `for (i, v) in items.iter().enumerate()` | `.iter()` borrows items; `.into_iter()` consumes/moves them. |
| While / Infinite | `for x < 5` / `for { ... }` | `while x < 5` / `loop { ... }` | Rust has explicit `while` and `loop` keywords instead of overloading `for`. |
| Switch / Match | `switch val { case 1: ... }` | `match val { 1 => ..., _ => ... }` | Rust's `match` must be exhaustive (cover every possible case). |
| Function | `func add(a, b int) int` | `fn add(a: i32, b: i32) -> i32` | Last expression without a semicolon is implicitly returned in Rust. |

### Structs, Methods & Interfaces

| Concept | Go | Rust | Key Difference |
|---|---|---|---|
| Struct Def | `type User struct { Name string }` | `struct User { name: String }` | Rust uses `snake_case` for fields; visibility is private by default (`pub` makes it public). |
| Method | `func (u *User) Greet() string` | `impl User { fn greet(&self) -> String }` | Methods live inside `impl` blocks. `&self` = read-only borrow, `&mut self` = mutable borrow, `self` = takes ownership. |
| Interface / Trait | `type Greeter interface { Greet() string }` | `trait Greeter { fn greet(&self) -> String; }` | Go uses implicit satisfaction (duck typing); Rust requires explicit `impl Greeter for User`. |

### Pointers, Nullability & Errors

| Concept | Go | Rust | Key Difference |
|---|---|---|---|
| Pointers / Refs | `p := &x` / `*p = 10` | `let p = &mut x;` / `*p = 10;` | Rust enforces one mutable reference OR multiple immutable references at any time. |
| Null / Missing | `var u *User = nil` | `Option<T>` — `Some(val)` or `None` | Rust has no `nil`/`null`; absence is explicitly typed. |
| Error Return | `(Res, error)` + `if err != nil` | `Result<T, E>` + `?` operator | Rust's `?` operator unwraps `Ok(val)` or immediately returns `Err(e)` to the caller. |
| Cleanup / Defer | `defer file.Close()` | Automatic via `Drop` trait | Rust cleans up resources automatically the instant a variable goes out of scope (RAII). |

### Iterators & Functional Patterns

In Go, you almost always write explicit `for` loops. In Rust, chaining iterator methods is more idiomatic (and compiles down to the same zero-cost machine code).

| Pattern | Go | Rust |
|---|---|---|
| Transform (Map) | `res := make([]int, len(xs)); for i, x := range xs { res[i] = x * 2 }` | `xs.iter().map(\|x\| x * 2).collect::<Vec<_>>()` |
| Filter | `var res []int; for _, x := range xs { if x > 5 { res = append(res, x) } }` | `xs.iter().filter(\|&x\| x > 5).collect::<Vec<_>>()` |
| Find First | `for _, x := range xs { if x == 5 { return &x } }` | `let found: Option<&i32> = xs.iter().find(\|&&x\| x == 5);` |
| Any / All | `for _, x := range xs { if x < 0 { return true } }` | `let has_neg = xs.iter().any(\|&x\| x < 0); let all_pos = xs.iter().all(\|&x\| x > 0);` |
| Fold / Reduce | `sum := 0; for _, x := range xs { sum += x }` | `let sum: i32 = xs.iter().sum();` (or `.fold(0, \|acc, x\| acc + x)`) |

Full multiline examples:

**Go**

```Go
// Transform (Map)
res := make([]int, len(xs))
for i, x := range xs {
    res[i] = x * 2
}

// Filter
var res []int
for _, x := range xs {
    if x > 5 {
        res = append(res, x)
    }
}

// Fold / Reduce
sum := 0
for _, x := range xs {
    sum += x
}
```

**Rust**

```Rust
// Transform (Map)
let res: Vec<_> = xs.iter().map(|x| x * 2).collect();

// Filter
let res: Vec<_> = xs.iter().filter(|&x| x > 5).collect();

// Any / All
let has_neg = xs.iter().any(|&x| x < 0);
let all_pos = xs.iter().all(|&x| x > 0);

// Fold / Reduce
let sum: i32 = xs.iter().sum();
// or
let sum: i32 = xs.iter().fold(0, |acc, x| acc + x);
```

### Enums, Pattern Matching & Unwrapping

Go lacks sum types (tagged unions), so developers usually simulate them with `iota` constants or `interface{}` type switches. Rust's `enum` + `match` replaces all of that safely.

| Pattern | Go | Rust |
|---|---|---|
| Basic Enum | `type Status int; const ( Ok Status = iota; Err )` | `enum Status { Ok, Err }` |
| Enum with Data | Requires interface + structs + type switch | `enum Event { Click { x: i32, y: i32 }, Key(char) }` |
| Type Switch / Match | `switch v := x.(type) { case int: ... default: ... }` | `match event { Event::Click { x, y } => ..., Event::Key(c) => ..., }` |
| Single-Case Match | `if v, ok := x.(int); ok { ... }` | `if let Event::Key(c) = event { ... }` |
| Default on Nil/None | `val := defaultVal; if ptr != nil { val = *ptr }` | `let val = opt.unwrap_or(default_val);` |
| Early Return on Error | `val, err := doWork(); if err != nil { return err }` | `let val = do_work()?;` |
| Panic on Error | `if err != nil { panic(err) }` | `let val = do_work().unwrap();` (or `.expect("msg")`) |

Full multiline examples:

**Go**

```Go
// Basic Enum
type Status int

const (
    Ok Status = iota
    Err
)

// Default on Nil/None
val := defaultVal
if ptr != nil {
    val = *ptr
}

// Early Return on Error
val, err := doWork()
if err != nil {
    return err
}
```

**Rust**

```Rust
// Basic Enum
enum Status {
    Ok,
    Err,
}

// Default on Nil/None
let val = opt.unwrap_or(default_val);

// Early Return on Error
let val = do_work()?;
```

### Closures & Generics

| Pattern | Go | Rust |
|---|---|---|
| Closure / Lambda | `add := func(a, b int) int { return a + b }` | `let add = \|a: i32, b: i32\| -> i32 { a + b };` (or short: `let add = \|a, b\| a + b;`) |
| Pass Func as Arg | `func apply(f func(int) int)` | `fn apply(f: fn(i32) -> i32)` or `impl Fn(i32) -> i32` |
| Generic Function | `func Print[T any](v T)` | `fn print<T: Display>(v: T)` |
| Generic Constraint | `type Number interface { int \| float64 }` | Trait bounds: `T: Add<Output = T> + Copy` |
| Dynamic Dispatch | `var g Greeter = &User{}` (automatic) | `Box<dyn Trait>` or `&dyn Trait` |

### Concurrency & Synchronization

Go bakes concurrency into the language runtime; Rust provides OS-thread primitives in `std` and relies on external runtimes (like Tokio) for `async`/`await`.

| Pattern | Go | Rust (std / Tokio) |
|---|---|---|
| Spawn Task | `go func() { doWork() }()` | `tokio::spawn(async move { do_work().await });` (or `std::thread::spawn`) |
| Wait for Tasks | `sync.WaitGroup` (`wg.Add`, `wg.Done`, `wg.Wait`) | `tokio::task::JoinSet` (or `futures::future::join_all`) |
| Channels | `ch := make(chan int)` / `ch <- 42` / `val := <-ch` | `let (tx, rx) = tokio::sync::mpsc::channel(10);` |
| Mutex (Shared State) | `mu.Lock(); data++; mu.Unlock()` | `let data = Arc::new(Mutex::new(0)); *data.lock().unwrap() += 1;` |
| Async / Await | Not used (goroutines handle blocking) | `async fn fetch() -> String { ... }` / `let res = fetch().await;` (requires Tokio) |

### Tooling, Modules & Ecosystem

| Concept | Go | Rust |
|---|---|---|
| Package Manager | `go mod init` / `go.mod` | `cargo new` / `Cargo.toml` |
| Build & Run | `go run .` / `go build` | `cargo run` / `cargo build --release` |
| Run Tests | `go test ./...` (in `*_test.go`) | `cargo test` (inside `#[cfg(test)] mod tests`) |
| Formatter & Linter | `gofmt` / `go vet` | `cargo fmt` / `cargo clippy` |
| Public Visibility | Capitalized name (`func Foo()`) | `pub` keyword (`pub fn foo()`) |
| String Formatting | `fmt.Sprintf("hi %s: %d", name, n)` | `format!("hi {name}: {n}")` |
| Print to Console | `fmt.Println("hello")` | `println!("hello");` (note the `!` for macro) |

> **Pro-tip:** Run `cargo clippy` constantly when re-learning Rust. It acts like an automated tutor—if you write a C/Go-style `for` loop where an iterator is cleaner, or clone unnecessarily, Clippy explains why and shows the idiomatic Rust syntax.

---

## Example: Word Counter (Go → Rust)

**Go**

```Go
package main

import (
	"errors"
	"fmt"
	"strings"
)

func countWords(words []string) (map[string]int, error) {
	if len(words) == 0 {
		return nil, errors.New("input list is empty")
	}

	counts := make(map[string]int)
	for _, word := range words {
		clean := strings.ToLower(word)
		counts[clean]++
	}

	return counts, nil
}

func main() {
	input := []string{"Go", "Rust", "go", "Code", "rust", "GO"}
	result, err := countWords(input)
	if err != nil {
		fmt.Println("Error:", err)
		return
	}
	fmt.Println(result)
}
```

**Rust**

```Rust
use std::collections::HashMap;
use std::error::Error;

fn count_words(words: &[String]) -> Result<HashMap<String, i32>, Box<dyn Error>> {
	if words.is_empty() {
		return Err("input list is empty".into());
	}

	let mut counts = HashMap::new();
	for word in words {
		let clean = word.to_lowercase();
		*counts.entry(clean).or_insert(0) += 1;
	}

	Ok(counts)
}

fn main() -> Result<(), Box<dyn Error>> {
	let input: Vec<String> = vec!["Go", "Rust", "go", "Code", "rust", "GO"]
		.into_iter()
		.map(|s| s.to_string())
		.collect();

	match count_words(&input) {
		Ok(result) => println!("{result:?}"),
		Err(err) => println!("Error: {err}"),
	}

	Ok(())
}
```

Key mental shifts when translating this:
1. **Function signature** (`[]string` → `&[String]`): Borrow the slice so `main` keeps ownership.
2. **Return type** (`(map, error)` → `Result<..., Box<dyn Error>>`): Replace Go's multiple returns with Rust's `Result`.
3. **Map insertion** (`counts[clean]++` → `.entry()` API): Rust maps don't auto-initialize zero values; use `counts.entry(clean).or_insert(0)`.

---

## Rust → Go: Typical Concepts

Translating from Rust to Go is mostly an exercise in "simplifying down"—giving up strict compile-time guarantees in exchange for faster, simpler runtime abstractions.

### Rust's Type System → Go's Structs & Interfaces

| Rust Concept | Rust Example | How you do it in Go |
|---|---|---|
| Tagged Union (Enum with data) | `enum Msg { Quit, Move { x: i32, y: i32 } }` | **Sealed Interface Pattern:** an unexported marker method on an interface, implemented on separate structs (`type QuitMsg struct{}`, `type MoveMsg struct{ X, Y int }`). |
| `Option<T>` / `None` | `Option<User>` | **Pointer (`*User`)** where `nil` = `None`, or comma-ok `(User, bool)` when zero-values are valid. |
| `Result<T, E>` | `Result<User, String>` | **Multiple return values:** `(int, error)`. Return `(0, err)` on failure and `(val, nil)` on success. |
| Trait Bounds | `fn save<T: Serializer>(item: T)` | **Small interfaces:** `func save(item Serializer)`. Keep interfaces to 1–2 methods so structs satisfy them implicitly. |
| Trait Default Methods | `trait Log { fn warn(&self) { self.log("WARN") } }` | **Struct embedding** or standalone helper functions. |
| Derive Macros | `#[derive(Debug, Clone, Serialize)]` | Reflection / struct tags: `fmt.Printf("%+v", obj)` for Debug; `` `json:"name"` `` tags for serialization; manual copy functions for Clone. |

### Rust's Memory & Safety → Go's Runtime Patterns

| Rust Concept | Rust Example | How you do it in Go |
|---|---|---|
| Heap allocation | `Box::new(Node::new())` | Standard pointer: `&Node{}`. Go's escape analysis moves variables to the heap automatically. |
| Shared ownership | `Arc::new(config)` | Just pass a pointer (`*Config`). Go is GC'd; every pointer is effectively shared. |
| Shared mutable state | `Arc::new(Mutex::new(vec![]))` | Struct with `sync.Mutex`: embed `mu sync.Mutex` directly inside the struct alongside the fields it protects. |
| RAII / `Drop` trait | File closes when variable leaves scope | `defer f.Close()`. Runs when the surrounding function returns (not block scope). |
| Destructuring & pattern guards | `match (x, y) { (0, y) if y > 0 => ... }` | Tagless `switch`: `switch { case x == 0 && y > 0: ... }`. |
| Zero-cost iterators | `items.iter().filter(...).map(...).collect()` | Plain `for` loops: `for _, item := range items`. |

### Idiomatic Example: Rust Enum → Go Interface

**Rust**

```Rust
enum Shape {
    Circle(f64),
    Rect { w: f64, h: f64 },
}

fn area(s: Shape) -> f64 {
    match s {
        Shape::Circle(r) => std::f64::consts::PI * r * r,
        Shape::Rect { w, h } => w * h,
    }
}
```

**Go**

```Go
package main

import "math"

type Shape interface {
	isShape()
}

type Circle struct{ Radius float64 }
func (Circle) isShape() {}

type Rect struct{ W, H float64 }
func (Rect) isShape() {}

func area(s Shape) float64 {
	switch v := s.(type) {
	case Circle:
		return math.Pi * v.Radius * v.Radius
	case Rect:
		return v.W * v.H
	default:
		panic("unreachable") // Go can't prove exhaustiveness at compile time
	}
}
```

> **Biggest mental shift (Rust → Go):** Resist the urge to over-engineer types. Rust pushes you to make illegal states unrepresentable at compile time using rich enums, newtypes, and generics. Go pushes you to accept simpler data structures, check errors explicitly at runtime, and keep the code flat and readable.

---

## Error Handling Deep Dive

Error handling is one of the sharpest philosophical divides: Rust treats errors as typed values in an algebraic enum (`Result`), while Go treats errors as interfaces returned alongside a value (`(T, error)`).

### Syntax & Pattern Comparison

| Pattern | Go | Rust |
|---|---|---|
| Basic Error Return | `if bad { return 0, errors.New("fail") }` `return 42, nil` | `if bad { return Err("fail".into()); }` `Ok(42)` |
| Propagating Errors | `val, err := step1()` / `if err != nil { return err }` | `let val = step1()?;` |
| Wrapping / Context | `fmt.Errorf("load user %d: %w", id, err)` | `.map_err(\|e\| MyError::Wrap(e))` or `.context("...")?` (with `anyhow`) |
| Sentinel Errors | `var ErrNotFound = errors.New("not found")` / `errors.Is(err, ErrNotFound)` | `enum AppError { NotFound, ... }` / `matches!(err, AppError::NotFound)` |
| Custom Error Struct | `type AuthError struct { Code int }` + `Error() string` | `struct AuthError { code: u16 }` + `impl Display` + `impl std::error::Error` |
| Inspecting Error Type | `var authErr *AuthError` / `errors.As(err, &authErr)` | `match err { AppError::Auth { code } => ... }` |
| Unrecoverable Crash | `panic("corrupt state")` (or `log.Fatal`) | `panic!("corrupt state")` (or `.expect("corrupt state")`) |

### Side-by-Side: Reading & Parsing a Config File

**Go** (explicit `if err != nil` + `%w` wrapping)

```Go
package main

import (
	"errors"
	"fmt"
	"os"
	"strconv"
	"strings"
)

var ErrInvalidPort = errors.New("port must be between 1 and 65535")

func loadPort(path string) (int, error) {
	data, err := os.ReadFile(path)
	if err != nil {
		return 0, fmt.Errorf("read config: %w", err)
	}

	port, err := strconv.Atoi(strings.TrimSpace(string(data)))
	if err != nil {
		return 0, fmt.Errorf("parse port: %w", err)
	}

	if port < 1 || port > 65535 {
		return 0, ErrInvalidPort
	}

	return port, nil
}
```

**Rust** (typed `enum` + `?` operator)

```Rust
use std::fmt;
use std::fs;
use std::num::ParseIntError;

#[derive(Debug)]
enum ConfigError {
    Read(std::io::Error),
    Parse(ParseIntError),
    InvalidPort(u16),
}

impl fmt::Display for ConfigError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            ConfigError::Read(e) => write!(f, "read config: {e}"),
            ConfigError::Parse(e) => write!(f, "parse port: {e}"),
            ConfigError::InvalidPort(p) => write!(f, "port {p} must be between 1 and 65535"),
        }
    }
}

impl From<std::io::Error> for ConfigError {
    fn from(err: std::io::Error) -> Self { ConfigError::Read(err) }
}

impl From<ParseIntError> for ConfigError {
    fn from(err: ParseIntError) -> Self { ConfigError::Parse(err) }
}

fn load_port(path: &str) -> Result<u16, ConfigError> {
    let data = fs::read_to_string(path)?;   // wraps io::Error via From
    let port: u16 = data.trim().parse()?;   // wraps ParseIntError via From

    if port == 0 {
        return Err(ConfigError::InvalidPort(port));
    }

    Ok(port)
}
```

### Ecosystem Shortcuts in Rust

Writing `impl fmt::Display` and `impl From<...>` in pure Rust takes boilerplate. Real-world Rust projects use:

1. **`thiserror`** (best for libraries): Generates `Display` and `From` blocks with `#[derive(Error, Debug)]`, giving typed enums with almost zero boilerplate.
2. **`anyhow`** (best for applications / CLIs): A single catch-all error type like Go's `error` interface; attach context with `.context("read config")?` without defining custom enums.

### Common Error Scenarios Side-by-Side

**1. Checking specific errors (`errors.Is` vs. `match`)**

```Go
// Go
data, err := os.ReadFile("config.json")
if errors.Is(err, os.ErrNotExist) {
    data = []byte("{}")
} else if err != nil {
    return err
}
```

```Rust
// Rust
let data = match std::fs::read_to_string("config.json") {
    Ok(content) => content,
    Err(e) if e.kind() == std::io::ErrorKind::NotFound => String::from("{}"),
    Err(e) => return Err(e.into()),
};
```

**2. Extracting data from custom errors (`errors.As` vs. enum destructuring)**

```Go
// Go
type HttpError struct {
	Status int
	Msg    string
}
func (e *HttpError) Error() string { return fmt.Sprintf("%d: %s", e.Status, e.Msg) }

var httpErr *HttpError
if errors.As(err, &httpErr) && httpErr.Status == 404 {
	fmt.Println("Resource missing")
}
```

```Rust
// Rust
enum ApiError {
	Http { status: u16, msg: String },
	Network,
}

match err {
	ApiError::Http { status: 404, .. } => println!("Resource missing"),
	ApiError::Http { status, msg } => println!("Failed ({status}): {msg}"),
	ApiError::Network => println!("Connection dropped"),
}
```

**3. Adding context while bubbling up (`fmt.Errorf` vs. `anyhow`)**

```Go
// Go
func initApp() error {
	if err := loadConfig(); err != nil {
		return fmt.Errorf("init app: %w", err)
	}
	return nil
}
```

```Rust
// Rust (with anyhow)
use anyhow::{Context, Result};

fn init_app() -> Result<()> {
    load_config().context("init app")?;
    Ok(())
}
```

**4. Ignoring an error intentionally (`_` vs. `let _ =` / `.ok()`)**

```Go
// Go
_ = os.Remove("temp.txt")
```

```Rust
// Rust
let _ = std::fs::remove_file("temp.txt");
// Or, convert Result<T, E> into Option<T> and ignore the error:
let maybe_text = std::fs::read_to_string("temp.txt").ok();
```

**5. Running cleanup on failure (`defer` vs. `Drop`)**

```Go
// Go
tx, err := db.Begin()
if err != nil {
    return err
}
defer tx.Rollback()

if _, err := tx.Exec("INSERT ..."); err != nil {
    return err // Rollback happens here
}
return tx.Commit()
```

```Rust
// Rust (sqlx implements Drop on transactions)
let mut tx = db.begin().await?;
sqlx::query("INSERT ...").execute(&mut *tx).await?;
tx.commit().await?;
// If `?` returns early, `tx` goes out of scope and rolls back automatically
```

---

## Generics & Interfaces / Traits

### Defining & Implementing Contracts (Implicit vs. Explicit)

In Go, any struct that happens to have the right methods satisfies an interface automatically. In Rust, you must explicitly declare that a struct implements a trait.

**Go** (implicit / duck typing)

```Go
type Notifier interface {
	Send(msg string) error
}

type Email struct{ Address string }

func (e Email) Send(msg string) error {
	fmt.Printf("Email to %s: %s\n", e.Address, msg)
	return nil
}
```

**Rust** (explicit `impl Trait for Type`)

```Rust
trait Notifier {
    fn send(&self, msg: &str) -> Result<(), String>;
}

struct Email {
    address: String,
}

impl Notifier for Email {
    fn send(&self, msg: &str) -> Result<(), String> {
        println!("Email to {}: {msg}", self.address);
        Ok(())
    }
}
```

### Static vs. Dynamic Dispatch

| | Go | Rust |
|---|---|---|
| Default | Dynamic dispatch (runtime `itable` lookup) | Static dispatch (`impl Trait` — zero-cost monomorphization) |
| Mixed collections | Slice of interface holds any type | `Box<dyn Trait>` or `&dyn Trait` |

**Rust** (static vs. dynamic)

```Rust
// 1. Static dispatch (fastest): compiler generates a copy per type
fn alert_one(target: &impl Notifier, msg: &str) {
    let _ = target.send(msg);
}

// 2. Dynamic dispatch (like Go): needed when a Vec holds different types
fn alert_all(targets: &[Box<dyn Notifier>], msg: &str) {
    for t in targets {
        let _ = t.send(msg);
    }
}
```

### Generic Functions & Constraints

**Go**

```Go
type Number interface {
	~int | ~int64 | ~float64
}

func Sum[T Number](items []T) T {
	var total T
	for _, v := range items {
		total += v
	}
	return total
}
```

**Rust**

```Rust
use std::ops::Add;

fn sum<T>(items: &[T]) -> T
where
    T: Add<Output = T> + Default + Copy,
{
    items.iter().copied().fold(T::default(), |acc, x| acc + x)
}
```

### Generic Data Structures (In-Memory Repository)

**Go**

```Go
type Repository[T any] struct {
	items map[string]T
}

func NewRepository[T any]() *Repository[T] {
	return &Repository[T]{items: make(map[string]T)}
}

func (r *Repository[T]) Save(id string, item T) {
	r.items[id] = item
}

func (r *Repository[T]) Find(id string) (T, bool) {
	val, ok := r.items[id]
	return val, ok
}
```

**Rust**

```Rust
use std::collections::HashMap;

struct Repository<T> {
    items: HashMap<String, T>,
}

impl<T> Repository<T> {
    fn new() -> Self {
        Self { items: HashMap::new() }
    }

    fn save(&mut self, id: String, item: T) {
        self.items.insert(id, item);
    }

    fn find(&self, id: &str) -> Option<&T> {
        self.items.get(id)
    }
}
```

### Rust Trait "Superpowers" (No Direct Go Equivalent)

1. **Extension traits:** Add methods to foreign types (`impl MyTrait for String`) without wrapping.
2. **Operator overloading:** Implement `Add` (`+`), `PartialEq` (`==`), `Index` (`[]`), etc.
3. **Default implementations:** Traits can provide working method bodies; Go interfaces only declare signatures.

---

## Smart Pointers & Memory Patterns

In Go, `*T` handles almost every memory pattern because a GC tracks references at runtime. In Rust, there is no GC, so Rust splits Go's single `*T` into specialized smart pointers depending on who owns the data, whether it's shared, and whether it's accessed across threads.

### Master Translation Map

| Go Pattern | Rust Equivalent | What It Actually Does |
|---|---|---|
| `*T` (heap pointer / recursive struct) | `Box<T>` | Single owner on the heap. Freed when the `Box` goes out of scope. |
| `*T` (shared across single thread) | `Rc<T>` | Multiple owners (single-threaded). Reference counts at runtime; freed at 0. Not thread-safe. |
| `*T` (shared across goroutines) | `Arc<T>` | Multiple owners (thread-safe). Atomic reference counting; safe across threads. |
| Mutating through a shared `*T` | `RefCell<T>` / `Cell<T>` | Interior mutability (single-threaded). Moves borrow-checking to runtime (panics if violated). |
| `sync.Mutex` + struct fields | `Arc<Mutex<T>>` | Thread-safe shared mutation. `Arc` lets multiple threads own the lock; `Mutex` ensures one writer at a time. |
| `sync.RWMutex` + struct fields | `Arc<RwLock<T>>` | Multiple readers / single writer. |

### Side-by-Side Patterns

**Pattern A: Recursive data structures (linked lists / trees)**

```Go
// Go
type Node struct {
	Val  int
	Next *Node
}
head := &Node{Val: 1, Next: &Node{Val: 2, Next: nil}}
```

```Rust
// Rust
struct Node {
    val: i32,
    next: Option<Box<Node>>,
}

let head = Node {
    val: 1,
    next: Some(Box::new(Node { val: 2, next: None })),
};
```

**Pattern B: Shared read-only config across tasks**

```Go
// Go
type Config struct { ApiKey string }

func startWorkers(cfg *Config) {
	for i := 0; i < 3; i++ {
		go func() {
			fmt.Println(cfg.ApiKey)
		}()
	}
}
```

```Rust
// Rust
use std::sync::Arc;
use std::thread;

struct Config { api_key: String }

fn start_workers(cfg: Arc<Config>) {
    for _ in 0..3 {
        let cfg_clone = Arc::clone(&cfg);
        thread::spawn(move || {
            println!("{}", cfg_clone.api_key);
        });
    }
}
```

**Pattern C: Thread-safe shared state (the Mutex difference)**

In Go, `sync.Mutex` sits _next to_ the data it protects (relying on discipline). In Rust, the data lives _inside_ the `Mutex`—the compiler prevents touching `T` unless you lock first.

```Go
// Go
type Counter struct {
	mu    sync.Mutex
	value int
}

func (c *Counter) Inc() {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.value++
}
```

```Rust
// Rust
use std::sync::{Arc, Mutex};

struct Counter {
    value: Arc<Mutex<i32>>,
}

impl Counter {
    fn inc(&self) {
        let mut num = self.value.lock().unwrap();
        *num += 1;
        // Lock auto-released when `num` goes out of scope
    }
}
```

### What Are `Rc` / `Arc` / `RefCell` and Why Doesn't Go Need Them?

If you wrap data in `Arc` (shared ownership), Rust forces that data to be read-only so two owners don't overwrite each other. To mutate shared data on a single thread, combine them into `Arc<Mutex<T>>` or `Rc<RefCell<T>>`.

- `Arc` / `Rc`: multiple owners.
- `RefCell`: `.borrow_mut()` for a temporary mutable reference, enforcing "only one writer at a time" at runtime instead of compile time.

Go doesn't need these because Go allows unrestricted mutation through any `*T` pointer at any time.

### Quick Rule of Thumb for Rust Pointers

- Pass data to a function? Use `&T` or `&mut T` (zero overhead, no smart pointer).
- Recursive struct or trait object? Use `Box<T>`.
- Shared ownership across threads? Use `Arc<T>` (read-only) or `Arc<Mutex<T>>` / `Arc<RwLock<T>>` (read/write).

---

## JSON Serialization & HTTP Requests

Go relies on the standard library (`encoding/json`, `net/http`) using runtime reflection. Rust uses external crates (`serde`, `reqwest`) that generate zero-cost serialization code at compile time.

### JSON Struct Mapping & Field Tags

| Feature | Go (`encoding/json`) | Rust (`serde`) |
|---|---|---|
| Enable JSON | Exported (capitalized) struct fields | `#[derive(Serialize, Deserialize)]` |
| Rename field | `` ID int `json:"user_id"` `` | `#[serde(rename = "user_id")] user_id: u64` |
| Rename all fields | Manual tags on every field | `#[serde(rename_all = "camelCase")]` (on struct) |
| Omit if empty / none | `` Bio string `json:"bio,omitempty"` `` | `#[serde(skip_serializing_if = "Option::is_none")]` |
| Ignore field | `` Secret string `json:"-"` `` | `#[serde(skip)] secret: String` |
| Default if missing | Zero value automatically used | `#[serde(default)] retries: u32` |

### Side-by-Side: Structs, Marshal & Unmarshal

**Go**

```Go
package main

import (
	"encoding/json"
	"fmt"
)

type User struct {
	ID       int    `json:"id"`
	Username string `json:"username"`
	Email    string `json:"email,omitempty"`
	Password string `json:"-"`
}

func main() {
	u := User{ID: 1, Username: "gopher", Password: "secret"}
	bytes, _ := json.Marshal(u)
	fmt.Println(string(bytes)) // {"id":1,"username":"gopher"}

	raw := `{"id":2,"username":"ferris","email":"ferris@rust-lang.org"}`
	var parsed User
	_ = json.Unmarshal([]byte(raw), &parsed)
	fmt.Printf("%+v\n", parsed)
}
```

**Rust**

```Rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
struct User {
    id: u64,
    username: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    email: Option<String>,
    #[serde(skip)]
    password: String,
}

fn main() -> Result<(), serde_json::Error> {
    let u = User {
        id: 1,
        username: "ferris".into(),
        email: None,
        password: "secret".into(),
    };
    let json_str = serde_json::to_string(&u)?;
    println!("{json_str}"); // {"id":1,"username":"ferris"}

    let raw = r#"{"id":2,"username":"gopher","email":"go@golang.org"}"#;
    let parsed: User = serde_json::from_str(raw)?;
    println!("{parsed:?}");
    Ok(())
}
```

### Side-by-Side: HTTP POST with JSON

**Go** (`net/http`)

```Go
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
	"net/http"
	"time"
)

type LoginReq struct {
	User string `json:"user"`
}

type LoginResp struct {
	Token string `json:"token"`
}

func login(url string, payload LoginReq) (LoginResp, error) {
	body, err := json.Marshal(payload)
	if err != nil {
		return LoginResp{}, err
	}

	client := &http.Client{Timeout: 10 * time.Second}
	req, err := http.NewRequest(http.MethodPost, url, bytes.NewBuffer(body))
	if err != nil {
		return LoginResp{}, err
	}
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("Authorization", "Bearer my-token")

	resp, err := client.Do(req)
	if err != nil {
		return LoginResp{}, err
	}
	defer resp.Body.Close()

	if resp.StatusCode >= 400 {
		return LoginResp{}, fmt.Errorf("bad status: %s", resp.Status)
	}

	var out LoginResp
	if err := json.NewDecoder(resp.Body).Decode(&out); err != nil {
		return LoginResp{}, err
	}
	return out, nil
}
```

**Rust** (`reqwest` + `tokio`)

```Rust
use serde::{Deserialize, Serialize};
use std::time::Duration;

#[derive(Serialize)]
struct LoginReq {
    user: String,
}

#[derive(Deserialize)]
struct LoginResp {
    token: String,
}

async fn login(url: &str, payload: &LoginReq) -> Result<LoginResp, reqwest::Error> {
    let client = reqwest::Client::builder()
        .timeout(Duration::from_secs(10))
        .build()?;

    let out = client
        .post(url)
        .bearer_auth("my-token")
        .json(payload)
        .send()
        .await?
        .error_for_status()?
        .json::<LoginResp>()
        .await?;

    Ok(out)
}
```

### Handling Dynamic / Untyped JSON

- **Go:** Unmarshal into `map[string]any` and use type assertions (`data["key"].(string)`).
- **Rust:** Deserialize into `serde_json::Value` and index safely (`data["key"].as_str()` returns `Option<&str>`).

> **Key takeaways:** Go fails at _runtime_ if a field isn't exported or has a malformed tag. Rust fails at _compile time_ if a nested struct doesn't also derive `Deserialize`. Serde can also parse polymorphic JSON directly into a Rust `enum` (untagged enums), avoiding custom `UnmarshalJSON` methods.

---

## Concurrency & Worker Pools

Go bakes lightweight green threads (goroutines) and channels directly into the runtime. Rust separates OS threads (`std`) from async tasks (external runtimes like Tokio) to preserve zero-cost abstractions and compile-time thread safety.

### Concurrency Primitives Map

| Concept | Go | Rust (std / Tokio) |
|---|---|---|
| Spawn background task | `go doWork()` | `tokio::spawn(async move { do_work().await });` (or `std::thread::spawn`) |
| Wait for multiple tasks | `sync.WaitGroup` | `tokio::task::JoinSet` (or `futures::future::join_all`) |
| Channels | `ch := make(chan Job, 10)` | `let (tx, rx) = tokio::sync::mpsc::channel(10);` |
| Broadcast / fan-out | `close(ch)` wakes all readers | `tokio::sync::broadcast` or `tokio::sync::watch` |
| Select / multiplexing | `select { case v := <-ch1: ... case <-ctx.Done(): ... }` | `tokio::select! { Some(v) = rx.recv() => ..., _ = token.cancelled() => ... }` |
| Cancellation / timeouts | `context.WithCancel` / `context.WithTimeout` | `tokio::time::timeout(...)` or `tokio_util::sync::CancellationToken` |

### Side-by-Side: Concurrent Worker Pool

In Go, multiple workers read from the same `chan Job` (channels are MPMC). In Rust, standard/Tokio `mpsc` channels have one receiver, so you wrap `rx` in `Arc<Mutex<...>>` or use `async-channel`.

**Go** (goroutines + channels + `WaitGroup`)

```Go
package main

import (
	"fmt"
	"sync"
	"time"
)

func worker(id int, jobs <-chan int, results chan<- int, wg *sync.WaitGroup) {
	defer wg.Done()
	for job := range jobs {
		time.Sleep(50 * time.Millisecond)
		fmt.Printf("Worker %d processed job %d\n", id, job)
		results <- job * 2
	}
}

func main() {
	jobs := make(chan int, 10)
	results := make(chan int, 10)
	var wg sync.WaitGroup

	for w := 1; w <= 3; w++ {
		wg.Add(1)
		go worker(w, jobs, results, &wg)
	}

	for j := 1; j <= 5; j++ {
		jobs <- j
	}
	close(jobs)

	go func() {
		wg.Wait()
		close(results)
	}()

	for res := range results {
		fmt.Println("Result:", res)
	}
}
```

**Rust** (Tokio tasks + `mpsc` + `JoinSet`)

```Rust
use std::sync::Arc;
use std::time::Duration;
use tokio::sync::{mpsc, Mutex};
use tokio::task::JoinSet;

#[tokio::main]
async fn main() {
    let (job_tx, job_rx) = mpsc::channel::<i32>(10);
    let (res_tx, mut res_rx) = mpsc::channel::<i32>(10);

    let shared_rx = Arc::new(Mutex::new(job_rx));
    let mut workers = JoinSet::new();

    for id in 1..=3 {
        let rx = Arc::clone(&shared_rx);
        let tx = res_tx.clone();

        workers.spawn(async move {
            loop {
                let job = { rx.lock().await.recv().await };
                match job {
                    Some(j) => {
                        tokio::time::sleep(Duration::from_millis(50)).await;
                        println!("Worker {id} processed job {j}");
                        let _ = tx.send(j * 2).await;
                    }
                    None => break,
                }
            }
        });
    }

    drop(res_tx);

    for j in 1..=5 {
        job_tx.send(j).await.unwrap();
    }
    drop(job_tx);

    while let Some(res) = res_rx.recv().await {
        println!("Result: {res}");
    }

    while workers.join_next().await.is_some() {}
}
```

### Three Critical Concurrency Differences

1. **Closing channels** (`close(ch)` vs. `drop(tx)`): In Go you explicitly close; sending to a closed channel panics. In Rust, channels close automatically when the last sender is dropped—impossible to send to a closed channel or double-close at compile time.
2. **Data race prevention** (`Send` & `Sync` traits): Go detects races at runtime (`go run -race`). Rust prevents them at compile time; non-thread-safe types rejected by `tokio::spawn`.
3. **Blocking inside async** (`time.Sleep` vs. `tokio::time::sleep`): In Go, blocking calls park the goroutine. In Rust async, `std::thread::sleep` blocks the entire Tokio worker thread—use `tokio::time::sleep` or `tokio::task::spawn_blocking`.

---

## HTTP Servers & Routing

Go's `net/http` `ServeMux` is production-ready out of the box with imperative `ResponseWriter` handlers. Rust's `axum` uses type-safe "extractors" and `IntoResponse` traits for declarative input parsing and output serialization.

### Routing & Handler Concepts Map

| Concept | Go (`net/http` ServeMux) | Rust (`axum`) |
|---|---|---|
| Route registration | `mux.HandleFunc("GET /users/{id}", handler)` | `Router::new().route("/users/{id}", get(handler))` |
| Path parameters | `id := r.PathValue("id")` | Extracted & parsed in function signature via `Path` extractor |
| Query parameters | `q := r.URL.Query().Get("search")` | Deserialized via `serde` |
| JSON request body | `json.NewDecoder(r.Body).Decode(&req)` | Automatically validated & parsed via `Json` extractor |
| JSON response | `w.Header().Set(...)` + `json.NewEncoder(w).Encode(res)` | Return `(StatusCode::CREATED, Json(res))` |
| Shared app state | Struct methods (`func (app *App) getUser(...)`) | `State` extractor |
| Middleware | `func(next http.Handler) http.Handler` | Tower layers (`.layer(...)` or `axum::middleware::from_fn`) |

### Side-by-Side: Mini REST API

**Go** (`net/http`, Go 1.22+ routing)

```Go
package main

import (
	"encoding/json"
	"net/http"
	"sync"
)

type User struct {
	ID   string `json:"id"`
	Name string `json:"name"`
}

type App struct {
	mu    sync.RWMutex
	users map[string]User
}

func (a *App) getUser(w http.ResponseWriter, r *http.Request) {
	id := r.PathValue("id")

	a.mu.RLock()
	user, exists := a.users[id]
	a.mu.RUnlock()

	if !exists {
		http.Error(w, "user not found", http.StatusNotFound)
		return
	}

	w.Header().Set("Content-Type", "application/json")
	_ = json.NewEncoder(w).Encode(user)
}

func (a *App) createUser(w http.ResponseWriter, r *http.Request) {
	var u User
	if err := json.NewDecoder(r.Body).Decode(&u); err != nil {
		http.Error(w, "invalid json", http.StatusBadRequest)
		return
	}

	a.mu.Lock()
	a.users[u.ID] = u
	a.mu.Unlock()

	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusCreated)
	_ = json.NewEncoder(w).Encode(u)
}

func main() {
	app := &App{users: make(map[string]User)}
	mux := http.NewServeMux()

	mux.HandleFunc("GET /users/{id}", app.getUser)
	mux.HandleFunc("POST /users", app.createUser)

	_ = http.ListenAndServe(":8080", mux)
}
```

**Rust** (`axum` + `tokio` + `serde`)

```Rust
use axum::{
    extract::{Path, State},
    http::StatusCode,
    routing::{get, post},
    Json, Router,
};
use serde::{Deserialize, Serialize};
use std::{
    collections::HashMap,
    sync::{Arc, RwLock},
};

#[derive(Clone, Serialize, Deserialize)]
struct User {
    id: String,
    name: String,
}

struct AppState {
    users: RwLock<HashMap<String, User>>,
}

async fn get_user(
    State(state): State<Arc<AppState>>,
    Path(id): Path<String>,
) -> Result<Json<User>, StatusCode> {
    let users = state.users.read().unwrap();
    users
        .get(&id)
        .cloned()
        .map(Json)
        .ok_or(StatusCode::NOT_FOUND)
}

async fn create_user(
    State(state): State<Arc<AppState>>,
    Json(user): Json<User>,
) -> (StatusCode, Json<User>) {
    let mut users = state.users.write().unwrap();
    users.insert(user.id.clone(), user.clone());
    (StatusCode::CREATED, Json(user))
}

#[tokio::main]
async fn main() {
    let state = Arc::new(AppState {
        users: RwLock::new(HashMap::new()),
    });

    let app = Router::new()
        .route("/users/{id}", get(get_user))
        .route("/users", post(create_user))
        .with_state(state);

    let listener = tokio::net::TcpListener::bind("0.0.0.0:8080").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

### Key Architectural Differences

1. **Declarative extractors vs. imperative parsing:** In Go, forgetting `return` after `http.Error(...)` causes execution to continue and write a second response body. In `axum`, handlers return `Result<T, E>` where both implement `IntoResponse`, making it impossible to accidentally write two responses.
2. **State management:** Go attaches handlers as methods on an `*App` struct. `axum` handlers are standalone `async` functions; shared state is injected via the `State` extractor.
3. **Middleware:** Go wraps `http.Handler` directly and passes values via `r.Context()`. `axum` runs on **Tower** (`tower::Service`), so timeouts, rate limiters, tracing, and compression work across HTTP and gRPC (`tonic`).

---

## Project Layout, Modules & Testing

Go organizes code around filesystem directories (every file in a folder shares a `package`). Rust organizes code around an explicit module tree rooted at `src/main.rs` or `src/lib.rs` (files only exist if declared with `mod`).

### Project Directory Layout

```
Go Project Layout                          Rust (Cargo) Project Layout
├── go.mod            (Dependencies)       ├── Cargo.toml        (Dependencies & metadata)
├── go.sum            (Lockfile)           ├── Cargo.lock        (Lockfile)
├── main.go           (Entry point)        ├── src/
└── internal/                              │   ├── main.rs       (Binary entry point)
    └── auth/                              │   ├── lib.rs        (Library root; shares code with tests)
        ├── auth.go       (package auth)   │   └── auth/
        ├── token.go      (package auth)   │       ├── mod.rs    (Declares submodules in folder)
        └── auth_test.go  (Unit tests)     │       └── token.rs  (Submodule `auth::token`)
                                           └── tests/
                                               └── api_test.rs   (Integration tests)
```

### Modules, Imports & Visibility Map

| Concept | Go | Rust |
|---|---|---|
| Root definition | `module ...` in `go.mod` | `[package] name = "..."` in `Cargo.toml` |
| Registering a file | Automatic (any `.go` file in folder is included) | Must declare `mod token;` in `lib.rs`, `main.rs`, or `mod.rs` |
| Importing items | `import "..."` | `use crate::auth::token::verify;` |
| Re-exporting | Wrapper functions/types in parent package | `pub use token::verify;` (flattens deep module paths) |
| Public visibility | Capitalized identifier (`func Verify()`) | `pub` keyword (`pub fn verify()`) |
| Package-private | Lowercase identifier (`func helper()`) | Default (private to current module & its children) |
| Internal / crate-only | `internal/` directory convention | `pub(crate) fn helper()` (visible anywhere inside your crate) |

### Side-by-Side: Modules & Visibility

**Go** (`internal/auth/token.go` & `auth.go`)

```Go
// File: internal/auth/token.go
package auth

func parseSecret() string {
	return "s3cr3t"
}

// File: internal/auth/auth.go
package auth

func Login(user string) bool {
	secret := parseSecret()
	return user != "" && secret != ""
}
```

**Rust** (`src/auth/mod.rs` & `src/auth/token.rs`)

```Rust
// File: src/auth/token.rs
pub(super) fn parse_secret() -> &'static str {
    "s3cr3t"
}

// File: src/auth/mod.rs
mod token;

pub fn login(user: &str) -> bool {
    let secret = token::parse_secret();
    !user.is_empty() && !secret.is_empty()
}
```

### Testing: Unit Tests & Integration Tests

Go places tests in separate `*_test.go` files. Rust puts unit tests directly inside the source file under `#[cfg(test)]`, and black-box integration tests in `tests/`.

**Go** (`internal/auth/auth_test.go`)

```Go
package auth

import "testing"

func TestLogin(t *testing.T) {
	if !Login("alice") {
		t.Fatalf("expected valid user to log in")
	}

	if Login("") {
		t.Errorf("expected empty user to fail")
	}
}
```

**Rust** (`src/auth/mod.rs`)

```Rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_login() {
        assert!(login("alice"));
        assert!(!login(""));
    }

    #[test]
    #[should_panic(expected = "invalid")]
    fn test_panic_case() {
        panic!("invalid input");
    }
}
```

**Test commands**

| | Go | Rust |
|---|---|---|
| Run all tests | `go test ./...` | `cargo test` |
| Run specific test | `go test -run TestLogin ./...` | `cargo test test_login` |
| Show output in passing tests | `go test -v ./...` | `cargo test -- --nocapture` |

> **Key takeaways:** Go's `internal/` = Rust's `pub(crate)`. Rust projects almost always have both `src/lib.rs` and `src/main.rs`; keeping `main.rs` as a tiny wrapper that calls into `lib.rs` lets integration tests in `tests/` import everything cleanly.

---

## Quick-Reference Cheat Sheet

### Core Mental Shifts (Top Gotchas)

| Topic | The Go Mindset | The Rust Trap / Gotcha | The Rust Rule of Thumb |
|---|---|---|---|
| Memory & Pointers | Pass `*T` everywhere; GC cleans up. | Passing references across threads or storing references in structs without lifetimes. | Use `&T` to borrow temporarily, `Box<T>` for recursive heap types, `Arc<T>` for shared ownership across threads. |
| Mutability & Locking | Variables are mutable; `sync.Mutex` sits next to data. | Forgetting `mut`, or having two mutable references at once. | Everything is immutable (`let`) unless `let mut`. Wrap shared mutable data inside `Arc<Mutex<T>>`. |
| Strings & Slices | `string` and `[]T` are cheap descriptors over GC memory. | Mixing up `String` vs. `&str` or `Vec<T>` vs. `&[T]`. | Accept `&str` and `&[T]` in arguments; return owned `String` and `Vec<T>`. |
| Nullability & Errors | `nil` pointers and `(val, error)` with `if err != nil`. | Looking for `nil` or forgetting to handle a `Result`. | Use `Option<T>` (`Some`/`None`) for missing values; `Result<T, E>` + `?` for errors. |
| Interfaces / Traits | Implicit duck typing; dynamic dispatch by default. | Expecting a struct to satisfy a trait just by having the method. | Explicitly write `impl Trait for Struct`. Use `&impl Trait` (static) or `Box<dyn Trait>` (mixed collections). |
| Concurrency | `go func()`, `close(ch)`, blocking calls work anywhere. | Calling `std::thread::sleep` or `std::fs` inside `async`, blocking the runtime. | Drop the sender (`drop(tx)`) to close a channel. Use async-aware I/O (`tokio::time::sleep`) inside `async`. |
| Project & Modules | Every `.go` file in a folder is part of that `package`. | Creating a new `.rs` file and wondering why the compiler ignores it. | Files don't exist until mounted with `mod filename;`. Keep unit tests inside the file under `#[cfg(test)]`. |

### Everyday Syntax & Idiom Translator

| Task | Go | Rust |
|---|---|---|
| Variables | `x := 5` (mutable) | `let x = 5;` (immutable) / `let mut x = 5;` (mutable) |
| Map lookup / insert | `val, ok := m[k]` / `m[k]++` | `m.get(&k)` (returns `Option<&V>`) / `*m.entry(k).or_insert(0) += 1;` |
| Error propagation | `v, err := fn()` / `if err != nil { return err }` | `let v = fn()?;` |
| Error context | `fmt.Errorf("step: %w", err)` | `fn().context("step")?` (with `anyhow`) |
| Cleanup on exit | `defer file.Close()` | Automatic via `Drop` when variable leaves scope |
| Transform / filter | `for _, x := range xs { ... }` | `xs.iter().filter(\|&x\| x > 0).map(\|x\| x * 2).collect()` |
| Tagged union / switch | `switch v := x.(type) { case A: ... }` | `match x { Enum::A(val) => ..., _ => ... }` |
| JSON tags | `` ID int `json:"id,omitempty"` `` | `#[serde(rename = "id")] id: u64` etc. |
| Spawn async task | `go doWork()` | `tokio::spawn(async move { do_work().await });` |
| Visibility | `PublicFunc` vs `privateFunc` vs `internal/` | `pub fn` vs `fn` vs `pub(crate) fn` |

### Go Stdlib → Rust Crate Ecosystem Map

Go puts web servers, JSON, and async runtimes in the standard library; Rust keeps `std` minimal and relies on community crates:

- **Async runtime:** Goroutines → `tokio`
- **JSON / serialization:** `encoding/json` → `serde` + `serde_json`
- **HTTP client:** `net/http` (`http.Client`) → `reqwest`
- **HTTP server:** `net/http` (`ServeMux`) → `axum`
- **App error handling:** `fmt.Errorf` / `errors.Is` → `anyhow` (apps) & `thiserror` (libraries)
- **CLI flags:** `flag` → `clap`

### 3-Step Workflow for Writing Rust Without Fighting the Compiler

1. **Clone first, optimize later:** If the borrow checker complains about lifetimes, call `.clone()` to get it compiling and working. Once logic works, remove unnecessary `.clone()` calls by switching to `&` borrows.
2. **Keep `cargo clippy` running:** Run `cargo clippy` instead of just `cargo check`—it catches unidiomatic patterns and shows the exact Rust shortcut.
3. **Lean on `lib.rs`:** Put logic in `src/lib.rs` (and submodules) and keep `src/main.rs` tiny so both unit tests (`#[cfg(test)]`) and integration tests (`tests/`) can import everything cleanly.