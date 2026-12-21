# Build Tags & Conditional Compilation

Both languages let you include or exclude code at compile time based on platform, architecture, or custom conditions. Go uses build constraints (build tags) tied to file names and source comments; Rust uses `#[cfg(...)]` attributes tied to the module system.

## Concept map

| Concept | Go | Rust |
|---|---|---|
| Attribute | Build constraint comment: `//go:build linux` | `#[cfg(...)]` on items |
| File suffix constraint | `foo_linux.go`, `foo_windows.go` (implicit) | `#[cfg(target_os = "linux")]` |
| Custom tags | `//go:build debug` + `-tags debug` | `#[cfg(feature = "debug")]` via Cargo features |
| AND / OR / NOT | `linux && amd64`, `!windows` | `all(...)`, `any(...)`, `not(...)` |
| Compiler flags | `-tags` | `RUSTFLAGS="--cfg feature=\"debug\""` or Cargo `[features]` |
| Runtime check | `runtime.GOOS`, `runtime.GOARCH` | `cfg!()` macro, `std::env::consts::OS` |

---

## Side-by-side: Platform-specific code

**Go** (build tag comment + implicit file suffix)

`foo_linux.go`:
```Go
//go:build linux

package main

import "fmt"

func platformPath() string {
	return "/tmp"
}
```

`foo_windows.go`:
```Go
//go:build windows

package main

import "fmt"

func platformPath() string {
	return "C:\\Temp"
}
```

`foo.go` (shared):
```Go
package main

import "fmt"

func main() {
	fmt.Println(platformPath())
}
```

**Rust** (`#[cfg(target_os = ...)]`)

```Rust
#[cfg(target_os = "linux")]
fn platform_path() -> &'static str {
    "/tmp"
}

#[cfg(target_os = "windows")]
fn platform_path() -> &'static str {
    r"C:\Temp"
}

fn main() {
    println!("{}", platform_path());
}
```

### Key differences

- **File-based vs. attribute-based:** Go can exclude entire files via filename suffix (`_linux.go`) without any code annotation. Rust requires every platform-specific item to carry `#[cfg(...)]`; there is no implicit file-suffix exclusion (though `mod.rs` / `mod` declarations can be cfg-gated).
- **Placement:** Go build constraints go at the very top of the file, before `package`, separated by a blank line. Rust `#[cfg(...)]` goes directly on the item (function, struct, module, `use`, etc.).
- **Custom conditions:** Go uses arbitrary build tags passed via `-tags`. Rust uses Cargo `[features]` in `Cargo.toml` combined with `#[cfg(feature = "...")]`, or raw compiler cfgs via `RUSTFLAGS`.

---

## Side-by-side: Custom build flag

**Go**

`debug.go`:
```Go
//go:build debug

package main

const Debug = true
```

`release.go`:
```Go
//go:build !debug

package main

const Debug = false
```

Build:
```sh
go build -tags debug   # Debug = true
go build               # Debug = false
```

**Rust**

`Cargo.toml`:
```toml
[features]
default = []
debug = []
```

`src/main.rs`:
```Rust
#[cfg(feature = "debug")]
const DEBUG: bool = true;

#[cfg(not(feature = "debug"))]
const DEBUG: bool = false;

fn main() {
    if DEBUG {
        println!("debug mode");
    }
}
```

Build:
```sh
cargo build --features debug   # DEBUG = true
cargo build                    # DEBUG = false
```

---

## Side-by-side: Multiple conditions (AND / OR)

**Go**

```Go
//go:build linux && amd64
```

```Go
//go:build linux || darwin
```

```Go
//go:build !windows
```

**Rust**

```Rust
#[cfg(all(target_os = "linux", target_arch = "x86_64"))]
```

```Rust
#[cfg(any(target_os = "linux", target_os = "macos"))]
```

```Rust
#[cfg(not(target_os = "windows"))]
```

---

## Runtime inspection

**Go**

```Go
import "runtime"

fmt.Println(runtime.GOOS)   // "linux", "windows", "darwin"
fmt.Println(runtime.GOARCH) // "amd64", "arm64", "386"
```

**Rust**

```Rust
use std::env::consts;

println!("{}", consts::OS);   // "linux", "windows", "macos"
println!("{}", consts::ARCH); // "x86_64", "aarch64", "x86"
```

Or compile-time via `cfg!`:
```Rust
if cfg!(target_os = "linux") {
    // compiled only on Linux
}
```
