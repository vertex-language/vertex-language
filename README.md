<p align="center">
  <img src="docs/assets/banner.png" alt="Introducing Vertex. A general-purpose language for AI, cloud, systems and apps." width="100%">
</p>

**Vertex** is a general-purpose programming language for AI, cloud, systems and
apps. It compiles to fast, native code across macOS, Linux and Windows, runs
GPU kernels on Metal, CUDA and AMD HIP, and checks ownership and borrowing at
compile time so programs are memory safe and free of data races before they
ever run.

> [!NOTE]
> Looking for the compiler source? `vsc`, `vertex`, and the standard library
> live in [vertex-language/vertex](https://github.com/vertex-language/vertex).

<img src="docs/assets/snippets/hero.png" alt="A Task struct with a Status enum, an isOpen method, and a loop that prints the open tasks" width="100%">

### Install

```bash
# Linux and macOS
curl -fsSL https://vertex-language.github.io/install.sh | sh
```

```powershell
# Windows (PowerShell)
irm https://vertex-language.github.io/install.ps1 | iex
```

The installer downloads the
[latest release](https://github.com/vertex-language/vertex/releases/latest),
verifies its checksum, installs `vertex`, `vsc` and the standard library into
`~/.vertex` (or `%USERPROFILE%\.vertex` on Windows), and adds it to your
`PATH`. Check it with `vertex --version`. On macOS and Windows, `vsc` links
programs natively with no SDK or Visual Studio required; on Linux, install the
system C compiler (`sudo apt install build-essential` on Debian/Ubuntu).

### Core concepts

1. [**Ownership and borrowing**](#own-and-borrow-memory): every value has one owner, and the compiler checks every borrow
1. [**Structs and enums**](#define-structs-and-methods): data with methods, and variants that carry data
1. [**Traits and generics**](#share-behavior-with-traits): shared behavior, specialized at compile time
1. [**Errors as values**](#handle-errors): `Result` and `?` instead of exceptions
1. [**Classes**](#share-objects-with-classes): shared objects whose methods can change their fields
1. [**Concurrency**](#run-work-on-threads): threads and `async`, free of data races
1. [**GPU computing**](#compute-on-the-gpu): `kernel func` on Metal, CUDA, AMD HIP and CPU
1. [**Macros**](#write-macros): hygienic declarative `macro` items and procedural `@derive` macros
1. [**Packages and modules**](#organize-code-into-packages-and-modules): a folder is a package, an Apple Pkl `vs.mod` makes a module, and `vertex add` fetches dependencies
1. [**Official modules**](#use-the-official-modules): 17 pure-Vertex packages covering HTTP, TLS, crypto, JSON, regex, tensors, safetensors, Hugging Face Hub and native windows
1. [**C interop**](#call-c-code): C functions and types, called directly

Read the [usage guide](https://github.com/vertex-language/vertex/blob/main/src/doc/reference/usage.md)
for every feature side by side with Rust, and the
[grammar](https://github.com/vertex-language/vertex/blob/main/src/doc/reference/grammar.md)
for the full syntax.

## Quickstart

### Install Vertex

Run the installer from [Install](#install) above. To pin a version, install
somewhere else, or build the compiler from source, see
[Install Vertex](https://github.com/vertex-language/vertex#install-vertex) in
the compiler's repository.

### Run your first program

Create a file called `hello.vs`:

<img src="docs/assets/snippets/hello.png" alt="hello.vs: package main, with a main function that prints Hello, Vertex!" width="100%">

Then run it:

```bash
vertex run hello.vs
```

Or create a module, a folder with a `vs.mod` manifest:

```bash
vertex new hello
cd hello
vertex run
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

<img src="docs/assets/snippets/methods.png" alt="A Point struct with a new function, a distance method on &Point and a scale method on &mut Point, printing 14" width="100%">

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

<img src="docs/assets/snippets/async.png" alt="An async brew function that sleeps, with two calls run together by task.join, finishing in 300ms rather than 500" width="100%">

### Compute on the GPU

Write GPU compute kernels directly in Vertex with `kernel func`. The same
kernel runs on Apple Silicon (Metal), NVIDIA GPUs (CUDA), AMD GPUs (ROCm HIP),
or an automatic CPU fallback (`VERTEX_GPU=cpu`), with `float16`, `bfloat16`,
SIMD vectors (`float32x4`, `float16x8`), shared `group var` memory, and a
built-in GPU race checker (`vertex test --gpu-check`).

<img src="docs/assets/snippets/saxpy.png" alt="A saxpy GPU kernel func launched over one million float32 elements with launchBlocking" width="100%">

### Write macros

Declarative `macro` items support pattern matching, repetitions, recursion and
hygiene, without `!` at call sites. For custom `@derive`, attribute and
function-like macros, procedural macro modules (`kind = "macro"` in `vs.mod`)
transform `macros.TokenStream` values directly using
[`syntax`](https://github.com/vertex-language/syntax) and
[`quote`](https://github.com/vertex-language/quote).

<img src="docs/assets/snippets/macros.png" alt="Declarative macro items sum and newType using metavariables, repetitions, and @derive" width="100%">

## Organize code into packages and modules

A folder is a package, and every `.vs` file in it belongs to it, with no list
of files to keep. A program starts at `func main()` in package `main`.

A module is a folder with a `vs.mod` manifest and every package under it.
A module is built as one unit, has one version, and is what `vertex add`
adds as a dependency.

```
geo/
├── vs.mod
├── vs.sum
├── main.vs
└── geometry/
    └── geometry.vs
```

<img src="docs/assets/snippets/package-geometry.png" alt="geometry/geometry.vs: package geometry, with a public Rect struct and a public area function" width="100%">

<img src="docs/assets/snippets/package-main.png" alt="main.vs: imports ./geometry as geo along with Rect, and prints the area of a 3 by 4 Rect, 12" width="100%">

```bash
vertex run
```

No file name is special: the `package` line decides what a folder builds.
`package main` is a program, and any other name is a library.

The folder holding `vs.mod` is the module's root package. A library module can
carry programs too: any folder under it whose files say `package main`, such
as `examples/hello/`, is a program of its own that imports the library by
name. `vertex build` builds the library and every program, and
`vertex run ./examples/hello` runs one.

Imports are string paths. `import "fs"` binds `fs`,
`import { HashMap } from "collections"` brings in single names,
`import geo, { Rect } from "./geometry"` does both, and `public import`
re-exports names from another package. `Option`, `Result`, `Vec`, `Box` and
the common traits need no import.

Names are private to their package unless you mark them `internal` (visible to
the whole module) or `public` (visible to everyone).

### Manifest (`vs.mod`) and dependencies

`vs.mod` and `vs.sum` use [Apple Pkl](https://pkl-lang.org/) syntax for
dependencies, optional features, target-specific deps, `devDeps`, workspaces
and local `patch` overrides:

<img src="docs/assets/snippets/vsmod.png" alt="A v2 Apple Pkl vs.mod manifest declaring name, version, deps with features, a scoped git dependency, and a macOS target dependency" width="100%">

Official packages resolve by bare name, and community packages by `@owner/repo`:

```bash
vertex add http                        # official vertex-language/http
vertex add serial -F derive            # enable optional feature
vertex add @acme/log                   # github.com/acme/log
vertex add ../local-lib                # local path dependency
vertex sync --locked                   # verify & fetch exact vs.sum lockfile
vertex tree                            # inspect the resolved dependency graph
```

## Use the standard library

Every program gets `core`, `alloc` and `std` without asking. Their packages
are imported by bare name, with no `std/` prefix.

| | |
| :--- | :--- |
| Core | `fmt` · `ops` · `num` · `mem` · `iter` · `any` · `cmp` · `hash` · `simd` · `macros` |
| Data | `collections` · `rc` · `bytes` · `encoding` · `random` |
| System | `fs` · `path` · `io` · `env` · `process` · `signal` · `ffi` |
| Concurrency | `thread` · `sync` · `channel` · `task` · `time` |
| Networking | `net` |
| GPU | `gpu` |

## Use the official modules

Official modules have bare names and are added with `vertex add <name>`. All
are written in pure Vertex with zero C dependencies.

| Category | Module | Description |
| :--- | :--- | :--- |
| **Networking** | [`http`](https://github.com/vertex-language/http) | HTTP/1.1 client, thread-per-core async server, HTTPS, sans-I/O codec |
| | [`tls`](https://github.com/vertex-language/tls) | TLS 1.3 client, server and sans-I/O core with post-quantum `X25519MLKEM768` |
| | [`websocket`](https://github.com/vertex-language/websocket) | RFC 6455 WebSocket client, server and full-duplex sessions |
| | [`url`](https://github.com/vertex-language/url) | WHATWG-compliant URL parser, resolver, builders and percent-encoding |
| **Security** | [`crypto`](https://github.com/vertex-language/crypto) | SHA-2/3, BLAKE3, HMAC, HKDF, AEADs, Argon2id, Ed25519, ECDSA, RSA, X.509, HPKE, ML-KEM, ML-DSA |
| **Data & Text** | [`serial`](https://github.com/vertex-language/serial) | Format-agnostic serialization framework with `@derive(Serialize, Deserialize)` |
| | [`json`](https://github.com/vertex-language/json) | Typed and dynamic `Value` JSON serialization built on `serial` |
| | [`regex`](https://github.com/vertex-language/regex) | Linear-time O(mn) Unicode regular expressions, `RegexSet`, and raw byte matching |
| | [`indexmap`](https://github.com/vertex-language/indexmap) | Insertion-order-preserving `IndexMap<K, V>` and `IndexSet<T>` |
| **AI & ML** | [`tensor`](https://github.com/vertex-language/tensor) | N-dimensional arrays on Metal, CUDA, HIP and CPU with broadcasting and matmul |
| | [`safetensors`](https://github.com/vertex-language/safetensors) | Zero-copy, memory-mapped `.safetensors` reader, writer and sharded checkpoints |
| | [`hf`](https://github.com/vertex-language/hf) | Community Hugging Face Hub client with resumable downloads and `$HF_HUB_CACHE` |
| **GUI & OS** | [`window`](https://github.com/vertex-language/window) | Cross-platform windows, async event streams, clipboard, dialogs and headless testing |
| | [`darwin`](https://github.com/vertex-language/darwin) | Direct Apple Objective-C runtime, AppKit, CoreGraphics, QuartzCore and Metal bindings |
| | [`windows`](https://github.com/vertex-language/windows) | Direct Win32 DLL bindings (User32, GDI, DWM, COM, Registry, Shell) |
| **Macros** | [`quote`](https://github.com/vertex-language/quote) | Token templating (`quote { ... }`, `quoteSpanned`, `formatIdent`) for procedural macros |
| | [`syntax`](https://github.com/vertex-language/syntax) | Vertex AST and parser (`DeriveInput`, full items) for procedural macros |

### Serve HTTP

```bash
vertex add http
```

<img src="docs/assets/snippets/http.png" alt="An async handle function routing / and /hello/name with Response.fromText, and a main that runs http.serve on port 8080" width="100%">

### Hash, sign and encrypt

```bash
vertex add crypto
```

<img src="docs/assets/snippets/crypto.png" alt="Hashing with Sha256, signing and verifying with Hmac, deriving a key with Hkdf, then sealing and opening a message with ChaCha20Poly1305" width="100%">

### Serialize JSON with `@derive`

```bash
vertex add serial -F derive
vertex add json
```

<img src="docs/assets/snippets/json.png" alt="A Release struct deriving Serialize and Deserialize, parsed from a raw JSON string and pretty-printed with json.toStringPretty" width="100%">

### Match text with linear-time regex

```bash
vertex add regex
```

<img src="docs/assets/snippets/regex.png" alt="Named date capture groups in a raw regex string, iterated and unpacked with caps.extract" width="100%">

### Compute with GPU tensors

```bash
vertex add tensor
```

<img src="docs/assets/snippets/tensor.png" alt="Creating float32 tensors, multiplying matrices with broadcast bias addition, and summing to 42 on the default GPU" width="100%">

### Build native windows

```bash
vertex add window
```

<img src="docs/assets/snippets/window.png" alt="Opening a native 1280x720 window and handling CloseRequested, Escape key, and RedrawRequested events in an async loop" width="100%">

## Call C code

Declare C functions in an `unsafe extern "C"` block. C's types are already in
scope. Raw pointers and calls the compiler can't check go inside
`unsafe { … }`, and a `safe func` can be called without it.

<img src="docs/assets/snippets/ffi.png" alt="Declaring abs and strlen from libc, then calling abs directly and strlen in an unsafe block" width="100%">

## Write tests

Mark a function with `@test` to make it a test, sync or `async`. `vertex test`
builds every test into a runner and runs them all, or the ones whose names
match a filter.

<img src="docs/assets/snippets/tests.png" alt="math.vs: package math, with a public double function and a doublesNegatives test using assertEq" width="100%">

```bash
vertex test
vertex test doubles
vertex test --gpu-check
```

## Coming from Rust

Vertex keeps Rust's meaning: ownership, borrowing, traits, generics, `Result`
and `?`, macros, and async all work as they do in Rust, and the compiler
reports Rust's error codes. Fourteen things are spelled differently, borrowing
from Go, Swift, TypeScript and Scala. Everything else is written as in Rust.

| | Rust | Vertex |
| :--- | :--- | :--- |
| 1 | `mod`, `use std::fs;`, `use a::B;` | `package main`, `import "fs"`, `import { B } from "a"` |
| 2 | `i64`, `f64`, `usize`, `String`, `&str`, `!` | `int64`, `float64`, `uint`, `string`, `&string`, `never` |
| 3 | `Rc<RefCell<T>>` | `class` |
| 4 | `fn` | `func` |
| 5 | `let mut x` | `var x` |
| 6 | `pub`, `pub(crate)` | `public`, `internal` |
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
- [**Compiler**](https://github.com/vertex-language/vertex): building `vsc` and `vertex`, their commands and targets
- [**Snippets**](https://github.com/vertex-language/vertex/tree/main/docs/snippets): the programs pictured here, checked to build and run
- [**Editor support**](https://github.com/vertex-language/vscode-vertex): Vertex in VS Code (`.vs`, `vs.mod`, `vs.sum`)

## Repositories

### Core & Tooling

| | |
| :--- | :--- |
| [`vertex`](https://github.com/vertex-language/vertex) | The compiler (`vsc`), package manager (`vertex`), and standard library |
| [`obsidian`](https://github.com/vertex-language/obsidian) | The native backend: code generation, GPU lowering, and linking |
| [`vscode-vertex`](https://github.com/vertex-language/vscode-vertex) | VS Code syntax highlighting for `.vs`, `vs.mod` and `vs.sum` |
| [`website`](https://github.com/vertex-language/website) | The website |

### Official Packages

[`http`](https://github.com/vertex-language/http) ·
[`tls`](https://github.com/vertex-language/tls) ·
[`websocket`](https://github.com/vertex-language/websocket) ·
[`url`](https://github.com/vertex-language/url) ·
[`crypto`](https://github.com/vertex-language/crypto) ·
[`serial`](https://github.com/vertex-language/serial) ·
[`json`](https://github.com/vertex-language/json) ·
[`regex`](https://github.com/vertex-language/regex) ·
[`indexmap`](https://github.com/vertex-language/indexmap) ·
[`tensor`](https://github.com/vertex-language/tensor) ·
[`safetensors`](https://github.com/vertex-language/safetensors) ·
[`hf`](https://github.com/vertex-language/hf) ·
[`window`](https://github.com/vertex-language/window) ·
[`darwin`](https://github.com/vertex-language/darwin) ·
[`windows`](https://github.com/vertex-language/windows) ·
[`quote`](https://github.com/vertex-language/quote) ·
[`syntax`](https://github.com/vertex-language/syntax)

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
