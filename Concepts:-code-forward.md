# code‐forward

Code-forward is a page-loading technique. A small inline script at the very top of the document
runs before anything else the page loads, and does the work that would otherwise wait for the
application: it starts requests, and it marks the document so that the first paint is already
correct.

**You do not need `double-meh` to use code-forward.** The technique belongs to the page, and most
of it is plain platform code. Marking the document before it paints needs nothing else at all.
Starting a request early is a plain `fetch`, and on a cacheable response the browser's HTTP cache
may carry the answer forward by itself.

What an I/O library adds is adoption. For the application's own call to resolve from a request the
section already fired, whatever owns that call has to know the request happened. `double-meh` is
built for this. It watches one global, `globalThis.__doubleMeh`, takes whatever the section left
there, and hands it to the same pipeline an ordinary call uses, where it answers in place of the
network. The call site keeps its ordinary form, and the answer is already waiting when it runs.

## Where the script goes

The section is an inline classic `<script>` in the document `<head>`:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>Example dashboard</title>
    <script>
      // the code-forward section
    </script>
    <style>
      /* optional: the rules the section talks to, inlined so they arrive with it */
    </style>
    <!-- the rest of the head: stylesheets, the application's own scripts -->
  </head>
  <body>
    <!-- whatever markup the page needs -->
  </body>
