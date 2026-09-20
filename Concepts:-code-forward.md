# code‐forward

Code-forward lets a page **fire requests and apply config before `double-meh` (or your app) has
finished loading**, then adopts the results seamlessly — the network never waits on
script-download → parse → execute. It is driven by a single global, `globalThis.__doubleMeh`.

```js
import io from 'double-meh'; // installs code-forward automatically
```

## Optional by design

A page that skips code-forward entirely still works. Its requests start later, once the app's own
modules have loaded and run, and nothing else changes: same call, same result, same code path. There
is no degraded mode to handle and no second implementation to keep in step.

That makes it a performance tool, applied selectively and late. Get the algorithms right and the
application correct first, then look at what holds the page. If one request gates the first useful
paint, hand that one over. If three do, hand over three. Everything else loads the way it already
does.

What skipping it costs is the gap between the document arriving and the app's own modules running,
so measure that gap before spending anything on closing it.

## What the slot is

A code-forward script runs in a browser with no DOM below it, no application JavaScript, and no CSS
applied yet. Everything else the platform offers is already there.

- **Read anything the document exposes.** `location`, `document.cookie`, `localStorage` and
  `sessionStorage` — the state the page was resumed with.
- **Use the primordials freely.** `Date`, `RegExp`, `URL`, `URLSearchParams`, `JSON`, `fetch`. None
  of it came from a library, so none of it has to be waited for.
- **Talk to CSS through `document.documentElement`.** It is the one element that exists this early. A
  class or a `data-*` attribute on it, with the matching rules inlined in the `<head>`, is how the
  slot reaches the page's appearance.
- **Talk to later JavaScript through a `window` property.** The early code and the app cannot share
  objects, so the hand-off is a name agreed in advance. `__doubleMeh` is exactly that, and your own
  values can ride the same way.
- **Talk to the network with `fetch`.** It is the only transport here.

Two constraints follow from the position rather than from taste. The script can have **no
dependencies**, because nothing has loaded yet. And it has to be a **classic `<script>`** — a module
is deferred, which puts it after the very parse it exists to get ahead of.

## Pre-load: the command queue

Before the library loads, `__doubleMeh` is a plain command queue. An inline `<head>` script pushes to
three arrays:

```html
<script>
  const dm = (window.__doubleMeh ||= {});

  // 1. Fire the request NOW and hand the promise over to be adopted:
  (dm.arrived ||= []).push(['/api/me', fetch('/api/me')]);

  // 2. Register interest in an in-flight key (dedupe a request made elsewhere):
  (dm.inFlight ||= []).push('/api/config');

  // 3. Queue setup to run once io is live (a promise here is awaited before anything is adopted):
  (dm.setup ||= []).push(io => io.inspect.request(injectAuth));
</script>
```

## Post-load: the drain

When `double-meh` loads it drains the queue — `setup` callbacks run with `io`, `inFlight` keys are
registered on [track](services-track), and each `arrived` `[target, response]` pair is adopted (into
`track` for in-flight sharing and into [cache](services-cache) for durability — the cache is on by
default, so a bare `io.get` reads the seeded entry with no options). Your normal call then resolves
from the early fetch instead of hitting the network again:

```js
import io from 'double-meh';

const me = await io.get('/api/me'); // resolves from the <head> fetch — no second request
```

## A richer hand-over: another verb, query parameters, headers

The section is a plain inline `<script>`, so it has the whole platform — any method, `URLSearchParams`,
any headers it likes. Only the _identity_ has to line up: a target is keyed by **method + the built URL
(query included) + a non-default `Accept`**, and nothing else. A `PUT` dashboard read with query
parameters, a pinned format, and a custom header:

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
        Accept: 'application/json', // pin the format — a server may otherwise answer XML
        'Content-Type': 'application/json',
        'X-Tenant': 'acme' // credentials ride the cookie — nothing to read at this point
      },
      body: JSON.stringify({layout: 'compact'})
    })
  ]);
