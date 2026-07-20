# 🎯 Guessing Game

A simple number-guessing game written in Rust, built while following the
[Guessing Game Tutorial](https://doc.rust-lang.org/book/ch02-00-guessing-game-tutorial.html)
from *The Rust Programming Language* book (Chapter 2).

This is a **learning project** — its purpose is to get comfortable with the
basics of Rust: crates, I/O, variables, error handling, and dependencies.

## 🎮 How It Works

1. The program picks a random secret number between 1 and 100.
2. It prints the secret number (for debugging — we'll remove this later).
3. It prompts the player to type a guess.
4. It reads the guess from stdin and prints it back.

> Future versions will compare the guess to the secret number, give "too high"
> / "too low" hints, and loop until the player guesses correctly.

## 📋 Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (includes `cargo`)

Verify your installation:

```sh
cargo --version
rustc --version
```

## 🚀 Getting Started

### Build and run

```sh
cargo run
```

### Just build

```sh
cargo build
```

### Build an optimized release

```sh
cargo build --release
./target/release/guessing_game
```

## 📂 Project Structure

```
guessing_game/
├── Cargo.toml      # Project manifest and dependencies
├── Cargo.lock       # Auto-generated lockfile for dependencies
├── src/
│   └── main.rs     # Entry point and game logic
└── README.md       # This file
```

## 🔧 Dependencies

| Crate  | Version | Purpose                                   |
| ------ | ------- | ----------------------------------------- |
| `rand` | 0.10.2  | Random number generation for the secret number |

See [`Cargo.toml`](./Cargo.toml) for the exact manifest.

## ⚠️ A Note on the `rand` API

The Rust book's Chapter 2 example uses `rand 0.8.x`, where the code looks like:

```rust
use rand::Rng;
let secret_number = rand::thread_rng().gen_range(1..=100);
```

This project uses **`rand 0.10`**, which introduced breaking API changes:

| Old (`rand 0.8`)                          | New (`rand 0.10`)                          |
| ----------------------------------------- | ----------------------------------------- |
| `use rand::Rng;`                          | `use rand::RngExt;`                       |
| `rand::thread_rng()`                      | `rand::rng()`                             |
| `.gen_range(1..=100)`                     | `.random_range(1..=100)`                  |

If you copy code straight from the book, you'll hit errors like:

- `E0425: cannot find function 'thread_rng' in crate 'rand'`
- `E0599: no method named 'gen_range' found for struct 'ThreadRng'`

Use the **New** column's equivalents instead.

## 📚 What This Project Teaches

- Setting up a Rust project with `cargo new`
- Adding external crates via `Cargo.toml`
- Using `std::io` to read user input from stdin
- Handling `Result` types with `.expect()`
- String interpolation with `{variable}` syntax
- Working with the `rand` crate's modern API

## 🗺️ Roadmap

Possible next steps from the book:

- [ ] Parse the guess from `String` to `u32` with `guess.trim().parse()`
- [ ] Remove the debug `println!` that reveals the secret number
- [ ] Add a comparison and print "Too high!" / "Too low!" / "You win!"
- [ ] Wrap the input loop in `loop { ... }` until the player guesses right
- [ ] Handle invalid (non-numeric) input gracefully with a `match` on `parse()`

## 📖 References

- [The Rust Programming Language — Chapter 2: Guessing Game](https://doc.rust-lang.org/book/ch02-00-guessing-game-tutorial.html)
- [rand crate documentation](https://docs.rs/rand/0.10.2/rand/)

## 📄 License

This is a personal learning project. No license — use it however you like.
