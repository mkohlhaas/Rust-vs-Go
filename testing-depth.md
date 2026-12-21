# Testing Depth: Benchmarks & Property-Based Testing

Both languages have built-in unit testing, but their approaches to benchmarks and property-based testing differ. Go includes benchmarks in the standard library (`testing.B`) and property testing via `testing/quick`. Rust puts benchmarks behind a nightly flag (`#![feature(test)]`) or uses the community `criterion` crate, and property testing via `proptest` or `quickcheck`.

## Concept map

| Need | Go | Rust |
|---|---|---|
| Unit tests | `testing` package, `*_test.go` | `#[cfg(test)]`, `#[test]`, `tests/` |
| Run tests | `go test ./...` | `cargo test` |
| Benchmarks | `testing.B` (stdlib) | `criterion` (community) or nightly `test` |
| Run benchmarks | `go test -bench=.` | `cargo bench` (criterion) |
| Property-based | `testing/quick` (stdlib) | `proptest` / `quickcheck` (community) |
| Test doubles / mocks | Hand-written or `mockery` | `mockall` / `mockers` |
| Coverage | `go test -cover` | `tarpaulin` / `grcov` |

---

## Unit tests (recap)

**Go** (`*_test.go` files)

```Go
package auth

import "testing"

func TestLogin(t *testing.T) {
	if !Login("alice") {
		t.Fatalf("expected valid user to log in")
	}
}
```

Run: `go test ./...`

**Rust** (`#[cfg(test)]` inside source, or `tests/`)

```Rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_login() {
        assert!(login("alice"));
    }
}
```

Run: `cargo test`

---

## Benchmarks

**Go** (`testing.B`, stdlib)

```Go
func BenchmarkLogin(b *testing.B) {
	for i := 0; i < b.N; i++ {
		Login("alice")
	}
}
```

Run:
```sh
go test -bench=. -benchmem
```

**Rust** (`criterion`, community crate)

`Cargo.toml`:
```toml
[dev-dependencies]
criterion = "0.5"

[[bench]]
name = "login"
harness = false
```

`benches/login.rs`:
```rust
use criterion::{black_box, criterion_group, criterion_main, Criterion};

fn bench_login(c: &mut Criterion) {
    c.bench_function("login", |b| b.iter(|| login(black_box("alice"))));
}

criterion_group!(benches, bench_login);
criterion_main!(benches);
```

Run:
```sh
cargo bench
```

**Rust** (nightly built-in, unstable)

Requires a nightly toolchain and `#![feature(test)]` in `lib.rs`/`main.rs`:

```rust
#![feature(test)]

extern crate test;

#[bench]
fn bench_login(b: &mut test::Bencher) {
    b.iter(|| login("alice"));
}
```

Run: `cargo +nightly bench`

### Key differences

- **Stability:** Go benchmarks are stable stdlib. Rust stable benchmarks require `criterion`; the built-in `test::Bencher` is nightly-only.
- **Iteration control:** Go's `b.N` is controlled by the testing framework. `criterion` controls iterations automatically and does statistical analysis (outlier detection, confidence intervals).
- **Memory stats:** Go's `-benchmem` reports allocations per op. `criterion` reports time primarily; memory profiling requires separate tools.

---

## Property-based testing

**Go** (`testing/quick`, stdlib)

```Go
import "testing/quick"

func TestConcatReverse(t *testing.T) {
	f := func(a, b string) bool {
		return reverse(a+b) == reverse(b)+reverse(a)
	}
	if err := quick.Check(f, nil); err != nil {
		t.Fatal(err)
	}
}
```

Run: `go test -run TestConcatReverse`

**Rust** (`proptest`, community crate)

`Cargo.toml`:
```toml
[dev-dependencies]
proptest = "1.0"
```

```Rust
use proptest::prelude::*;

proptest! {
    #[test]
    fn concat_reverse(a in ".*", b in ".*") {
        prop_assert_eq!(reverse(&(a.clone() + &b)), reverse(&b) + &reverse(&a));
    }
}
```

Run: `cargo test`

**Rust** (`quickcheck`, community crate)

```Rust
use quickcheck::{quickcheck, TestResult};

fn prop_concat_reverse(a: String, b: String) -> TestResult {
    TestResult::from_bool(reverse(&(a.clone() + &b)) == reverse(&b) + &reverse(&a))
}

fn main() {
    quickcheck(prop_concat_reverse as fn(String, String) -> TestResult);
}
```

### Key differences

- **Standard library:** Go's `testing/quick` is built in. Rust has nothing in std; `proptest` and `quickcheck` are external crates.
- **Shrinking:** Both `proptest` and `quickcheck` shrink failing cases to minimal reproductions. Go's `testing/quick` does not shrink.
- **Composition:** `proptest` uses composable strategies (`"a..z"`, `any::<u32>()`, `prop::collection::vec(...)`). `quickcheck` uses `Arbitrary` trait implementation. `testing/quick` uses reflection on types.

---

## Mocking & test doubles

**Go** — No stdlib mock framework. Common approaches:
- Hand-written interfaces and fake implementations.
- `mockery` (generates mocks from interfaces).

```Go
type UserStore interface {
    Get(id int) (User, error)
}

type FakeStore struct{ Users map[int]User }

func (f *FakeStore) Get(id int) (User, error) {
	return f.Users[id], nil
}
```

**Rust** — `mockall` is the most popular:

```Rust
#[automock]
trait UserStore {
    fn get(&self, id: i32) -> Result<User, Error>;
}

#[test]
fn test_login() {
    let mut mock = MockUserStore::new();
    mock.expect_get().with(predicate::eq(1)).returning(Ok(user));
    // ...
}
```

---

## Coverage

| | Go | Rust |
|---|---|---|
| Tool | `go test -cover` / `go tool cover` | `tarpaulin`, `grcov` + `cargo-tarpaulin` |
| Command | `go test -coverprofile=cover.out` | `cargo tarpaulin` |
| HTML report | `go tool cover -html=cover.out` | `cargo tarpaulin --out Html` |
