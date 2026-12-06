<p align="center">
  <img src="docs/assets/banner.png" alt="Introducing Vertex. A general-purpose language for AI, cloud, systems and apps." width="100%">
</p>

**Vertex** is a general-purpose programming language for AI, cloud, systems and
apps. It compiles to fast, native code, and it checks ownership and borrowing at
compile time, so programs are memory safe and free of data races before they
ever run.

> [!NOTE]
> Looking for the compiler source? `vsc` and the core library live in
> [vertex-language/vertex](https://github.com/vertex-language/vertex).

<img src="docs/assets/snippets/hero.png" alt="A Task struct with a Status enum, an isOpen method, and a loop that prints the open tasks" width="100%">

### Core concepts

1. [**Ownership and borrowing**](#own-and-borrow-memory): every value has one owner, and the compiler checks every borrow
1. [**Structs and enums**](#define-structs-and-methods): data with methods, and variants that carry data
1. [**Traits and generics**](#share-behavior-with-traits): shared behavior, specialized at compile time
1. [**Errors as values**](#handle-errors): `Result` and `?` instead of exceptions
1. [**Classes**](#share-objects-with-classes): shared objects whose methods can change their fields
1. [**Concurrency**](#run-work-on-threads): threads and `async`, free of data races
1. [**Packages**](#organize-code-into-packages): a folder is a package, and imports are string paths
1. [**C interop**](#call-c-code): C functions and types, called directly

Read the [usage guide](https://github.com/vertex-language/vertex/blob/main/src/doc/reference/usage.md)
for every feature side by side with Rust, and the
[grammar](https://github.com/vertex-language/vertex/blob/main/src/doc/reference/grammar.md)
for the full syntax.

## Quickstart

### Build the compiler

The compiler, `vsc`, is written in Rust and builds from two sibling checkouts:
[`vertex`](https://github.com/vertex-language/vertex) and
[`obsidian`](https://github.com/vertex-language/obsidian), its native backend.
Install [rustup](https://rustup.rs), then run the following:

```bash
mkdir vertex-src && cd vertex-src
git clone https://github.com/vertex-language/vertex
git clone https://github.com/vertex-language/obsidian
cd vertex && ./x build
```

`rustup` picks the right Rust toolchain for you, and the compiler is written to
`target/debug/vsc`.

### Run your first program

Create a file called `hello.vs`:

<img src="docs/assets/snippets/hello.png" alt="hello.vs: package main, with a main function that prints Hello, Vertex!" width="100%">

Then compile and run it:

```bash
vsc hello.vs -o hello
./hello
```

## Learn the language

### Bind values

`let` binds a value for good, and `var` lets it change. Types are written in
lowercase, with their size in the name.

<img src="docs/assets/snippets/values.png" alt="Values of type float64, string, &string, a tuple and a nested array, a var that changes, and a cast with as" width="100%">

### Define structs and methods

Methods go in an `implement` block, or one at a time with a receiver. The
receiver says whether a method reads its value (`&Point`) or changes it
(`&mut Point`).

<img src="docs/assets/snippets/methods.png" alt="A Point struct with a new function, a length method on &Point and a scale method on &mut Point, printing 10" width="100%">

### Model data with enums

Enum variants carry data, and `match` checks that you handle every case.

<img src="docs/assets/snippets/enums.png" alt="A Shape enum with Circle and Rect variants, matched to compute each area" width="100%">

### Share behavior with traits

A trait describes behavior, `implement … for` gives it to a type, and generics
work over any type that has it. `dyn` picks the implementation at run time.

<img src="docs/assets/snippets/traits.png" alt="A Shape trait implemented for Square and Circle, a generic biggest function, and a total over boxed shapes, printing 12.14" width="100%">

### Handle errors

Failures are values. A function returns a `Result`, `?` passes an error up, and
the caller decides what to do with it.

<img src="docs/assets/snippets/errors.png" alt="A parsePort function returning Result, matched on Ok and Err, with unwrapOr for a fallback of 80" width="100%">

### Own and borrow memory

Every value has one owner. You can lend it to any number of readers (`&T`) or
to one writer (`&mut T`), and the compiler checks every borrow. A lifetime like
`a` ties a returned reference to its inputs.

<img src="docs/assets/snippets/ownership.png" alt="A string lent mutably to shout, compared with longest, whose lifetime a links its inputs to its result, then moved into consume" width="100%">

### Pass functions as values

A function literal is a `func` without a name. It borrows what it uses while it
stays where it was made, and owns what it captures when it's stored, returned
or spawned.

<img src="docs/assets/snippets/closures.png" alt="A triple literal passed to a generic applyTwice, a counter literal that borrows count, and a makeAdder that returns a literal" width="100%">

### Share objects with classes

A `class` is a shared object. Copying it shares the same object, and its
methods can change its fields.

<img src="docs/assets/snippets/classes.png" alt="A Counter class shared between two names, with both adding to the same count of 5" width="100%">

### Transform collections

`Vec`, `HashMap` and iterators come with the usual transformations, and
`vec[…]` builds a vector.

<img src="docs/assets/snippets/collections.png" alt="Counting words in a HashMap, then keeping the ones seen more than once, sorted" width="100%">

### Run work on threads

Threads share state through `Arc` and `Mutex`. A function literal given to
`thread.spawn` owns what it captures, so the compiler rules out data races.

<img src="docs/assets/snippets/threads.png" alt="Four threads adding to a total inside an Arc of Mutex, printing 100" width="100%">

### Write async code

`async func` compiles to a state machine that keeps only what it needs across
each `.await`. `async func main` runs without any setup.

<img src="docs/assets/snippets/async.png" alt="An async fetchLen function, with two calls run together by task.join" width="100%">

## Organize code into packages

A folder is a package, and every `.vs` file in it belongs to it, with no list
of files to keep. A program starts at `func main()` in package `main`.

```
geo/
├── main.vs
└── geometry/
    └── geometry.vs
```

<img src="docs/assets/snippets/package-geometry.png" alt="geometry/geometry.vs: package geometry, with a public Point struct and a public distance function" width="100%">

<img src="docs/assets/snippets/package-main.png" alt="main.vs: imports ./geometry as geo along with Point, and prints the distance between two points, 5" width="100%">

```bash
vsc main.vs -o geo
```

Imports are string paths. `import "std/fs"` binds `fs`,
`import { HashMap } from "std/collections"` brings in single names, and
`import geo, { Point } from "./geometry"` does both. `Option`, `Result`, `Vec`,
`Box` and the common traits need no import.

Names are private to their package unless you mark them `package` (visible to
the whole library) or `public` (visible to everyone).

## Use the standard library

| | |
| :--- | :--- |
| Core | `std/fmt` · `std/ops` · `std/num` · `std/mem` |
| Data | `std/collections` · `std/rc` |
| System | `std/fs` · `std/io` · `std/ffi` |
| Concurrency | `std/thread` · `std/sync` · `std/sync/mpsc` · `std/task` |
| Networking | `net/http` |

## Call C code

Declare C functions in an `unsafe extern "C"` block. C's types are already in
scope. Raw pointers and calls the compiler can't check go inside
`unsafe { … }`, and a `safe func` can be called without it.

<img src="docs/assets/snippets/ffi.png" alt="Declaring abs and strlen from libc, then calling abs directly and strlen in an unsafe block" width="100%">

## Write tests

Mark a function with `@test` to make it a test. `--test` builds every test into
a program that runs them all.

<img src="docs/assets/snippets/tests.png" alt="A double function and a doublesNegatives test using assertEq" width="100%">

```bash
vsc math.vs --test -o math-tests
./math-tests
```

## Coming from Rust

Vertex keeps Rust's meaning: ownership, borrowing, traits, generics, `Result`
and `?`, and async all work as they do in Rust, and the compiler reports Rust's
error codes. Fourteen things are spelled differently, borrowing from Go, Swift,
TypeScript and Scala. Everything else is written as in Rust.

| | Rust | Vertex |
| :--- | :--- | :--- |
| 1 | `mod`, `use std::fs;`, `use a::B;` | `package main`, `import "std/fs"`, `import { B } from "a"` |
| 2 | `i64`, `f64`, `usize`, `String`, `&str`, `!` | `int64`, `float64`, `uint`, `string`, `&string`, `never` |
| 3 | `Rc<RefCell<T>>` | `class` |
| 4 | `fn` | `func` |
| 5 | `let mut x` | `var x` |
| 6 | `pub`, `pub(crate)` | `public`, `package` |
| 7 | `fs::read_to_string`, `Status::Todo` | `fs.readToString`, `Status.Todo` |
| 8 | `impl Task { … }` | `implement Task { … }`, or `func (t: &Task) m()` |
| 9 | `#[derive(Debug)]` | `@derive(Debug)` |
| 10 | `;` and commas after fields, variants and arms | line breaks (`;` only to share a line) |
| 11 | `snake_case` | `camelCase` (`PascalCase` for types, traits and variants) |
| 12 | `println!`, `format!`, `vec!` | `println`, `format`, `vec` |
| 13 | `'a`, `&'a T`, `&'static str`, `'outer:` | `a`, `&a T`, `&static string`, `outer:` |
| 14 | `move \|x\| x + 1`, `Rc<dyn Fn(u32)>` | `func(x) { x + 1 }`, `func(uint32)` |

## Docs

- [**Usage guide**](https://github.com/vertex-language/vertex/blob/main/src/doc/reference/usage.md): every feature, side by side with Rust
- [**Grammar**](https://github.com/vertex-language/vertex/blob/main/src/doc/reference/grammar.md): Rust's grammar, with each change marked
- [**Compiler**](https://github.com/vertex-language/vertex): building `vsc`, its commands and its targets
- [**Editor support**](https://github.com/vertex-language/vscode-vertex): Vertex in VS Code

## Repositories

| | |
| :--- | :--- |
| [`vertex`](https://github.com/vertex-language/vertex) | The compiler, `vsc`, and the core library |
| [`obsidian`](https://github.com/vertex-language/obsidian) | The native backend: code generation and linking |
| [`vscode-vertex`](https://github.com/vertex-language/vscode-vertex) | Editor support |
| [`website`](https://github.com/vertex-language/website) | The website |

## Contributing

Share bug reports and feature requests through
[GitHub issues](https://github.com/vertex-language/vertex/issues).

## License

Vertex is dual-licensed under the MIT license and the Apache License
(Version 2.0), at your option. See
[LICENSE-APACHE](https://github.com/vertex-language/vertex/blob/main/LICENSE-APACHE),
[LICENSE-MIT](https://github.com/vertex-language/vertex/blob/main/LICENSE-MIT) and
[COPYRIGHT](https://github.com/vertex-language/vertex/blob/main/COPYRIGHT) for
details.
