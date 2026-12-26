<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-typescript: Your routes, in the browser. Typed from end to end. The picture is of Glacierborn, a blue rattlesnake in an ice cave.">
</p>

<h1 align="center">rattle-typescript</h1>

<p align="center">
  <b>A typed TypeScript client for the browser, made from the routes of your <a href="https://github.com/anthropics/rattle">Rattle</a> server.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-planned-lightgrey" alt="Status: planned">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#what-it-will-do">What it will do</a> · <a href="#until-it-is-here">Until it is here</a> · <a href="https://github.com/jtrefry/rattle-framework">The whole family</a>
</p>

The routes already say what each one takes and answers. This writes that down for the browser, so a call with a wrong field is an error in your editor and not in front of a user.

**This library is planned. There is no code here to use yet.** [Until it is here](#until-it-is-here) says what to use today.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library will be one of the parts that you can add.

## An example

```rust
use axum::json::{FromJson, Schema, ToJson};
use axum::Json;

#[derive(Clone)]
pub struct App;

#[derive(FromJson, ToJson, Schema)]
struct Note {
    text: String,
}

axum::routes! { App {
    /// Save a note
    POST "/api/notes" public => save,
} }

fn save(Json(note): Json<Note>) -> Json<Note> {
    Json(note)
}

/// The browser's side, made from the routes above. Save it as `api.ts`.
pub fn browser_side() -> String {
    typescript::typescript(&axum::api::<App>())
}
```

Run it when you build, and keep `api.ts` beside your browser code. If a route changes, the browser code that no longer fits stops compiling.

This comes from a trial of the design, where it was built and proved never to panic. Names may still change before the first release.

## What it will do

| Part | What for |
|---|---|
| `typescript(&api)` | A file with your types, your routes, and the functions that call them |

## Until it is here

`typescript` is in [rattle-web](https://github.com/jtrefry/rattle-web) today, and works. It moves here so that an API on its own can have a browser client too.

[What you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md) lists every feature of the family and where it is.

## See the family in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Its browser code talks to the server through a client made by the code that moves here. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Read this first

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same will go for this library.
- **Rattle builds on x86-64 Linux.**
- **There is no release date.** [The plan](https://github.com/jtrefry/rattle-framework/blob/main/docs/plan.md) has the order of work.

## The family

This library is one of many small ones, each with one job, so that an app carries only what it uses. It will be built on `axum-core`. [rattle-framework](https://github.com/jtrefry/rattle-framework) has [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).

To work on this library, start with [AGENTS.md](AGENTS.md).

The snake at the top is Glacierborn. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
