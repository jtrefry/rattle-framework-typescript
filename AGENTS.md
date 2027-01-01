# Agent notes

- **Before you change anything, read the [framework goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md) and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).** If a change works against them, stop and raise it.
- Follow the [rules for every library](https://github.com/jtrefry/rattle-framework/blob/main/AGENTS.md).
- Its one job: a typed browser client from the list of routes. Anything else belongs in another library.
- It may be built on `axum-core`, and nothing else. Only the example and the tests may use `axum`.
- `src/client.ts` is the part that is the same for every app. Test it with `scripts/test_client.sh`, which needs Node.
- Nothing from a route or a comment may break out of the TypeScript it is written into. Every new thing that is printed needs a test that tries. For text in a comment there is a proof: always write it with `plain` from `src/comment.rt`.
- **Whatever takes a route also takes the values of its path and its query,** and its types ask for them. That goes for `connect` as well as for calls. Test it with a route that has both.
- **The client has to compile for every app,** also for one without routes, without a body to send, or without WebSockets. `scripts/test_client.sh` has an app of each kind.
- `README.md` shows `examples/notes.rt`. CI fails if they differ.
- A change is done when `bazel test //...` passes on Linux.
