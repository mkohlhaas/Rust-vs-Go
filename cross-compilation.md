# Cross-Compilation

Both languages compile to static binaries and support cross-compilation, but the workflow differs: Go cross-compiles trivially with environment variables; Rust requires installing target toolchains via `rustup` and sometimes a C linker for the target.

## Concept map

| Concept | Go | Rust |
|---|---|---|
| Target OS | `GOOS` env var | `rustup target add <triple>` + `--target <triple>` |
| Target arch | `GOARCH` env var | Part of target triple (e.g. `x86_64-unknown-linux-gnu`) |
| CGO / C deps | `CGO_ENABLED=0` disables C; `CC`, `CGO_CFLAGS` for cross | Linker per target (e.g. `x86_64-linux-gnu-gcc`), `.cargo/config.toml` |
| Output binary | Single static binary (default) | Single static binary (default, if no C deps) |
| Install target | N/A (no toolchain install needed) | `rustup target add <triple>` |

---

## Side-by-side: Cross-compile for Linux on macOS

**Go**

```sh
# Cross-compile for Linux amd64 on a macOS host
GOOS=linux GOARCH=amd64 go build -o app-linux-amd64 .

# Cross-compile for Windows amd64
GOOS=windows GOARCH=amd64 go build -o app-windows-amd64.exe .

# Cross-compile for Linux arm64 (e.g. Raspberry Pi)
GOOS=linux GOARCH=arm64 go build -o app-linux-arm64 .
```

If your code uses `cgo` (C dependencies), set `CGO_ENABLED=0` for a pure-Go static binary, or install a cross C toolchain and set `CC`:

```sh
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o app-linux-amd64 .
```

**Rust**

```sh
# 1. Install the target toolchain
rustup target add x86_64-unknown-linux-gnu
rustup target add aarch64-unknown-linux-gnu
rustup target add x86_64-pc-windows-msvc

# 2. Build for the target
cargo build --target x86_64-unknown-linux-gnu --release
cargo build --target aarch64-unknown-linux-gnu --release
cargo build --target x86_64-pc-windows-msvc --release
```

If your crate depends on C libraries, you also need a cross linker for that target. Example `.cargo/config.toml`:

```toml
[target.x86_64-unknown-linux-gnu]
linker = "x86_64-linux-gnu-gcc"

[target.aarch64-unknown-linux-gnu]
linker = "aarch64-linux-gnu-gcc"

[target.x86_64-pc-windows-msvc]
linker = "x86_64-w64-mingw32-gcc"
```

Then:

```sh
cargo build --target x86_64-unknown-linux-gnu --release
```

Binaries land in `target/<triple>/release/your-app`.

---

## Comparison table

| Step | Go | Rust |
|---|---|---|
| Install target support | Nothing — built into the toolchain | `rustup target add <triple>` |
| Specify target | `GOOS=linux GOARCH=amd64` | `--target x86_64-unknown-linux-gnu` |
| Disable C dependencies | `CGO_ENABLED=0` | Avoid crates with C deps, or provide cross linker |
| Cross C compiler | `CC=x86_64-linux-gnu-gcc` `CGO_ENABLED=1` | Linker in `.cargo/config.toml` |
| Output location | Current dir (or `-o`) | `target/<triple>/release/` |
| Static by default | Yes | Yes (if no C dependencies) |

---

## Common target triples (Rust)

| Triple | Meaning |
|---|---|
| `x86_64-unknown-linux-gnu` | Linux 64-bit (glibc) |
| `x86_64-unknown-linux-musl` | Linux 64-bit (musl, fully static) |
| `aarch64-unknown-linux-gnu` | Linux ARM64 |
| `x86_64-pc-windows-msvc` | Windows 64-bit (MSVC) |
| `x86_64-apple-darwin` | macOS 64-bit Intel |
| `aarch64-apple-darwin` | macOS 64-bit Apple Silicon |
| `wasm32-unknown-unknown` | WebAssembly |

For a fully static Linux binary in Rust (like Go's default), use `x86_64-unknown-linux-musl` and `rustup target add x86_64-unknown-linux-musl`.
