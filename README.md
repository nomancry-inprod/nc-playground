<p align="center">
  <img src="assets/logo.jpg" alt="nc-playground" width="220" />
</p>

# nc-playground

Browser playground for Nomancry (`nc`). Check and Run both use Nomancry's lexer,
parser, monomorphizer, and checker. Run interprets a subset of the checked AST
in a fresh Web Worker with console output only and no host imports linked.

## Limits

- 16 KiB each for source and output
- 32 MiB WebAssembly memory
- 50,000 expression evaluations
- 64 call frames
- 10 second worker timeout

Use the `nc` CLI (`nomancry-inprod/nomancry`) for native C99 builds.

## Testing

Run the local WASM smoke test from this repository root:

```sh
node test.cjs
```

## Rebuilding `check.wasm`

`check.rs` references compiler modules via relative `#[path = "../src/..."]`
and `../runtime/nc_rt.h`, so it must be compiled from a sibling checkout of
`nomancry-inprod/nomancry` (currently `v0.0.41`) with this repository linked or
copied at `<nomancry>/playground`.

```sh
rustup target add wasm32-unknown-unknown
NC_VER="$(awk -F'"' '/^version =/{print $2; exit}' Cargo.toml)"
CARGO_PKG_VERSION="$NC_VER" rustc --edition 2021 --crate-type cdylib \
  --target wasm32-unknown-unknown -C opt-level=z -C panic=abort \
  -C strip=symbols -C link-arg=--max-memory=33554432 \
  playground/check.rs -o playground/check.wasm
node playground/test.cjs
```

Keep `check.rs` and `run.rs` in sync with `nomancry/src` when compiler
internals change.
