# Release notes

This is the long-form release history for `double-meh`. The
[README](https://github.com/uhop/double-meh#release-history) carries a short summary of the most
memorable items per release; this page goes into the detail that doesn't fit there — internal
changes, calibration notes, related wiki / repository changes, and credits.

## 1.0.0 — 2026-08-07

The initial release. `double-meh` is a zero-dependency, ESM-only HTTP I/O library built on `fetch`,
superseding the XHR-era `heya/io` family on a single modern core. It runs on browsers, Node, Bun,
and Deno from the same source, with no build step.

**One pipeline, one envelope.** Every request walks `prepare → request inspectors → track →
services → transport` ([the pipeline](Concepts%3A-the-pipeline)), and every response comes back as
one [envelope](envelope) contract shared with the error path. The
[return model](Concepts%3A-return-model) is declared by the method you call rather than by an
option: `io.get()` resolves to data, `io.full.get()` to the whole envelope, `io.stream.get()` to a
body stream. `io` itself is callable, and `io.create()` mints an isolated instance whose error
classes are still shared — one `instanceof` catch serves every instance.

**An error taxonomy that distinguishes causes.** `IOError` is the base; `FailedIO` covers transport
and decode failures, `BadStatus` carries a non-2xx response (deliberately _not_ a `FailedIO`), and
`TimedOut` marks a deadline the caller didn't cause. Aborts pass through raw — never wrapped, never
retried — and `.cause` is preserved throughout, so the underlying `ECONNREFUSED` stays reachable
under a `fetch failed`.

**Caching with real HTTP semantics.** The [cache service](services-cache) does TTL, 304
revalidation with `If-None-Match` / `If-Modified-Since`, and pattern invalidation (exact URL,
trailing-`*` prefix, `RegExp`, or predicate). Request identity is **`Vary`-aware**: the effective
`Accept` folds into the key so representations coexist, and stored entries snapshot the request
headers their `Vary` names — a mismatch is a miss, and `Vary: *` is never stored. Four backends
behind one interface: in-memory, [filesystem](storage) (OS cache dir, atomic temp+rename), SQLite
(`node:sqlite` / `bun:sqlite`), and the browser Cache API.

**Deduplication that shares work without sharing fate.** The [track service](services-track)
collapses concurrent identical GETs onto one wire and hands every caller the same decoded envelope.
Cancellation is refcounted: a caller's abort detaches only that caller, the wire aborts when the
last waiter leaves, and an aborted caller always receives _its own_ error rather than the wire's
shutdown reason. `io.adopt()` seeds the cache from a response you already have — the code-forward
prelude protocol builds on it.

**Streaming in both directions.** `io.stream.get` yields a response body;
`io.stream.put/post/patch` open duplexes whose `.response` resolves at headers time, before either
side finishes. On top sit [records](records) (JSONL and RFC 7464 `json-seq`) and a reconnecting
[SSE client](sse) with `Last-Event-ID` resumption. Progress is reported on both legs —
`onDownloadProgress` per chunk, `onUploadProgress` metered at the innermost dispatch so it counts
post-compression bytes and never fires for cache hits.

**REST correctness built in.** Conditional writes via `io.update()` with an ETag guard,
`Idempotency-Key` generation, `problem+json` surfaced as `BadStatus.problem` (lazy, memoized, with
a JSON sniff for mislabeled bodies), content negotiation through the `as` MIME registry, and query
builders including `io.paginate()` (link / cursor / offset strategies, with a repeating-link guard
instead of an infinite loop) and `io.getByIds()` (comma-joined GET, falling back to POST past a
URL-length limit).

**Composition instead of machinery.** `io.defaults(match?, bag)` supplies scoped option defaults as
the lowest merge layer — applied pre-key, so defaults shape the wire _and_ cache identity. Request
and response inspectors are URL-scoped. `registerData` / `registerMime` plus `BadStatus.problem`
compose into [pluggable envelopes](Concepts%3A-pluggable-envelopes) with no new API surface.
[Compression encoders](encoders) ride the platform `CompressionStream` for gzip/deflate, with
opt-in `br`/`zstd` through `node:zlib`. The [bundle service](bundle) transparently batches requests
into a single round trip. Arrays serialize per `listSeparator`, defaulting to repeated keys — the
unambiguous form — with an explicit join available.

**Service Worker integration.** [`installSW(io)`](sw) announces the library to a controlling worker
and adds an `sw` message transport that reaches uncontrolled pages; `installChannel(io)` propagates
cache invalidation across tabs over `BroadcastChannel`, using a connected Service Worker as the
fan-out hub when there is one.

**Internal.** The API was deliberately reworked before publication rather than after, so 1.0.0
starts from a settled surface. Tests run on every runtime — 258 tests / 698 asserts on Node and
Bun, 262 / 702 on Deno, plus real-Chromium suites over both HTTP/1.1 (230 / 511) and HTTP/2
(232 / 516), the latter covering upload streaming, which is Chromium-and-h2-only. Request-dedup and
cache-tier invariants additionally carry `fast-check` scheduler property tests that explore task
interleavings. Type-checking is two-pass (`ts-check` over declarations, `js-check` over checked JS),
and the package ships its source with no build step.
