# openkal-emscripten

An implementation of [openkal](https://github.com/openkal-org/openkal) for Emscripten, written
**above** a C library rather than beneath one. Emscripten has no kernel to call; it has a C library
over a JavaScript host, and clause 2 permits an implementation built upon a C library. This is the
first here to take that arrangement; the sources comment each place where the C library's
vocabulary and openkal's do not correspond.

```toml
[dependencies]
openkal = "^0.27.0"

[target.'cfg(os = "emscripten")'.dependencies]
openkal-emscripten = "^0.16.0"
```

| | |
|---|---|
| Release | 0.16.0, for openkal 0.27 |
| Interfaces | twelve: `version`, `abort`, `stream`, `memory`, `env`, `time`, `random`, `fs` (MEMFS), `terminal`, `conn` and `datagram` (over a WebSocket proxy), `timeout`; `openkal.task` in a `-pthread` link only |
| Absent | `openkal.process`, `openkal.exec`, `openkal.space`: a program that starts one fails at link, naming the symbol |
| Target | `wasm32-emscripten` (the row names its payload, `emsdk`; `mcpp run` executes the module with `node`) |

## Build and test

```bash
mcpp build --target wasm32-emscripten
git clone https://github.com/openkal-org/openkal .spec
bash .spec/tools/run-conformance.sh openkal-emscripten . full
```

## Documentation

- [Design notes](docs/design.md): what it provides and what it does not (and why the absence is
  the report), `openkal.task` and the whole-graph `-pthread`, C's non-local jumps, the region a
  context stands on, conformance, building.
- [Changes](docs/changes.md): what each release added or changed.

## License

Apache-2.0.