</html>
```

**Move it as far forward as the document allows.** The gain is the interval between the section and
the application's first line of code, so anything the parser meets ahead of the section comes
straight out of that interval. Two things have a claim to the space above it: the character-encoding
declaration, which the parser needs inside the first 1024 bytes, and the title. Everything else
costs.

Two placements keep the syntax and lose most of the benefit:

- **After a `<link rel="stylesheet">`.** An inline classic script that follows a pending stylesheet
  waits for that stylesheet to load before it runs.
- **After a parser-blocking `<script src="…">`.** Classic scripts run in document order, so the
  section waits for that file to download and execute.

Putting the section at the end of `<head>`, or anywhere in `<body>`, is the same mistake at full
size. By then the application's own scripts have started, and there is nothing left to get ahead
of.

## What has not happened yet

The section runs while the parser is still inside `<head>`. That position is what makes the code
look the way it does; none of it is a rule imposed by any library:

- **There is no DOM below it.** The parser has not reached `<body>`, so `document.body` is `null`
  and nothing the document declares later can be found. `document.documentElement` — the `<html>`
  element — is the one node that already exists.
- **No CSS has applied and nothing has painted.**
- **No other script has run.** No framework, no application module, no `double-meh`.

Two constraints follow. The section can have **no dependencies**, because there is nothing to import
from and no time to fetch one. And it has to be a **classic `<script>`**: a module is deferred,
which places it after the parse the technique exists to get ahead of.

What is there instead is the whole platform, which needed no loading:

- **The primordials** — `Date`, `RegExp`, `JSON`, `URL`, `URLSearchParams`, `Promise`, `Intl`,
  `TextEncoder`.
- **The state the page was opened with** — `location`, `document.cookie`, `localStorage`,
  `sessionStorage`.
- **The network** — `fetch`.
- **One element** — `document.documentElement`.

## How it talks to code that has not loaded

The section and the application are separated in time, so they cannot hand objects to each other.
Three channels cross the gap, and all three are names agreed in advance:

- **A property on `window`.** `__doubleMeh` is the name `double-meh` watches for. Your own values
  ride the same way, under your own name.
- **A class or a `data-*` attribute on `document.documentElement`.** CSS reads it as soon as the
  rules arrive, and the application reads it back later instead of deriving the same state twice.
- **The platform's own stores** — a cookie, a Web Storage entry, an `AbortController` parked on
  `window` for the application to abort later.

## What it is for

Two returns, and a page can take either one alone:

- **The network starts earlier.** Applications are large, and the techniques that load them
  assume the browser fetches and executes the code asynchronously. A request fired from `<head>`
  short-circuits that wait: its round trip overlaps the download, the parse, and the execution of
  everything else. The gain is largest on a cold cache, where the application's files have to come
  down before a line of them runs, and it survives a warm one, where parsing and startup still
  take time. Measure that interval on your own page; it is what the technique has to work with.
- **The first paint is already correct.** State that the stylesheet cannot know — a view chosen by
  a query parameter, a theme stored on the device — reaches the root element before the parser
  reaches the markup that depends on it. The page paints once, in the right configuration, instead
  of painting a default and rearranging.

## Compared with `<link rel="preload">`

The platform has a declarative way to start a fetch from the markup, and where it fits, it is the
cheaper tool:

```html
<link rel="preload" as="fetch" href="/api/me" />
```

`rel="preload"` starts a high-priority fetch for the current navigation. `rel="prefetch"` is the
low-priority, speculative form, aimed at a navigation that has not happened yet. Use either one
when the request is a plain GET to a URL you can write down while authoring the page, and keep
using it there: a link relation costs no script and runs even earlier than the section does.

Four things a link relation cannot do:

- **Any verb but GET.** A bundle request carrying an array of URLs is a `PUT` or a `POST`, and no
  link relation expresses one.
- **Custom headers.** `crossorigin` selects the CORS and credentials mode, and that is the whole
  of the control. A tenant header, a pinned `Accept`, a correlation id: none of them.
- **A URL computed at run time.** The `href` is literal in the markup, so it cannot be built from
  `location`, a cookie, or a stored value.
- **Hand the response to the library.** A preloaded response sits in the browser's cache, not in a
  promise, so there is nothing for `double-meh` to adopt. The application's call is a second
  `fetch` that the cache may or may not satisfy, and the request mode has to match or the browser
  fetches again. Nothing seeds the library's own dedup entry or cache record.

Dashboards are where the difference decides it. Several endpoints are needed together, which is
best answered by one bundled request, and that means an array of URLs in a request body. Use a
link relation for the static GETs it covers and the section for the rest; they sit in the same
`<head>` and do not conflict.

## Optional by design

A page that skips code-forward entirely still works. Its requests start later, once the
application's own modules have loaded and run, and nothing else changes: same call, same result,
same code path. There is no degraded mode to handle and no second implementation to keep in step.

That makes it a performance tool, applied selectively and late. Get the algorithms right and the
application correct first, then look at what holds the page. If one request gates the first useful
paint, hand that one over. If three do, hand over three. Everything else loads the way it already
does.

Hand over a read whose answer the default decode serves. The hand-over decodes by its
`Content-Type`: JSON arrives parsed, any other type arrives as text, and a type that a
`registerMime` processor claims arrives as the processor's output. So a server that types its
answers reliably can hand over any payload. For more information, see
[Pluggable envelopes](Concepts%3A-pluggable-envelopes). A call that passes `decode` skips the
hand-over and sends its own request. Only the cache can spare that request, once it has saved the
hand-over's answer. Leave such a call out of the section: skipping it changes only when its data
arrives.

## What has to cooperate

**The platform alone**, for most of the section's work. Marking the root element,
clearing storage, bouncing a post-login return — the flash-of-unstyled-content family — is the
section talking to the platform and to its own CSS. No library is in that path.

**The I/O library, and in practice only the I/O library.** The request half is the exception. An
I/O layer owns the application's requests, which makes it the one component able to recognize a
request the section already issued and resolve a later call from it. Frameworks, component
libraries, and state managers never see the hand-over and have nothing to contribute to it.
`double-meh` is an I/O library and supports the technique directly: the `__doubleMeh` protocol
below is its whole side of the contract. Against an I/O layer that knows nothing about
code-forward, the paint half still works and the early `fetch` still runs, but nothing adopts the
answer. The application issues its own request, and only the browser's HTTP cache can spare it the
second round trip.

**The server.** The section carries no dependencies and should carry as little logic as possible,
which makes cheap answers valuable out of proportion to their size. A value precomputed into the
document, a cookie the section only reads, or one endpoint that returns everything the page needs
in a single response all move work out of the slot and into the place that can afford it. For more
information, see [Push the work to the server](#push-the-work-to-the-server).

## The `__doubleMeh` protocol

`double-meh` reads and writes exactly one global, `window.__doubleMeh`. It has two shapes, and
which one a snippet meets depends on whether the library has loaded yet.

### Before the library loads: three queues

The section creates the global if it is absent and pushes onto three arrays. This block goes inside
the code-forward `<script>`:

```html
<script>
  const dm = (window.__doubleMeh ||= {});

  // 1. fire the request now and hand the promise over to be adopted
  (dm.arrived ||= []).push(['/api/me', fetch('/api/me')]);

  // 2. register interest in a key, so a later call waits instead of issuing its own request
  (dm.inFlight ||= []).push('/api/config');

  // 3. configure io before any of the above lands
  (dm.setup ||= []).push(io => (io.cache.defaultTtl = 60000));
