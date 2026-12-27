# Standard WASI dependencies

The `sockets`, `io`, and `clocks` directories contain the WIT definitions from
these upstream repositories at tag `v0.2.3` (trailing whitespace removed):

- https://github.com/WebAssembly/wasi-sockets/tree/v0.2.3/wit
- https://github.com/WebAssembly/wasi-io/tree/v0.2.3/wit
- https://github.com/WebAssembly/wasi-clocks/tree/v0.2.3/wit

The sandbox world imports TCP and streams explicitly. The interpreter finds
them through the generated wit-dylib import table; imports used only by the
Preview 1 adapter do not populate that table. Keep these versions aligned with
the runtime's dynamic import lookup in `mcpone-python-wasm-runtime/src/lib.rs`.
