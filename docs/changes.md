# openkal-emscripten: what each version changed

Newest first, as the README kept them before it was shortened; the README states the current release.

## What 0.16.1 corrects

A connection or a listener the embedding cannot carry is refused, not fatal. Emscripten's sockets are
WebSockets: under node both a connection and a listener are the `ws` module's, and in a page a listener
does not exist. Where the transport is missing, Emscripten's library threw in JavaScript (`Cannot find
module 'ws'`) and the program ended inside `listen` or `connect`. Each is now asked first (`src/net.cpp`)
and answered `kal_err_not_supported`: under node without `ws`, both; in a page, a listener. Measured under
node without `ws`: `kal_conn_listen` and `kal_conn_open` at 127.0.0.1 return `kal_err_not_supported` and the
program goes on.

## What 0.16.0 changes (openkal 0.27)

openkal 0.27 converges the surface (its `docs/model.md` is the model, `docs/migration/0.27.md` the
names), and this implementation follows it: what it provided behaves as before under the new names, and what is
new is stated here.

- **One release and one stream view** (`src/handle.cpp`): `kal_close` and `kal_stream_of` dispatch on
  the handle's kind.
- **One enquiry of properties** (`src/version.cpp`): `kal_props(KAL_IFACE_*)`; `openkal.task`'s where a
  `-pthread` link provides it.
- **`openkal.conn`** (`src/conn.cpp`): the stream shape alone, through the embedding's proxy, as
  `openkal.net` was. A wasm module starts no program and has no local socket that carries descriptors,
  so a pair, the message shapes and the stream with handles are `kal_err_not_supported`.
- **A file with no name** (`KAL_OPEN_ANONYMOUS`): a file of the embedding's file system made under `/tmp`
  and unlinked at once, so that only a handle reaches it.

The sections below use the names of the openkal each version was written against.

## What 0.15.1 corrects

`kal_env_var` compares the name it is given with each entry of `environ` in
place. Until 0.15.0 it copied the name into a buffer of 256 bytes for `getenv`,
and refused a longer name with `kal_err_invalid`: a variable the environment
holds, enumerates through `kal_env_var_at` and passes on could not be looked up
by its name, a bound of the implementation's own below the environment's
(clause 7.6 states the same of a start). Measured under node: a variable with a
name of 300 bytes, set by `setenv`, is found by 0.15.1 and refused by 0.15.0. CI
runs that program.

`kal_env_var_at` answers the name at a position, as `openkal/env.h` states. Until
0.15.0 it answered the whole `NAME=value`, which `kal_env_var` then did not find;
the specification's suite of openkal 0.26 observes the pair (its first
variable, looked up again by its name).

## What 0.15 changes (openkal 0.26)

Nothing but the specification's version: the manifest declares `openkal =
"^0.26.0"`. openkal 0.26 requires two things of `openkal.process`, a start
bounded by the environment alone (clause 7.6) and a unit claimed only where a
reference can be made (clause 7.18), and this implementation does not provide
that interface, so neither `kal_process_spawn` nor `kal_process_job_create` is
defined. The arguments and the variables a program receives are read from the
host's vector and from `environ` at each enquiry; no table bounds their number.

## What 0.14.3 corrects

The descriptor-rights tables (4,096 entries and 64 roots) had members whose
defaults were -1, so the whole tables were initialised data: about 80 KiB in
every Web build's binary, though no entry is used until a descriptor is
opened. Every member's default is now zero; a slot taken gives its sentinels.
Measured with emsdk 6.0.9 at -O2: `g_entries` and `g_roots` move from `.data`
to `.bss`. No behaviour changes.

## What 0.14.2 corrects

The manifest declares `openkal = "^0.25.0"`. An implementation written against a
patch release of the specification conforms to every later patch of that minor
version (openkal clause 8); with an exact version, a consumer that names openkal
0.25.1 could not resolve with this implementation.

## What 0.14.1 adds

Nothing the twelve interfaces do. C's non-local jumps are stated as a
link-time decision of the artefact -- `longjmp = "wasm"` in the same abi table
threads use -- the probe program `probe/longjmp/` carries the assertion, and
continuous integration runs it once an engine resolves the key, reporting a
skip until one does.

## What 0.14 adds (openkal 0.25)

`kal_fs_hard_link` is present and refuses: MEMFS stores one name for each node
(`linkat` reports `EMLINK`), so `KAL_FS_PROP_HARD_LINKS` is not claimed. The
manifest states `requires = ["mcpp:c-abi"]`: an implementation written above a C
library is never placed beneath one that is composed over it.