</script>
```

All three are independent and optional. A page that only wants a head start on one request pushes
to `arrived` and leaves the other two alone.

`setup` exists because a hand-over is adopted into the cache, so anything that governs the cache
has to be in place first. Setting a TTL is the small version; swapping the storage backend is the
substantial one, and it is asynchronous:

```js
(dm.setup ||= []).push(async io => {
  const {indexedDbStorage} = await import('/vendor/double-meh/storage/indexed-db.js');
  io.cache.storage = indexedDbStorage();
});
```

A callback that returns a promise is awaited before anything is adopted, so the prefetched
response lands in the store the page asked for and not in the default one. A callback that
rejects does not wedge the drain; the adoption still happens.

The library keeps whatever object it finds under that name, so a reference captured here stays
valid after the library loads.

### Which channel does what

Pick by what you have when you write the line:

| You have                                                   | Use                        |
| ---------------------------------------------------------- | -------------------------- |
| A response, or a promise of one                            | `arrived`                  |
| A request already under way elsewhere, delivered later     | `inFlight`, then `arrived` |
| Something `io` has to be told before either of those lands | `setup`                    |

**`arrived` is the common case.** It claims the key as it is called, so an application call for
that key waits on your promise instead of issuing a request of its own. The section fires the
`fetch` and hands the promise over in the same breath, and nothing else is needed.

**`inFlight` is for a request the section did not make.** A service worker, an earlier page, or a
separate script already has it running, and the response will arrive by some other route.
Reserving the key tells the library not to start its own request for it, and a later `arrived`
delivers the response to everyone waiting. The cost is the matching obligation: a key reserved
this way and never delivered leaves the application's call waiting, so reserve only what you will
deliver. The wait ends when another call of the key comes more than `io.track.retainMs` (60 seconds)
after the reservation: that call sends the request, and its answer goes to everyone waiting. For how
long a delivered response is kept, see [How long a hand-over lasts](#how-long-a-hand-over-lasts).

### After the drain: three functions

Loading `double-meh` drains the queues in one pass: `setup` callbacks run first and receive `io`,
then each `inFlight` key is registered on [track](services-track), then each `arrived`
`[target, response]` pair is adopted: it answers in place of the network and the
[cache](services-cache), so `track` shares it, the cache keeps it, and the inspectors and every
service above the cache see it. A setup callback that returns a promise is awaited before
anything is adopted, so a cache backend imported there is in place when the hand-over lands. The
drain ends by firing the `ready` event.

The global then stays a small protocol marker. It is **not** upgraded into the `io` object, by
design: a copied handle would diverge from the live instance as soon as `io` is reconfigured.
Three functions replace the three queues:

| Job                        | Before the drain           | After the drain    |
| -------------------------- | -------------------------- | ------------------ |
| Run a callback with `io`   | `dm.setup.push(fn)`        | `dm.use(fn)`       |
| Register interest in a key | `dm.inFlight.push(target)` | `dm.fly(target)`   |
| Hand a response over       | `dm.arrived.push([t, r])`  | `dm.arrived(t, r)` |

The names do not line up, and the failure modes differ:

- `dm.setup` and `dm.inFlight` are **deleted** at the drain. Pushing to them afterwards creates a
  fresh array that no code reads. The work is dropped, with no error to show for it.
- `dm.arrived` keeps its name and changes from an array to a function. Pushing to it afterwards
  raises `TypeError: dm.arrived.push is not a function`.

### A section that runs after an await

Code that runs synchronously at the top of `<head>` is always ahead of the drain, so the queue form
is safe there. Code that resumes after an `await` can meet either shape. A response, a dynamic
`import()`, an IndexedDB open, or a bare `setTimeout` all give the browser an opening to finish
loading the application, and how long that takes is out of your hands: a warm HTTP cache, a faster
engine, or a future browser's module cache can each close the gap.

A snippet that suspends must therefore ask which protocol is live. The rule is the same for all
three channels: if the post-drain function is there, call it; otherwise push onto the queue.
Testing the type of the function is the whole check, and each branch is one line:

```html
<script>
  {
    const dm = (window.__doubleMeh ||= {});

    const handOver = (target, response) =>
      typeof dm.arrived === 'function'
        ? dm.arrived(target, response)
        : (dm.arrived ||= []).push([target, response]);

    handOver('/api/me', fetch('/api/me')); // synchronous: always the queue

    fetch('/api/session')
      .then(response => response.json())
      .then(({tenant}) => {
        const url = '/api/dashboard?tenant=' + encodeURIComponent(tenant);
        handOver(url, fetch(url)); // a round trip later: possibly the function
      });
  }
