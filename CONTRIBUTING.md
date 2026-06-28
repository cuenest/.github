# Contributing to Cue

Thanks for helping build Cue! This guide applies org-wide to all [@cuenest](https://github.com/cuenest) repos.

## Principles

- **Local-first & zero-knowledge are non-negotiable.** No feature should require the server to read user data. If your design needs the server to see plaintext, it's the wrong design — ask first.
- **The engine is UI- and transport-agnostic.** Business logic lives in `packages/engine` with no React and no network assumptions. Surfaces and transports are thin layers on top.
- **One language.** TypeScript everywhere, so anyone can contribute to any part.
- **Sell convenience, not capability.** OSS stays fully functional; paid only adds zero-setup hosting.

## Getting started

1. Fork and clone the relevant repo (start with [`cue`](https://github.com/cuenest/cue)).
2. `pnpm install` at the repo root.
3. `pnpm dev` to run the web app.
4. `pnpm test` before opening a PR.

## Workflow

- Open an issue (or comment on one) before large changes so we can align on approach.
- Branch from `main`, keep PRs focused, write tests for engine logic.
- Match the style of surrounding code.

## Where to help

- **`packages/engine`** — queue logic, CRDT, sync. The heart; great first-contribution area.
- **`apps/web`** — the first surface.
- **`cue-hub`** — the self-hostable sync node (homelab/self-hoster favorite).

## Code of Conduct

Be kind. See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Community

Discord and Reddit links are on the [org profile](https://github.com/cuenest). Design specs live in [`cue/docs/superpowers/specs`](https://github.com/cuenest/cue/tree/main/docs/superpowers/specs).
