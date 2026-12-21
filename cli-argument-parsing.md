# CLI Argument Parsing

Go's standard library has `flag` for basic flags, with **`cobra`** as the dominant choice for production CLIs (subcommands, help generation, shell completion). Rust's standard library has nothing built-in; **`clap`** is the dominant crate, offering derive macros and a builder API.

## Ecosystem map

| Need | Go | Rust |
|---|---|---|
| Basic flags | `flag` (stdlib) | `std::env::args` (manual) or `clap` |
| Production CLI with subcommands | **`cobra`** | **`clap`** |
| Shell completion | `cobra` (built-in) | `clap` (built-in) |
| Help / usage generation | `cobra` (auto) | `clap` (auto) |

---

## Side-by-side: A CLI with subcommands

**Go** (`cobra`)

```Go
package main

import (
	"fmt"
	"os"

	"github.com/spf13/cobra"
)

var name string

var greetCmd = &cobra.Command{
	Use:   "greet",
	Short: "Greet someone",
	RunE: func(cmd *cobra.Command, args []string) error {
		if name == "" {
			return fmt.Errorf("--name is required")
		}
		fmt.Printf("Hello, %s!\n", name)
		return nil
	},
}

var rootCmd = &cobra.Command{Use: "app"}

func init() {
	rootCmd.AddCommand(greetCmd)
	greetCmd.Flags().StringVar(&name, "name", "", "Name to greet")
}

func main() {
	if err := rootCmd.Execute(); err != nil {
		fmt.Println(err)
		os.Exit(1)
	}
}
```

Usage:

```
$ ./app greet --name Alice
Hello, Alice!
```

**Rust** (`clap` derive API)

```Rust
use clap::{Parser, Subcommand};

#[derive(Parser)]
#[command(name = "app")]
struct Cli {
	#[command(subcommand)]
	command: Commands,
}

#[derive(Subcommand)]
enum Commands {
	/// Greet someone
	Greet {
		/// Name to greet
		#[arg(short, long)]
		name: String,
	},
}

fn main() {
	let cli = Cli::parse();

	match cli.command {
		Commands::Greet { name } => {
			println!("Hello, {}!", name);
		}
	}
}
```

Usage:

```
$ ./app greet --name Alice
Hello, Alice!
```

### Key differences

- **Definition style:** `cobra` builds commands imperatively at init time (`AddCommand`, `Flags().StringVar`). `clap` derives the parser from structs at compile time (or uses a builder API).
- **Required flags:** `cobra` checks manually inside `RunE`. `clap` enforces required args automatically via `required = true` or by omission of a default.
- **Subcommands:** `cobra` uses separate `Command` values. `clap` uses an `enum` with `#[command(subcommand)]`.
- **Help output:** Both generate help and usage automatically. `clap`'s derive approach keeps the flag definitions collocated with the struct fields.

---

## Side-by-side: A single flag with a default

**Go** (`flag` stdlib)

```Go
package main

import (
	"flag"
	"fmt"
)

func main() {
	port := flag.Int("port", 8080, "HTTP server port")
	flag.Parse()
	fmt.Printf("Listening on :%d\n", *port)
}
```

**Rust** (`clap` derive)

```Rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
	#[arg(short, long, default_value_t = 8080)]
	port: u16,
}

fn main() {
	let cli = Cli::parse();
	println!("Listening on :{}", cli.port);
}
```

**Rust** (`clap` builder API)

```Rust
use clap::Command;

fn main() {
	let matches = Command::new("app")
		.arg(
			clap::Arg::new("port")
				.short('p')
				.long("port")
				.default_value("8080")
				.value_parser(clap::value_parser!(u16)),
		)
		.get_matches();

	let port: u16 = *matches.get_one("port").unwrap();
	println!("Listening on :{}", port);
}
```

---

## Comparison table

| Feature | `cobra` (Go) | `clap` (Rust) |
|---|---|---|
| Flags | `StringVar`, `IntVar`, etc. on `Command` | `#[arg(...)]` on struct fields or `Arg::new()` |
| Subcommands | Separate `cobra.Command` values | `enum` with `#[command(subcommand)]` |
| Required args | Manual check in `RunE` | `required = true` or no default |
| Default values | `default_value` or manual zero value | `default_value` / `default_value_t` |
| Positional args | `args []string` in `RunE` | `#[arg]` without `long`/`short` |
| Help generation | Automatic | Automatic |
| Shell completion | Built-in | Built-in |
| Validation | Manual in `RunE` | `value_parser`, validators, or manual in `main` |