</script>
```

The app's own call is adopted whether it repeats the built URL or describes the request structurally —
both produce the same key:

```js
const board = await io.put(
  {url: '/api/dashboard', query: {view: 'summary', range: '30d', tags: ['billing', 'ops']}},
  {layout: 'compact'}
);
```

What does and does not affect identity:

- **Method** does. Hand over the same verb the early `fetch()` used.
- **Query parameters** do, but their **order does not** — the key sorts the query, so the structural
  `query` bag and a hand-built string agree.
- **Ordinary headers do not.** `X-Tenant`, `Authorization`, anything else — free. They need not appear
  on the target at all.
- **The body does not.** Identity is the request's address, not its payload, so the hand-over only has
  to agree on the verb and the URL. Sending a body the app would not have sent is your bug to avoid,
  not something the key will catch.
- **`Accept` does, but only when it is not the default.** Pinning the format explicitly is good practice
  — a server that can answer XML will, given the chance — and `Accept: application/json` is free here:
  it **folds to the base key**, so sending it and omitting it are one identity. That is why the example
  above sets the header and the target says nothing about it.

  A _different_ media type is a different identity, and then the target has to say so, or the app's
  call computes another key and quietly re-requests:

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

  On the target, `accept: '…'` as an option and an `Accept` header are equivalent — both reach the key.

A mismatch is never an error — the promise simply is not found and the request runs again, so the page
still works and the only symptom is the second call you were trying to avoid.

After draining, `__doubleMeh` **stays a small protocol marker**: exactly three functions remain
live — `dm.use(fn)`, `dm.fly(target)`, and `dm.arrived(target, response)` — so late deliveries still
land. It is deliberately **not** upgraded into the `io` object (a copied handle would diverge from
the live instance the moment `io` is reconfigured); an inline script that wants the API asks for it:

```js
__doubleMeh.use(io => io.inspect.request(injectAuth));
```

## Push the work to the server

The slot can cascade: fetch one endpoint, read the answer, fetch the next. That costs a full round
trip per hop before the application has started, and it puts branching logic in the one place that
can carry no dependencies. Move the work to the server instead.

Three forms, cheapest first.

**Precompute and deliver with the document.** Anything the server already knows can arrive as a
cookie, a query parameter, or a hash. The slot reads it with no round trip at all, which beats any
request it could have started.

**Answer with a bundle from any endpoint.** The unbundler keys on the response MIME type, not on the
endpoint, so an ordinary route can return a bundle. That turns a cascade into a server-side loop: a
purpose-built endpoint fetches A, derives B from it, collects whatever else the page needs, and
returns all of them as one bundle. The head script sends one request and knows nothing about the
ordering. Each part lands under its own URL, so the app's later `io.get` calls find them
individually. This is a custom bundler with a custom bundling mechanism, and it needs no generic
bundler behind it: a part needs a `url` to be adoptable, and an `id` only when some caller is already
waiting on it, so a cascade endpoint can leave ids out entirely.

**Use a generic bundler when the sources are independent.** With no ordering to exploit, hand over a
plain list and let the bundler fan out. Unbundling is a response inspector installed by default, so a
bundle handed over in the `<head>` is split into its parts, and every part nobody is waiting for yet
is seeded for a future request.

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

The server answers `application/vnd.double-meh.bundle+json` with `{v: 1, parts: [...]}`, each part
carrying `url`, `status`, `headers` and `body` (`encoding: "base64"` for binary). [double-meh-bundler](https://github.com/uhop/double-meh-bundler)
implements that side. The app's ordinary calls then resolve from the seeded parts:

```js
const me = await io.get('/api/me'); // served from the bundled part
```

One request leaves the page, three answers are waiting when the app comes up, and the head script
stays a list of URLs.

**Warm the shared cache when a service worker is present.** With
[double-meh-sw](https://github.com/uhop/double-meh-sw) installed, `io.bundle.writeThrough = true`
also writes each part into the `io-shared` Cache API bucket, which is that worker's shared cache
tier. The drain runs `setup` before `arrived`, so setting it from the `<head>` applies to the bundle
handed over in the same script:

```html
<script>
  const dm = (window.__doubleMeh ||= {});

  (dm.setup ||= []).push(io => (io.bundle.writeThrough = true));
  // ...then the `arrived` push from above
</script>
```

The prefetch then outlives the navigation that started it and is visible to every other tab, which a
page-local cache cannot do. See [sw](sw).

**Ask for the buffered `+json` form**, as above. The streamed `+jsonl` framing is read by the bundle send itself, never by the response inspector a hand-over passes through, so a streamed bundle pushed this way is not adopted.

**A part's `url` has to match the key the app will compute.** The identity rules above apply to parts
too, with the same quiet symptom: a part nobody matches is never found, and the app requests it
again. See [bundle](bundle) for the full protocol.

## Where it pays off

The code-forward hand-over and a bundle behind it are worth the most on dashboard-type pages: many
independent panels, each with its own endpoint, all of them needed before the page is useful. The
gain scales with the number of cold-start requests, and it arrives without touching the endpoints
themselves. Assembling a dashboard from endpoints that already exist and putting one bundled
prefetch in the `<head>` buys much of what a careful server-side redesign would, at a fraction of
the work, and it leaves that redesign available later if the page earns it.

## Beyond I/O: state before first paint

Starting requests is one job the slot does, not the whole of it. An inline `<head>` script is the
first code the page runs, which makes it the home for state housekeeping in general: clearing
browser storage so a refresh genuinely resets the client, bouncing a post-login return to its saved
destination, and marking the document with UI state read from the location.

That last one removes a class of visual flicker, and it needs neither `double-meh` nor any I/O.

Take a page whose panels are chosen by a query parameter or a hash. The HTML paints in whatever
default the stylesheet describes. The app loads, its module parses `document.location`, and the view
switches. The user watches the page rearrange itself. Nothing arrived late here except the state.

Marking the root element before the HTML is interpreted removes the intermediate paint:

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
in the `<head>` unless the stylesheet carrying them is already loaded or preloaded: a mark that lands
before its rules do still paints the default first.

The app's own module reads the mark back instead of deriving the state a second time, so the
precedence rule — URL, then stored preference, then viewport — stays in one place.

The same shape covers a theme read from storage, which is where most pages meet this problem first:

```html
<script>
  const theme = localStorage.getItem('theme');
  if (theme === 'light' || theme === 'dark') document.documentElement.dataset.theme = theme;
</script>
```

Two placement rules apply to everything in the slot, the request hand-over included:

- **Put the script before the first stylesheet link.** An inline classic script that follows a
  `<link rel="stylesheet">` waits for that stylesheet, which gives back the time the script exists
  to save.
- **Order the residents deliberately.** A post-login bounce goes ahead of a storage clear, so the
  saved destination is read before the clear could erase it.

## The `ready` event

Installation fires a one-time [event](events): `io.on('ready', () => …)`.

## See also

- [Code-forward snippets](Cookbook%3A-code-forward-snippets) — ready-to-paste pieces for the slot
- [track](services-track) · [cache](services-cache) · [bundle](bundle) · [sw](sw) · [events](events) · [Core API](Core-API)
