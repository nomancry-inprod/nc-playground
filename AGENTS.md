# AGENTS.md - nc-playground

## Purpose

Browser-based playground and WASM smoke test suite for Nomancry (`nc`).

## Key Files

- `index.html`: standalone browser playground UI.
- `check.rs`: Rust front-end wrapper compiled to `wasm32-unknown-unknown`. Uses `#[path = "../src/..."]` and requires a sibling `nomancry` checkout at `<nomancry>/playground`.
- `run.rs`: AST subset interpreter compiled alongside the playground toolchain.
- `test.cjs`: Node.js smoke test verifying the compiled WASM playground behavior.

## Conventions

- Keep `check.rs` and `run.rs` intact; they are built inside a `nomancry` checkout.
- Derive `CARGO_PKG_VERSION` from `nomancry/Cargo.toml` instead of hardcoding stale versions.
- Verify changes with `node test.cjs`.
- Use `nc`, `nomancry-inprod`, and `.nc` naming consistently.
