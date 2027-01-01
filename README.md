<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-framework-typescript: Call your server from TypeScript. The compiler checks every call. The picture is of Glacierborn, a blue rattlesnake in an ice cave.">
</p>

<h1 align="center">rattle-framework-typescript</h1>

<p align="center">
  <b>Generates a TypeScript client from the routes of your <a href="https://github.com/anthropics/rattle">Rattle</a> server.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-framework-typescript/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-framework-typescript/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#the-design">The design</a> · <a href="#an-example">Example</a> · <a href="#what-is-included">What is included</a> · <a href="#how-do-i-add-this-library-to-my-app">How do I add this library to my app?</a> · <a href="https://github.com/jtrefry/rattle-framework">All libraries</a>
</p>

## The design

This library reads your app's routes and writes a TypeScript file. The file contains your data types and one function for each route, so your browser code can call the server like any other function.

**Building an app?** Start with a framework: [rattle-framework-web](https://github.com/jtrefry/rattle-framework-web) for websites, or [rattle-framework-api](https://github.com/jtrefry/rattle-framework-api) for JSON APIs. You can add this library to either one.

## Why it is built this way

When the server and the browser are written separately, they slowly stop matching. Someone renames a field on the server, and the browser code breaks in front of a user.

Your routes already describe what they accept and return. Generating the browser code from them means there is only one description to maintain. If a route changes, any browser code that no longer matches it stops compiling, and you find out before your users do.

## An example

This program has one route, which saves a note. It prints the TypeScript client for that route.

```rust
#![dialect(Rust)]
#![never_panics]

use axum::json::{FromJson, Schema, ToJson};
use axum::{routes, Json, Path};

#[derive(FromJson, ToJson, Schema)]
struct Note {
    /// What to remember.
    text: String,
    done: bool,
}

fn save(Path(id): Path<u32>, Json(note): Json<Note>) -> Json<Note> {
    // A real app checks who is calling, and keeps the note.
    axum::log(&format!("note {id} saved"));
    Json(note)
}

struct App;

routes! { App {
    /// Save a note
    PUT "/api/notes/{id}" public => save,
} }

fn main() {
    axum::print(&typescript::typescript(&axum::api::<App>()));
}
```

Save the output as `api.ts` next to your browser code. In CI, generate it again and compare the two, so that you notice when the file is out of date. CI builds this program on every change, and the compiler proves that it cannot panic.

## What is included

| Name | What it does |
|---|---|
| `typescript(&api)` | Returns the text of the TypeScript file |

## What you get in the browser

- **TypeScript checks every call:** the route, the body, the values in the path and query, and how you use the answer.
- **Answers are checked when they arrive.** If the server sends something that does not match the types, you get an error right away instead of a strange bug later.
- **Errors are easy to handle.** A failed call throws an `ApiError` with the status code and the server's message. The status is `0` if the server could not be reached.
- **Files work too.** For a route that uses [rattle-framework-upload](https://github.com/jtrefry/rattle-framework-upload), pass a `FormData`, such as `new FormData(form)`.
- **WebSockets are typed too.** For a route that uses [rattle-framework-websocket](https://github.com/jtrefry/rattle-framework-websocket), `connect` opens the WebSocket and checks every message. Values for the path go last, as in `connect("/rooms/{room}", hear, {path: {room: 3}})`.

Comments on your fields and routes are copied into the file. If you want a comment on a type to be copied, write it below the `#[derive]` line.

The file does not need any other packages, and it compiles with TypeScript's strictest settings.

## How do I add this library to my app?

If you created your app with [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md), use the script. It adds this library, and any other libraries that this one needs. Run this in the app's folder:

```sh
python3 libs/rattle-framework/scripts/app.py add typescript
```

If you set up your app by hand, clone this library next to the app and point Bazel at that folder. This library's module is `rattle_framework_typescript`. Add this to `MODULE.bazel`, and add `@rattle_framework_typescript//:typescript` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_framework_typescript")
local_path_override(
    module_name = "rattle_framework_typescript",
    path = "../rattle-framework-typescript",
)
```

This library also needs `rattle-framework-base`, `rattle-framework-http`, `rattle-framework-json` and `rattle-framework-axum`. Give each of those libraries the same kind of `bazel_dep` and `local_path_override` in `MODULE.bazel`.

[Start an app](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) has the shared instructions for cloning a library and for the unofficial community registry.

## See it in a real game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Its browser code talks to the server through a client made by this code. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Before you use it in production

- **Rattle is a research preview.** Anthropic says that it has not been security audited and should not be used in production. The same is true of this library.
- **Know what the proof covers.** The compiler proves that this library is memory safe and can never panic. It also proves that no text from your routes and types can end the comment that it is written into, so it can never become code. For everything else, we use tests to check that the library does the right thing. [Rattle's threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) explains what the proofs assume.
- **Running out of memory** still stops the program.

## More

This is one of the small libraries that make up [rattle-framework](https://github.com/jtrefry/rattle-framework). Its documentation explains [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md), and [every feature you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md).

To work on this library, start with [AGENTS.md](AGENTS.md). Run the tests with `bazel test //...` on x86-64 Linux.

The snake at the top is Glacierborn. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