</script>
```

A body reads once. To hand over a response the snippet also reads itself, pass `response.clone()`
and keep the original. The braces keep the declarations out of the shared global scope; for more
information, see [Code-forward snippets](Cookbook%3A-code-forward-snippets).

The other two channels take the same shape, with the name change built in:

```js
const use = fn => (typeof dm.use === 'function' ? dm.use(fn) : (dm.setup ||= []).push(fn));
const fly = target =>
  typeof dm.fly === 'function' ? dm.fly(target) : (dm.inFlight ||= []).push(target);
```

## Installation

The drain is installed by importing the library. `double-meh` calls `installCodeForward(io)` while
its entry module evaluates, so the first `import io from 'double-meh'` anywhere in the page's module
graph installs it, once, for the default instance:

```js
import io from 'double-meh'; // the drain runs here
```

There is no placement decision to make. The import belongs wherever the application already imports
the library, and importing it twice changes nothing.

Three details are worth knowing:

- **Instances made with `io.create()` or `createIO()` do not get the drain.** Only the default
  instance does. To install it on another one, import the installer and call it:
  `import {installCodeForward} from 'double-meh'`.
- **Outside a browser the global is left alone.** With no `window` and no pre-existing
  `__doubleMeh`, the installer returns without creating anything, so importing the library under
  Node.js, Bun, or Deno has no effect.
- **Without the import, nothing throws.** The queues sit on `window.__doubleMeh` unread. The
  requests the section fired still went out, and the paint half is unaffected — only the adoption
  is missing, so the application's own calls go to the network again.

## What a hand-over is keyed by

A hand-over works with any verb. The section can `POST` a search, `PUT` a bundle request, or send
a `QUERY`, and the application's matching call resolves from it. That is what makes the request
half worth a script at all: a link relation can only ever start a GET.

**In practice those are nearly always reads.** A non-GET in the section is usually a read that
will not fit a GET: a bundle request carrying a list of URLs, a search whose criteria are too
large for a query string, a `QUERY` against a server that speaks it. The verb is a transport
detail and the operation is a fetch.

The mechanism takes no view on this. It keys on the verb, holds what you handed it, and delivers
it to the matching call, which keeps it usable for whatever a server actually requires.

The verb is a declaration, not a guarantee, and that cuts both ways: plenty of running systems
write on a GET, a page-load beacon being the usual one. So the question to ask of anything in the
section is what it does, not which verb it uses, because the section runs before the application
has decided anything. A call with an effect is performed on every page load, whether or not the
application ever asks for its result.

Such a call usually wants no hand-over at all, and the answer is to leave it out of the protocol.
The section is an ordinary script: `fetch` the beacon and push nothing onto the queues. Only what
you register becomes a hand-over, so a call nobody will ask for later simply stays a `fetch`.

What carries it is that the key is stated, never inferred. Automatic dedup stays GET-only, because
collapsing two `POST` calls the library happened to see together would be wrong. Reserving
a key with `inFlight`, or adopting one with `arrived`, is a claim about one exact request, so the
library honors it whatever the verb. An unreserved `POST` behaves as it always has: two concurrent
ones are two requests.

A target is keyed by **the method, the canonical URL with its query, and a non-default `Accept`**.
A safe verb that carries a body — `QUERY` — adds a hash of that body and of a `Content-Type` it
names, so a target repeats the type the application's call names. Any verb can state the body
component itself with `variant`, which is how two hand-overs to one URL stay apart. For more
information, see [Request keys](key).

**The target declares the verb; the `fetch` call performs it.** They are two separate statements
and nothing checks that they agree. A string target is shorthand for `{url: target}`, which means
`GET`, so anything else has to be spelled out:

```js
const body = JSON.stringify({q: 'invoices'});

