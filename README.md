# Rust Practice Collection

A collection of standalone Rust programming exercises. The repository is a learning archive focused on solving small algorithmic problems and practicing Rust's type system, standard library and language idioms.

## Topics

| Area | Representative exercises |
| --- | --- |
| Text processing | `counting_words`, `check_user_name`, `format_me`, `reverse_it` |
| Arithmetic and algorithms | `nextprime`, `previeuseprime`, `partial_sums`, `roman_numbers`, `rpn` |
| Data structures and puzzles | `flat_tree`, `queens`, `matrix_display`, `inv_pyramid` |
| Domain modeling | `blood_types_s`, `car_rental`, `office_worker`, `organize_garage` |

Each exercise has its own Cargo manifest. Most contain both library code and a small executable. This is not a single Cargo workspace: build and test exercises individually.

## Getting started

Install Rust and Cargo using the official [Rust installation guide](https://www.rust-lang.org/tools/install). Use Rust 1.85 or newer because most manifests declare edition 2024; a few use edition 2021.

```sh
git clone https://github.com/oldvibe/all.git
cd all/counting_words
cargo check
cargo test
cargo run
```

Substitute another exercise directory to work on a different problem. Review the crate's manifest and source first; the exercises differ in structure and completeness.

## Repository layout

```text
all/
├── counting_words/
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs
│       └── main.rs
├── nextprime/
├── roman_numbers/
└── ...other independent crates
```

## Development notes

- Use `cargo fmt --check` to review formatting and `cargo check` for compiler diagnostics.
- Use `cargo test` within an individual crate when tests are present.
- Prefer keeping generated `target/` directories out of future source commits; some historical artifacts are currently tracked.
- This is a study collection, not a published general-purpose library or a claim of complete coverage of every exercise.
