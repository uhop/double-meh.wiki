# Release notes

This is the long-form release history for `double-meh`. The
[README](https://github.com/uhop/double-meh#release-history) carries a short summary of the most
memorable items per release; this page goes into the detail that doesn't fit there — internal
changes, calibration notes, related wiki / repository changes, and credits.

## 1.4.0 — 2026-12-25

**`readTimeout` ends a request that goes silent.** A connection can die without closing, and since
identical reads share one request, every later call of the same URL waited with the first.
`io.readTimeout`, or the `readTimeout` option of one call, limits how long an attempt can go on with
nothing received, before the response or between the parts of its body. Past the limit, the request
is aborted, every call that shares it rejects with `TimedOut`, and the next call starts afresh. It's
off by default. A number covers the calls that read, and a function picks the limit for each
request. For more information, see
[End a request that goes silent](Requests-and-options#end-a-request-that-goes-silent).

**`io.activity` counts requests in flight and unfinished writes.** The new module
`double-meh/services/activity.js` answers two questions that a page asks: whether to show a spinner,
and whether to warn a person who leaves. `io.activity.watch(fn)` reports `pending` and `writes` at
each change. `isWrite` corrects the count for a `POST` that only reads, and `hold`, `resume`, and
`end` let a service of your own report a wait. The main entry doesn't install it: call
`installActivity(io)`. For more information, see [Activity](services-activity).

**A refused stream keeps the server's reason.** Up to 1.3.2, a refused `io.stream` call threw a
`BadStatus` whose `data` was a cancelled stream. The error now carries the parsed body on `data` and
`problem`, like the error of an ordinary call, on `io.stream.get` and the duplexes alike.
`io.records` and `io.sse` carried it before, and now read no more of a refusal than the rest. For the
limits, see
[When the server refuses](Concepts%3A-streaming#when-the-server-refuses).

**`io.track.untaken()` lists the hand-overs that no call took.** A key on that list means that a
page's head script and its own call ask for different things, so a test of the page can find the
difference. For more information, see
[Find a hand-over that no call took](services-track#find-a-hand-over-that-no-call-took).

**Hand-overs that come late, or not at all, are handled.** The `io.track.retainMs` window starts when
the answer lands, where it started at the hand-over, so a call joins a slow answer however long it
takes. A key that `io.track.fly` reserved counts as lost when no answer is adopted within `retainMs`: the
next call sends the request, and every waiter gets the answer. Up to 1.3.2, a call on such a key
waited forever when the cache kept its answer. A hand-over also survives the callers that aborted
while they waited for it, and the next call takes it.

**Fixes for calls that are aborted.**

- An abort before the request was sent left an unhandled rejection, although the caller got its
  error. Node, Bun, and Deno end the process on one. A server that passes a client's
  disconnect to an outgoing write was open to this.
- A call made right after the last waiter of a shared request aborted got that waiter's error. It
  now sends a request of its own, so you can cancel a load and start it again at once.
- In Firefox, an abort while the body was read lost the reason you gave to `abort()`.

**Other fixes.** A call that opts out of tracking, for example one with a `transport` of its own, no
longer joins a tracked request that is in flight for the same URL. An untyped string body and an
object that serializes to the same JSON no longer share a `QUERY` key, since `fetch` sends them
under different types.

**Upgrading: some behavior changes.** One of our own tests asserted that a refused stream's body was
cancelled, and was rewritten.

- A refused stream's error arrives once its body is read, where it came with the headers. The read
  stops at 1 MiB or 10 seconds. To get the body as a stream, pass `{ignoreBadStatus: true}`.
- A refused `io.records` or `io.sse` call fires `'failure'`, where it fired `'success'`.
- An error answer labeled as JSON that doesn't parse throws `BadStatus` with the text on `data`, where
  it threw `FailedIO`.
- `io.inFlight` no longer counts a run when its `'success'` or `'failure'` fires. A listener that
  subtracted one must stop.
- A cached answer to a `QUERY` with an untyped string body is fetched once more, under its new key.

**Internal.** The time limits live in `src/limits.js`, a module the pipeline always loads. With
brotli, the smallest page grows from 10,498 to 13,076 bytes (25%), and the default entry from
34,204 to 36,838 (8%). `parsedBadStatus`, an undocumented helper in `src/records.js`, is gone.
`npm run test:browser:all` runs the suite in Chromium, Firefox, and WebKit.

**Wiki.** [No-build browser pages](Cookbook%3A-no-build-browser-pages) and
[esbuild bundles](Cookbook%3A-esbuild-bundles) carry sizes measured on this version, and the preload
list on the first names `limits.js`.

## 1.3.2 — 2026-12-01

**A forced `decode` keeps a refusal's message.** Up to 1.3.1, a named `decode` mode read an error
answer the way it read a success. A `blob` download that the server refused threw a `BadStatus`
whose `data` was a `Blob` and whose `problem` was `undefined`, so the caller lost the server's
reason. A named mode (`'json'`, `'text'`, `'blob'`, `'arrayBuffer'`, or `'formData'`) now
decodes a successful answer only. An error answer, thrown as `BadStatus` or kept with
`ignoreBadStatus`, decodes by its `Content-Type`, as it does with no `decode`, so `data` and
`problem` carry the server's reason. `'response'` and a function decoder see every status as before.
Found while moving vault-storage's downloads onto `double-meh`. For more information, see
[Requests & options](Requests-and-options) and [Response envelope](envelope).

**Upgrading: this is a breaking change for code that reads a forced decode's error body.** One of
our own tests asserted the old behavior and was rewritten to the new one. An error answer's `data`
now follows its `Content-Type`, whatever mode the call forced. Forced `'blob'`, `'arrayBuffer'`, or
`'text'` on a JSON refusal yields the parsed object where it yielded raw bytes or a string. Forced
`'json'` on a refusal labeled `text/plain` yields the raw string where it yielded the parsed object,
and `problem` still parses it. To read an error body another way, pass a function decoder, which
sees `response.ok` itself, or `decode: 'response'`.

**Wiki.**
[Concepts: code-forward § Optional by design](Concepts%3A-code-forward#optional-by-design) now
says which calls take a hand-over: a read that the default decode serves. A call that passes
`decode` sends its own request unless the cache has already saved the hand-over's answer.

## 1.3.1 — 2026-11-30

**`io.adopt` runs the whole pipeline.** Up to 1.3.0, an adopted response was settled by decode and
the response inspectors alone. The request inspectors, the services, and the events didn't see it,
so a service that reacts to a status, such as signing in on a 401 or waiting out a 429, missed
every answer a page's head script handed over. The handed-over response now answers in place of
the cache, every service under it (priority 50 and below: retry, bundle, and mock), and the
transport. The request inspectors, the `'request'`, `'success'`, and `'failure'` events, a service
attached above the cache, decode, and the response inspectors see it as an ordinary call's answer.
A service that sends again goes down the whole chain to the network. `io.inFlight` counts an
adopted request, and a source that rejects arrives as `FailedIO` with its error on `cause`. A
successful GET is still saved to the cache in the background, off the answer's path, and a failed
answer is no longer stored. Found while moving vault-storage's UI onto `double-meh`. For more
information, see [track § Relationship to `io.adopt`](services-track#relationship-to-ioadopt).

**A `QUERY`'s `Content-Type` is part of its identity.** RFC 10008 §2.7 says the cache key for a
`QUERY` incorporates the request content and its related metadata, and the media type is part of
what a query asks. Up to 1.3.0, two `QUERY` calls with one body and two types shared one request
and one cache entry. The type you name, in `headers` or through `as`, now enters the body hash,
unless it is the type the body is sent with anyway: JSON for an object or an array, none for a
string or `URLSearchParams`. Every key 1.3.0 stored for an untyped `QUERY` stays valid. The type is
compared as written, so a code-forward target for a typed `QUERY` repeats the type the
application's call names. Found by `double-meh-bundler`'s `QUERY` conformance probe. For more
information, see [Request keys § The body dimension](key#the-body-dimension).

**Internal.** `io.adopt` reaches the pipeline through a private route, so `io.run` keeps its single
argument. A test's bundling predicate compares URL origins instead of a string prefix, which closes
a CodeQL `js/incomplete-url-substring-sanitization` alert in test code. The body serializer in
`src/key.js` lost a final guard that always passed, found by an apodict gate run. Nine tests
were added, and no existing assertion changed.

## 1.3.0 — 2026-11-28

**The cache persists by default.** The default storage is now `autoStorage(defaultCandidates)`: in
a browser, IndexedDB, then the Cache API, then `sessionStorage`, then memory; memory everywhere else.
The browser rungs are gated on `window`, because Node 26 exposes a process-global `sessionStorage`
and Deno exposes `caches`. The ladder probes when the first cached request arrives. The choice is reported
on `io.cache.backend` and by a `cache-backend` event, and `onPick` sees it too. The store is
origin-scoped under the name `double-meh`, so it survives a navigation and `io.create()` instances
share it. To change the order, pass your own list to `autoStorage`. `io.cache.watch(promise)` lets
`io.cache.idle()` cover an adoption whose write hasn't started yet, a gap the old synchronous
default had hidden.

**Upgrading: this is a behavior change.** Up to 1.2.0, a page reload started with an empty cache. In
a browser, cached responses now outlive the page, and every `io` instance on the origin reads the
same store. An application that caches per-user data should clear the cache when the user signs out
or switches accounts, or the next user of that browser can be served the last one's responses. For
the steps, see
[Cookbook: caching § Clear on a change of identity](Cookbook%3A-caching#clear-on-a-change-of-identity).
To keep the old behavior, set `io.cache.storage = memoryStorage()` (from
`double-meh/storage/memory.js`) before the first request. Two of our own tests assumed the memory
default and were corrected to the new behavior, which is why this is called out here. The CLI side
is unchanged: memory stays the default outside a browser.

**Three new backends, a byte cap, and quota handling.** `indexedDbStorage`, `webStorage` (over
`sessionStorage` by default, or any `store`, with `name` as a key prefix), and `opfsStorage` join
memory, the file system, SQLite, and the Cache API. `memoryStorage({maxBytes})` caps memory and
evicts the least recently used entries. A full store raises `io.CacheFull`, with `key`, a `reason`
of `'too-large'`, `'quota'`, or `'error'`, and the backend's error on `cause`. A write the cache
makes on its own doesn't fail the request: it evicts the entries nearest to expiry, retries, and
reports a `cache-skip` event. An explicit `io.cache.save()` rejects instead. `maxEntryBytes`
(default `Infinity`) refuses an oversized entry before any write.

**The cache takes freshness from the server, when the server knows it.** A positive `max-age` or a
future `Expires` sets the entry's life; an explicit `cache: {ttl}` still wins, and
`io.cache.defaultTtl` fills in last. `fromHeaders` (default true) turns that off per call or per
pattern. `no-cache`, `must-revalidate`, and `max-age=0` are ignored, since they say the server
doesn't know. `no-store` sends the entry to `io.cache.volatile`, a memory tier beside the durable
store, so it speeds the page up and dies with it. `cache: {vary: false}` overrides `Vary`, including
`Vary: *`, for an application that handles variance itself.

**`io.query` sends RFC 10008 `QUERY` reads.** A `QUERY` is safe and idempotent, so it's tracked and
cached like a GET, with a key that folds in the body: a hash of stable data, or the `variant` you
give. A body with no stable form (a stream, a `Blob`, `FormData`) opts out of both. There's no
automatic substitution of `POST`. `io.getByIds.overflow: 'query'` sends an id list too long for the
URL as a cacheable `QUERY` instead of a `POST`. `safeMethods`, `bodyKeyOf`, and `normalizeTarget`
in `double-meh/key.js` are the shared rules, and `requestKey` gained the body component.

**`QUERY` parts in bundles.** A `QUERY` joins a bundle as a part with its body, encoded as a response
part's is. A bundler serves such parts only when its deployer opts in (double-meh-bundler's
`methods: ['GET', 'QUERY']`). One that doesn't answers a synthetic 405, and the client sends that
request on its own and stops offering `QUERY` to that bundler. A boolean `io.bundle.theDefault`
still covers GETs only. A `QUERY` part's answer isn't stored under its URL, which names a GET.

**Bundler selection and the envelope verb.** `io.bundle.method` sets the verb the bundle request
uses (default `PUT`), globally or per registered bundler. A registered bundler can select by
`host`, compared as a parsed host name, because a string prefix of `https://api.example.com` also
matches `https://api.example.com.evil.test`. `retryIndividually` (off by default) sends each request
on its own when a bundler rejects the whole envelope.

**`io.job` follows a long-running server job.** It POSTs the job, polls the status URL its 202
names at the pace the server asks for (`Retry-After` first, then the job's `poll` block or
`io.job.schedule`), and resolves with the results. `io.job.wait` follows a job submitted earlier.
`deadline` counts from the submit, defaults to `Infinity`, and aborts the request in flight when it
passes. A failed or cancelled job rejects with an `IOError` whose `envelope` is the last status.
`io.job.adapter` reads other servers' shapes. Checked live against apodictum's jobs API.

**A time limit per retry attempt.** `retry: {attemptTimeout}`, or `io.retry.attemptTimeout`, ends an
attempt that stalls and retries it, so one hung connection no longer spends the whole call's
`timeout`. Every stalled attempt is a `TimedOut`, and the earlier attempts ride on the final error's
cause as an `AggregateError`.

**Hand-overs.** `io.track.fly` now holds the key it reserves, so a later call waits for the
adoption instead of making its own request. An explicit hand-over is honored for any verb, while
automatic dedup stays GET-only. A `Request` or a `URL` is a first-class target. A hand-over the cache
won't keep, such as a `POST` that lands before the application loads, is held in memory for its
first taker for up to `io.track.retainMs` (60 s).

**`decode: 'response'`, and a crash on cached empty statuses.** `decode: 'response'` resolves with
the `Response` itself, at every status, `204` and `HEAD` included. A cacheable GET answering `204` or
`205` used to throw on the way back from the cache, because a stored empty body is still a body to
the `Response` constructor. The null-body status table (`nullBodyStatus` in `double-meh/envelope.js`)
now serves all four places that rebuild a response.

**Documentation.** New cookbook pages cover pages with no build step and esbuild bundles, the
latter with a test that runs the real bundler on every test run. "Cookbook: adapting endpoints"
gained a recipe for a job API that takes a `PUT` or its own payload shape.

**Internal.** Every dependency is at its latest release, with Playwright 1.65.1 and tape-six 1.18.1.
The browser benchmark pages load nano-bench from `node_modules` again, and they now clear every
backend after a run. Three test-isolation defects were fixed:

- One test emptied the shared response inspectors, which broke the bundle tests under the in-process
  runner. The suite-hygiene test now refuses that.
- Two write-through tests waited on a Cache API write by counting ticks, which load could outrun.
- Shared state between files leaked under the parallel runner.

## 1.2.0 — 2026-08-08

**Streamed bodies over the `sw` transport.** A request through `{transport: 'sw'}` used to come back
as one `ArrayBuffer` no matter what shape asked for it. The body is now negotiated per request: any
call that sets `stream` — `io.stream.*`, `io.records.*` — asks the worker to transfer a live
`ReadableStream`, so records arrive as the server produces them instead of after the last byte.
Parsed and envelope calls keep the buffered default deliberately: buffered is the path where the
worker seeds its shared Cache API tier _before_ it replies, and that ordering is what lets a prefetch
survive a navigation. A worker that cannot transfer streams answers buffered anyway, so asking never
needs a capability check, and a client that never asks sees byte-identical v1 traffic — which is why
this widened the contract without moving `CONTRACT_VERSION`. The flag discriminates, exactly as the
content type does for the bundler's `+jsonl` framing. Lockstep with `double-meh-sw`.

**A malformed SSE `retry:` no longer storms reconnects.** The field was read with `Number(value)`,
but `Number('')` is `0` — so a server emitting an empty `retry:` collapsed the reconnect delay to
zero and produced 77 connections in 150 ms. The parser now accepts only ASCII digits, per the spec.
The fix grew a second half during verification: a digits-only value past `setTimeout`'s 32-bit
ceiling is substituted with a delay of `1`, which is the same storm by another route and a
pre-existing hole that every earlier validity check passed. The final form is a digits test plus a
clamp.

**`{transport: 'sw'}` resolves relative URLs against the page.** `io:fetch` carried whatever
`buildUrl` produced, and `buildUrl` returns the URL unchanged when there is no query — so a relative
URL crossed the channel relative, and the worker resolved it against _its own script_. Demonstrated
in Chromium from `/deep/page.html`: `fetch('api/rel')` hit `/deep/api/rel` while the same URL through
the transport hit `/api/rel`, silently, with a 200 — and adding one query parameter made it correct
again, because that is `buildUrl`'s absolutizing branch. The transport now sends `absoluteUrl(url)`,
newly exported from `double-meh/key.js`: resolution only, not `canonicalUrl`, which sorts the query
and drops the hash — right for an identity key, wrong for a URL about to be fetched. Only the page
can do this; the worker has no way to learn the page's base. The two bases coincide whenever the page
and the worker script share a directory, which is why flat deployments were correct by accident and
the defect hid from every existing test.

**Internal.** The streamed path arrived with a coverage hole worth naming: the fake worker in the
test suite gated its streamed reply on the same platform probe the real worker uses, so Node and Deno
only ever exercised the streamed branch and Bun (which cannot transfer a `ReadableStream`) only the
buffered one — no runtime tested a streamed ask against a non-streaming worker, which is the design's
whole safety claim. Deleting the negotiation left the entire suite green. The gate is now injectable
in the double, so the fallback is deterministic everywhere, and a liveness assertion distinguishes
the two paths, which are otherwise indistinguishable from the caller's side. `ARCHITECTURE.md`'s
dependency graph gained the `src/sw.js → src/key.js` edge it had been missing.

## 1.1.1 — 2026-08-08

**`io.paginate` cannot loop forever on a stuck offset.** The links arm already guarded against a
repeated page with a `visited` set, and the cursor arm with `lastCursor`; the offset arm had neither,
so a server that echoes a fixed `offset` — the shape produced by ignoring an `offset` parameter it
does not recognize — kept the walk re-yielding the same rows indefinitely. The computed offset is now
checked for strict advance and a non-advancing one throws `FailedIO: io.paginate: the offset repeats
a page`, matching what the other two arms already did. The check compares the _computed_ offset rather
than the server's echoed one, which also catches an oscillating echo that a
compare-against-previous would miss. The wiki had promised this behaviour ("throws `FailedIO` instead
of looping forever") while naming only `next` and cursor, so the documentation was ahead of the code.

**Paging precedence is now written down.** The four shapes are tried in order per response — body
`links`, `cursor`, numeric `offset`, then the `Link` response header — so an envelope carrying two
signals is paged by the first that matches, and a body carrying none of the three falls through to
the header rather than ending the walk. Behaviour is unchanged; only the documentation is new.

**Internal.** Two tests added, one of them covering the _cursor_ repeat guard, which had shipped
untested. The guard is negative-controlled: weakening its comparison hangs the suite, which is how
the test is known to exercise it. Nullish guards across `src/` moved to optional chaining where a
`typeof` conjunct already excluded the falsy scalars — checked for equivalence before applying, and
deliberately not applied to predicate return positions. `dev-docs/design.md` gained an
endpoint-adapters section, with [Cookbook: adapting endpoints](Cookbook%3A-adapting-endpoints) as its
task-oriented companion. Gate: 268 / 734 on Node and Bun, 272 / 738 on Deno, Chromium 239 / 540 over
HTTP/1.1 and 241 / 545 over HTTP/2.

## 1.1.0 — 2026-08-08

**Streamed bundles.** The [bundle service](bundle) gained `streaming` (default `false`, settable
globally as `io.bundle.streaming` or per bundler in `register()`). With it on, the send offers
`application/vnd.double-meh.bundle+jsonl` alongside the buffered type, and a bundler that speaks it
flushes parts as their upstreams complete — **each waiter resolves the moment its own part lands**
rather than after the whole envelope, so one slow upstream no longer holds a window hostage. The
framing is JSON Lines: a `{"v":1}` header line, then one part per line. Nothing else moves — part
shapes, ids, caching, `writeThrough`, synthetic-part errors and `BadStatus` mapping are identical
to the buffered path, and a bundler that answers `+json` anyway is handled transparently, losing
only the early delivery.

**The version did not move with the framing.** Because the parts are byte-identical, bumping `v`
would have falsely signalled a payload change and forced a version branch into every future client.
`v` stays `1` and the **content type is the discriminator** — which put a hazard in the middle of
the design: `…bundle+json` is a string _prefix_ of `…bundle+jsonl`, so the existing
`startsWith` test in the unbundling inspector would have unpacked a streamed body as a buffered
one. Both sides now compare the content-type essence, and both this repo and
`double-meh-bundler` carry a regression test for it.

**It is opt-in because it costs compression.** Parts only arrive early if the server flushes its
compressor per part, and that flush measures **+25% bytes at 10 parts, +39% at 20, +57% at 50**
against one-shot gzip of the buffered envelope. Compression locality is the win that made bundling
beat HTTP/2 in the first place, so this is a real trade rather than a free upgrade: stream when part
latencies are uneven enough that time-to-first-part outweighs bytes. Parts also arrive in
**completion order**, not request order — correlation has been by `id` since 1.0.0 precisely to
allow this — and base64 parts are still held to the end so text parts stay contiguous in one
compression window.

`double-meh/services/bundle.js` now also exports `BUNDLE_JSONL_MIME`. The server counterpart is
`double-meh-bundler`'s own `streaming` option, which declines to stream whenever a `processBundle`
transform is configured — that transform needs the whole envelope, and silently skipping a
configured transform (it may be redacting) is worse than not streaming.

**Internal.** Tests: 266 / 728 on Node and Bun, 270 / 732 on Deno, plus real-Chromium suites over
HTTP/1.1 (237 / 534) and HTTP/2 (239 / 539). The streamed path is covered end-to-end — a wire test
against the reference bundler fixture asserts a fast part resolves while a 250ms part is still
upstream — alongside unit tests for negotiation, mid-stream resolution, per-part synthetic failures,
missing parts, buffered fallback, and the prefix-collision regression. `ARCHITECTURE.md` and
`AGENTS.md` picked up `records.js` and `sse.js`, which had been missing from the module maps since
they were added, and the new `services/bundle.js` → `records.js` edge.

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