// wrong: keyed as GET /api/search, so the application's io.post computes a different key
(dm.arrived ||= []).push(['/api/search', fetch('/api/search', {method: 'POST', body})]);

// right: the target says POST as well
(dm.arrived ||= []).push([
  {method: 'POST', url: '/api/search'},
  fetch('/api/search', {method: 'POST', body})
]);
```

The first form raises nothing; the key simply does not match.

**Or hand over the `Request` itself**, and the two cannot disagree:

```js
const request = new Request('/api/search', {method: 'POST', body});

(dm.arrived ||= []).push([request, fetch(request)]);
```

A `Request` target contributes its method, its URL, and its `Accept` header. Nothing else about it
reaches the key: its own `cache`, `mode`, and `credentials` are instructions to `fetch`, not to
`double-meh`.

A `PUT` dashboard read with query parameters, a pinned format, and a custom header, inside the
code-forward `<script>`:

```html
<script>
  const dm = (window.__doubleMeh ||= {});

  const qs = new URLSearchParams({view: 'summary', range: '30d'});
  qs.append('tags', 'billing');
  qs.append('tags', 'ops');

  const url = '/api/dashboard?' + qs;

  (dm.arrived ||= []).push([
    {method: 'PUT', url: url},
    fetch(url, {
      method: 'PUT',
      headers: {
        Accept: 'application/json', // pin the format: a server may otherwise answer XML
        'Content-Type': 'application/json',
        'X-Tenant': 'acme' // credentials ride the cookie, so there is nothing to read here
      },
      body: JSON.stringify({layout: 'compact'})
    })
  ]);
