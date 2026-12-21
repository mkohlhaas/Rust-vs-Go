# Database Access & SQL

Go puts a database abstraction in the standard library (`database/sql`) and keeps drivers separate. Rust keeps `std` minimal and relies on community crates — **`sqlx`** for ergonomic query execution and **`diesel`** for a type-safe ORM/query builder. Code generation tools (`sqlc` in Go, `diesel-cli` in Rust) are common in both ecosystems.

## Ecosystem map

| Layer | Go | Rust |
|---|---|---|
| Standard library | `database/sql` + driver | None (drivers are external crates) |
| Ergonomic queries | `database/sql` directly | **`sqlx`** |
| Type-safe ORM / query builder | **`sqlc`** (code gen from SQL) | **`diesel`** |
| Migrations | External (`golang-migrate`, `sqlc`) | **`diesel-cli`** |

---

## Side-by-side: Querying a row

**Go** (`database/sql` + `pgx` driver)

```Go
package main

import (
	"context"
	"database/sql"
	"fmt"
	"log"

	_ "github.com/jackc/pgx/v5/stdlib"
)

type User struct {
	ID    int
	Name  string
	Email string
}

func getUser(db *sql.DB, id int) (User, error) {
	var u User
	err := db.QueryRowContext(
		context.Background(),
		"SELECT id, name, email FROM users WHERE id = $1",
		id,
	).Scan(&u.ID, &u.Name, &u.Email)
	if err != nil {
		return User{}, err
	}
	return u, nil
}

func main() {
	db, err := sql.Open("pgx", "postgres://user:pass@localhost/mydb?sslmode=disable")
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()

	u, err := getUser(db, 1)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("%+v\n", u)
}
```

**Rust** (`sqlx` + `tokio-postgres`)

```Rust
use sqlx::postgres::PgPool;

#[derive(sqlx::FromRow)]
struct User {
    id: i32,
    name: String,
    email: String,
}

async fn get_user(pool: &PgPool, id: i32) -> Result<User, sqlx::Error> {
    let user = sqlx::query_as!(
        User,
        "SELECT id, name, email FROM users WHERE id = $1",
        id
    )
    .fetch_one(pool)
    .await?;
    Ok(user)
}

#[tokio::main]
async fn main() -> Result<(), sqlx::Error> {
    let pool = PgPool::connect("postgres://user:pass@localhost/mydb").await?;
    let user = get_user(&pool, 1).await?;
    println!("{user:?}");
    Ok(())
}
```

### Key differences

- **Connection handling:** Go's `sql.DB` is a connection pool by itself; you call `sql.Open` once and reuse it. Rust's `sqlx::PgPool` is an explicit pool you pass around (often wrapped in `Arc`).
- **Scanning:** Go uses `Scan(&dest, ...)` into pointers. Rust's `sqlx` uses `query_as!` macros that map rows directly into structs at compile time (with `FromRow` derive) or into primitive types.
- **Placeholders:** Go's `database/sql` uses driver-specific placeholders (`$1` for pgx, `?` for mysql/sqlite). Rust's `sqlx` uses `$1` for Postgres, `?` for SQLite/MySQL.
- **Compile-time checking:** `sqlc` (Go) and `diesel` (Rust) both validate SQL against your schema at compile/build time. `sqlx` also offers `query_as!` with compile-time checking when connected to a live database during build.

---

## Side-by-side: Inserting a row

**Go**

```Go
func createUser(db *sql.DB, name, email string) (int, error) {
	var id int
	err := db.QueryRowContext(
		context.Background(),
		"INSERT INTO users (name, email) VALUES ($1, $2) RETURNING id",
		name, email,
	).Scan(&id)
	return id, err
}
```

**Rust** (`sqlx`)

```Rust
async fn create_user(pool: &PgPool, name: &str, email: &str) -> Result<i32, sqlx::Error> {
    let row = sqlx::query!(
        "INSERT INTO users (name, email) VALUES ($1, $2) RETURNING id",
        name,
        email,
    )
    .fetch_one(pool)
    .await?;
    Ok(row.id)
}
```

---

## Code generation

| Tool | Language | What it does |
|---|---|---|
| `sqlc` | Go | Generates type-safe Go code from SQL queries. You write SQL, `sqlc` generates Go structs and methods. |
| `diesel-cli` | Rust | Generates Rust structs from your database schema (`diesel print-schema`) and manages migrations. |

**Go** (`sqlc` — query in `query.sql`, generates Go)

```SQL
-- name: GetUser :one
SELECT id, name, email FROM users WHERE id = $1;
```

Generates a `GetUser(id int32) (User, error)` method in Go.

**Rust** (`diesel` — schema in `schema.rs`, queries in Rust)

```Rust
table! {
    users (id) {
        id -> Int4,
        name -> Text,
        email -> Text,
    }
}

let user = users::table
    .filter(users::id.eq(1))
    .first::<User>(&connection)?;
```

---

## When to choose what

- **Go:** Start with `database/sql` + a driver. Add `sqlc` if you want compile-time checked queries and generated boilerplate.
- **Rust:** Start with `sqlx` for ergonomics. Add `diesel` if you want a full ORM with migrations and a type-safe query builder.
