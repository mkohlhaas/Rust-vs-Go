# FFI & CGo

Both languages can call C code and expose their own functions to C. Go uses **CGo**; Rust uses **`extern "C"`** blocks and the `libc` crate. This is useful when you want to reuse an existing library without translating it.

## Concept map

| Concept | Go | Rust |
|---|---|---|
| Call C from language | `import "C"` + CGo preamble | `extern "C" { fn ... }` + `libc` crate |
| Export to C | `export` comment + `extern` | `#[no_mangle] pub extern "C" fn ...` |
| C types | `C.int`, `C.char`, `C.size_t` | `libc::c_int`, `libc::c_char`, `libc::size_t` |
| Strings | `C.CString()` / `C.GoString()` | `CStr` / `CString` from `std::ffi` |
| Memory | `C.malloc` / `C.free` | `libc::malloc` / `libc::free` or `Box::into_raw` |
| Build tooling | `CGO_ENABLED=1`, `CGO_CFLAGS`, `CGO_LDFLAGS` | `build.rs` + `cc` crate, `pkg-config` |
| Calling convention | `extern` (Go) / standard C | `extern "C"` |

---

## Side-by-side: Calling a C function

Assume a C library `libmath.so` with:

```c
// math.h
int add(int a, int b);
```

**Go** (CGo)

```Go
package main

/*
#cgo LDFLAGS: -lmath
#include "math.h"
*/
import "C"
import "fmt"

func main() {
	result := C.add(C.int(3), C.int(4))
	fmt.Printf("3 + 4 = %d\n", int(result))
}
```

Build:
```sh
CGO_ENABLED=1 go build -o app
```

**Rust** (`extern "C"` + `libc`)

`Cargo.toml`:
```toml
[dependencies]
libc = "0.2"
```

`build.rs` (tells the linker about `libmath`):
```rust
fn main() {
    println!("cargo:rustc-link-lib=dylib=math");
}
```

`src/main.rs`:
```rust
use libc::c_int;

extern "C" {
    fn add(a: c_int, b: c_int) -> c_int;
}

fn main() {
    unsafe {
        let result = add(3, 4);
        println!("3 + 4 = {}", result);
    }
}
```

Build:
```sh
cargo build --release
```

### Key differences

- **C preamble:** Go embeds C declarations and directives directly in a comment immediately before `import "C"`. Rust keeps them in `extern "C"` blocks and uses `build.rs` / `cc` crate for linker flags.
- **Safety:** Go's CGo calls are not marked `unsafe` syntactically, but they bypass Go's memory safety. Rust requires `unsafe` blocks around all `extern` calls.
- **Types:** Go maps C types through the `C` pseudo-package (`C.int`, `C.char`). Rust uses the `libc` crate (`libc::c_int`, `libc::c_char`) or `std::os::raw`.
- **Strings:** Go converts with `C.CString()` (allocates C memory) and `C.GoString()`. Rust uses `std::ffi::CString` and `CStr` with explicit pointer management.
- **Memory management:** Go's `C.malloc`/`C.free` require manual tracking; Go's GC does not track C heap memory. Rust uses `Box::into_raw` / `Box::from_raw` or `libc::malloc`/`free` with explicit ownership.

---

## Side-by-side: Exporting a function to C

**Go**

```Go
package main

/*
#include <stdio.h>

void go_print(const char* s);
*/
import "C"
import "unsafe"

//export goPrint
func goPrint(s *C.char) {
    fmt.Println(C.GoString(s))
}

func main() {}
```

Build (shared library):
```sh
go build -buildmode=c-shared -o libgo.so .
```

C consumer:
```c
#include <stdio.h>
extern void goPrint(const char* s);
int main() { goPrint("hello from C"); }
```

**Rust**

```Rust
#[no_mangle]
pub extern "C" fn rust_print(s: *const libc::c_char) {
    if s.is_null() {
        return;
    }
    let c_str = unsafe { std::ffi::CStr::from_ptr(s) };
    if let Ok(s) = c_str.to_str() {
        println!("{}", s);
    }
}
```

Build (static library):
```toml
# Cargo.toml
[lib]
crate-type = ["cdylib"]
```

```sh
cargo build --release
```

C consumer:
```c
#include <stdio.h>
void rust_print(const char* s);
int main() { rust_print("hello from C"); }
```

### When to use FFI

- You have an existing C/C++ library you don't want to rewrite.
- You need to call OS APIs that aren't wrapped in the standard library.
- You're embedding a small module of one language inside another.

Avoid FFI when a pure implementation exists in the target language — it adds complexity, build fragility, and safety boundaries.