</script>
```

The application's own call, in its own module, is adopted whether it repeats the built URL or
describes the request structurally. Both produce the same key:

```js
const board = await io.put(
  {url: '/api/dashboard', query: {view: 'summary', range: '30d', tags: ['billing', 'ops']}},
  {layout: 'compact'}
);
```

What does and does not affect identity:

- **The method** does. Hand over the same verb the early `fetch` used. A GET hand-over is not
  consumed by a `PUT` to the same URL, and the reverse holds too.
- **Query parameters** do, and their **order does not** — the key sorts the query, so the
  structural `query` bag and a hand-built string agree. The fragment is dropped.
- **Ordinary headers do not.** `X-Tenant`, `Authorization`, anything else is free, and they need
  not appear on the target at all.
- **The body does not.** Identity is the request's address, so the hand-over has to agree on the
  verb and the URL and nothing else. With a GET there is rarely a body to disagree about. With a
  `POST` this is the thing to watch: two different payloads to one URL share a key, so reserve a
  key only for the call the application is going to make.
- **`Accept` does, unless it is the default.** Pinning the format explicitly is good practice,
  because a server that can answer XML will, given the chance. `Accept: application/json` is free
  here: it **folds to the base key**, so sending it and omitting it are one identity. That is why
  the preceding example sets the header and the target says nothing about it.

  A different media type is a different identity, and then the target has to say so, or the
  application's call computes another key and goes to the network again:

  ```js
  (dm.arrived ||= []).push([
    {method: 'PUT', url: url, accept: 'application/vnd.api+json'},
    fetch(url, {
      method: 'PUT',
      headers: {Accept: 'application/vnd.api+json', 'Content-Type': 'application/json'},
      body: JSON.stringify({layout: 'compact'})
    })
  ]);
  ```

  On the target, `accept: '…'` as an option and an `Accept` header are equivalent. Both reach the
  key.

**A hand-over is consumed once.** The entry is removed as it resolves, so a second call on the
same key goes to the network unless the cache kept the value. For more information, see
[How long a hand-over lasts](#how-long-a-hand-over-lasts).

A mismatch is never an error. The promise is not found, the request runs again, and the page still
works; the only symptom is the second call you were trying to avoid. To find a mismatch in a test,
read [`io.track.untaken()`](services-track#find-a-hand-over-that-no-call-took), which lists the
hand-overs that no call took.

## How long a hand-over lasts

A hand-over is an entry in the in-flight table. What keeps its value available after the response
settles differs by verb, and that difference is what decides how each one is used.

The rule is one line: **whatever the cache will not keep is held in memory instead.**

A **GET** is written to the cache on the way through. The cache is its durable copy, so the entry
clears at settlement and the application's call is served from storage whenever it runs. Nothing
is held, because a second store in front of the cache would shadow the cache's own expiry.

A **non-GET is never cached**, by HTTP and by `io.cache.optIn`, so the entry is **held** instead.
When the response lands with nobody waiting for it, `double-meh` keeps it until a caller comes for
it. That is what lets a `POST` fired from the section survive the application's entire startup,
which is the case the section exists for.

A **GET the cache will not take** — `io.cache` detached, or a call it declines — is held the same
way. The cache is the better home when it is there, and the hold covers for it when it is not, so
a hand-over is not lost because a page turned caching off.

Three rules bound the hold:

- **One taker.** The first matching call takes the value and the entry is released. A second call
  on the same key goes to the network.
- **Only when nobody was waiting.** If a caller was already waiting when the response arrived, it
  is delivered and nothing is held. A caller that aborted before then doesn't count.
- **`io.track.retainMs`, 60 seconds by default.** The time runs from the moment the response lands.
  An older hold is discarded at the next lookup, so a prefetch cannot answer a call made minutes
  later. Set it to `0` to turn holding off. A response still on its way has no limit: a call joins
  it however long it takes.

Holding is not caching, and the separation is deliberate. It writes nothing to storage,
revalidates nothing, and ends with the page: one response kept in memory for the reader it was
fetched for.

**A hold is keyed, not payload-aware.** The first matching call takes the held value whatever body
it was going to send, and the window is `retainMs` wide rather than the length of one fetch. Reserve a key only for the call the
application is going to make. This reaches nothing else: calls on a key nobody handed over are
never shared, so ordinary overlapping `POST` or `PUT` requests to one URL stay independent
requests with independent responses.

## Push the work to the server

The section can cascade: fetch one endpoint, read the answer, fetch the next. That costs a full
round trip per hop before the application has started, and it puts branching logic in the one place
that can carry no dependencies. Move the work to the server instead.

Three forms, cheapest first.

**Precompute and deliver with the document.** Anything the server already knows can arrive as a
cookie, a query parameter, or a hash. The section reads it with no round trip at all, which beats
any request it could have started.

**Answer with a bundle from any endpoint.** The unbundler keys on the response media type, not on
the endpoint, so an ordinary route can return a bundle. That turns a cascade into a server-side
loop: a purpose-built endpoint fetches A, derives B from it, collects whatever else the page needs,
and returns all of them as one bundle. The section sends one request and knows nothing about the
ordering. Each part lands under its own URL, so the application's later `io.get` calls find them
individually. This is a custom bundler with a custom bundling mechanism, and it needs no generic
bundler behind it: a part needs a `url` to be adoptable, and an `id` only when some caller is
already waiting on it, so a cascade endpoint can leave ids out entirely.

**Use a generic bundler when the sources are independent.** With no ordering to exploit, hand over a
plain list and let the bundler fan out. Unbundling is a response inspector installed by default, so
a bundle handed over from the section is split into its parts, and every part nobody is waiting for
yet is seeded for a future request. Inside the code-forward `<script>`:

```html
<script>
  const dm = (window.__doubleMeh ||= {});

  const payload = {
    v: 1,
    parts: [
      {id: 1, url: '/api/me', method: 'GET', headers: {}},
      {id: 2, url: '/api/config', method: 'GET', headers: {}},
      {id: 3, url: '/api/dashboard?range=30d', method: 'GET', headers: {}}
    ]
  };

  (dm.arrived ||= []).push([
    {method: 'PUT', url: '/api/bundle'},
    fetch('/api/bundle', {
      method: 'PUT',
      headers: {
        'Content-Type': 'application/vnd.double-meh.bundle-request+json',
        Accept: 'application/vnd.double-meh.bundle+json'
      },
      body: JSON.stringify(payload)
    })
  ]);
