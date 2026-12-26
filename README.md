<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-typescript: Your routes, in the browser. Typed from end to end. The picture is of Glacierborn, a blue rattlesnake in an ice cave.">
</p>

<h1 align="center">rattle-typescript</h1>

<p align="center">
  <b>A typed TypeScript client for the browser, made from the routes of your <a href="https://github.com/anthropics/rattle">Rattle</a> server.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-typescript/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-typescript/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#what-is-in-it">What is in it</a> · <a href="#in-the-browser">In the browser</a> · <a href="#use-it-in-your-app">Use it</a> · <a href="https://github.com/jtrefry/rattle-framework">The whole family</a>
</p>

The routes already say what each one takes and answers. This writes that down for the browser, so a call with a wrong field is an error in your editor and not in front of a user.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library is one of the parts that you can add.

## An example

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

Save what it prints as `api.ts` beside your browser code, and compare the two in CI. If a route changes, the browser code that no longer fits stops compiling. CI builds this program on every change, and the compiler proves that it cannot panic.

## What is in it

| Part | What for |
|---|---|
| `typescript(&api)` | A file with your types, your routes, and the functions that call them |

## In the browser

```ts
import {api, ApiError} from "./api.ts";

const note = await api("PUT /api/notes/{id}", {text: "milk", done: false}, {path: {id: 7}});
```

- **The compiler checks each call:** the route, the body, the values for the path and the query, and what you do with the answer.
- **The browser checks each answer** against the same types when it arrives, so a value of the wrong shape never gets into your code.
- **A refusal is an `ApiError`**, with the status and the server's own words. The status is `0` if the server did not answer.
- **`connect` opens a WebSocket** whose messages are typed and checked the same way, for a route that uses [rattle-websocket](https://github.com/jtrefry/rattle-websocket).

A comment on a field or a route comes along. For a comment on a type, write it below the `derive`.

The file needs no other package, and passes the strictest settings of TypeScript.

## Use it in your app

In an app that [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) started, this is all:

```sh
python3 libs/rattle-framework/scripts/app.py add typescript
```

In any other, add this to `MODULE.bazel`, and `@rattle_typescript//:typescript` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_typescript")
local_path_override(
    module_name = "rattle_typescript",
    path = "../rattle-typescript",
)
```

Rattle has no package registry, so an app names the folder of each library it uses. It needs `rattle-base`, `rattle-http`, `rattle-json` and `rattle-axum` the same way.

## See the family in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Its browser code talks to the server through a client made by this code. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Read this before you ship

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same goes for this library.
- **What is proved:** memory safety, and that no function here can panic, whatever it is given. The rest is tested, not proved. Rattle's [threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) says what its proofs rest on.
- **Running out of memory** still ends the process.
- **It is for browsers.** Calls go to the site that the page came from.

## The family

This library is one of many small ones, each with one job, so that an app carries only what it uses. It is built on `axum-core`, which is in [rattle-axum](https://github.com/jtrefry/rattle-axum), and nothing else. [rattle-framework](https://github.com/jtrefry/rattle-framework) has [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).

To work on this library, start with [AGENTS.md](AGENTS.md), and test with `bazel test //...` on x86-64 Linux.

The snake at the top is Glacierborn. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