</script>
```

Nothing will ever ask for `/api/bundle` again, so its own key does no work here. The route the
response takes is what counts: it passes through the pipeline, where the unbundler splits it and
adopts each part under the part's own key, and those are the keys the application's calls
compute.

The server answers `application/vnd.double-meh.bundle+json` with `{v: 1, parts: [...]}`, each part
carrying `url`, `status`, `headers` and `body` (`encoding: "base64"` for binary).
[double-meh-bundler](https://github.com/uhop/double-meh-bundler) implements that side. The
application's ordinary calls then resolve from the seeded parts:

```js
const me = await io.get('/api/me'); // served from the bundled part
```

One request leaves the page, three answers are waiting when the application comes up, and the
section stays a list of URLs.

**Warm the shared cache when a service worker is present.** With
[double-meh-sw](https://github.com/uhop/double-meh-sw) installed, `io.bundle.writeThrough = true`
also writes each part into the `io-shared` Cache API bucket, which is that worker's shared cache
tier. The drain runs `setup` before `arrived`, so setting it from the section applies to the bundle
handed over in the same script:

```html
<script>
  const dm = (window.__doubleMeh ||= {});

  (dm.setup ||= []).push(io => (io.bundle.writeThrough = true));
  // ...then the `arrived` push from the preceding example
</script>
```

The prefetch then outlives the navigation that started it and is visible to every other tab, which
a page-local cache cannot do. For more information, see [sw](sw).

**Ask for the buffered `+json` form**, as in the preceding example. The streamed `+jsonl` framing is
read by the bundle send itself, never by the response inspector a hand-over passes through, so a
streamed bundle pushed this way is not adopted.

**A part's `url` has to match the key the application will compute.** The identity rules apply to
parts too, with the same quiet symptom: a part nobody matches is never found, and the application
requests it again. For more information, see [bundle](bundle).

## Where the gain is largest

The hand-over and a bundle behind it are worth the most on dashboard-type pages: many independent
panels, each with its own endpoint, all of them needed before the page is useful. The gain scales
with the number of cold-start requests, and it arrives without touching the endpoints themselves.
Assembling a dashboard from endpoints that already exist and putting one bundled prefetch in the
section buys much of what a careful server-side redesign would, at a fraction of the work, and it
leaves that redesign available later if the page earns it.

## Beyond I/O: state before first paint

Starting requests is one job the section does. The other needs no library and no network at all.
Being the first code the page runs makes it the home for state housekeeping in general: clearing
browser storage so that a refresh resets the client completely, bouncing a post-login return to its
saved destination, and marking the document with UI state read from the location.

Take a page whose panels are chosen by a query parameter or a hash. The HTML paints in whatever
default the stylesheet describes. The application loads, its module parses `document.location`, and
the view switches. The user watches the page rearrange itself. Nothing arrived late here except the
state.

Marking the root element before the HTML is interpreted removes the intermediate paint. Both parts
go in the `<head>`, in this order:

```html
<head>
  <script>
    const view = new URLSearchParams(location.search).get('view') || 'split';
    document.documentElement.classList.add('view-' + view);
    // document.documentElement.dataset.view = view; // an attribute serves equally
  </script>
  <style>
    .view-edit .pane-preview {
      display: none;
    }
    .view-preview .pane-edit {
      display: none;
    }
  </style>
</head>
```

A class and a `data-*` attribute differ only in the selector that reads them. Keep the rules inline
in the `<head>` unless the stylesheet carrying them is already loaded or preloaded: a mark that
lands before its rules do still paints the default first.

The application's own module reads the mark back instead of deriving the state a second time, so
the precedence rule — URL, then stored preference, then viewport — stays in one place.

The same shape covers a theme read from storage, which is where most pages meet this problem first:

```html
<script>
  const theme = localStorage.getItem('theme');
  if (theme === 'light' || theme === 'dark') document.documentElement.dataset.theme = theme;
</script>
```

**Order the residents with care.** Everything in the section shares one slot, and some of it
conflicts: a post-login bounce goes ahead of a storage clear, so the saved destination is read
before the clear can erase it.

## The `ready` event

The drain ends by firing a one-time [event](events), `ready`. It fires once per installation and is
not replayed, and a synchronous drain has already fired it by the time the import statement
returns:

```js
import io from 'double-meh';
io.on('ready', () => {}); // too late — the drain already ran
```

Register the listener from a `setup` callback instead, which the drain runs before it adopts
anything:

```js
((window.__doubleMeh ||= {}).setup ||= []).push(io => io.on('ready', () => {}));
```

## See also

- [Code-forward snippets](Cookbook%3A-code-forward-snippets) — ready-to-paste pieces for the section
- [track](services-track) · [cache](services-cache) · [bundle](bundle) · [sw](sw) ·
  [events](events) · [Core API](Core-API)
