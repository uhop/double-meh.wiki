# code‐forward

Code-forward lets a page **fire requests and apply config before `double-meh` (or your app) has
finished loading**, then adopts the results seamlessly — the network never waits on
script-download → parse → execute. It is driven by a single global, `globalThis.__doubleMeh`.

```js
import io from 'double-meh'; // installs code-forward automatically
```

## Pre-load: the command queue

Before the library loads, `__doubleMeh` is a plain command queue. An inline `<head>` script pushes to
three arrays:

```html
<script>
  window.__doubleMeh = window.__doubleMeh || {};
  var dm = window.__doubleMeh;

  // 1. Fire the request NOW and hand the promise over to be adopted:
  (dm.arrived = dm.arrived || []).push(['/api/me', fetch('/api/me')]);

  // 2. Register interest in an in-flight key (dedupe a request made elsewhere):
  (dm.inFlight = dm.inFlight || []).push('/api/config');

  // 3. Queue setup to run once io is live:
  (dm.setup = dm.setup || []).push(function (io) {
    io.inspect.request(injectAuth);
  });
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
any headers it likes. Only the *identity* has to line up: a target is keyed by **method + the built URL
(query included) + a non-default `Accept`**, and nothing else. A `PUT` dashboard read with query
parameters, a pinned format, and a custom header:

```html
<script>
  window.__doubleMeh = window.__doubleMeh || {};
  var dm = window.__doubleMeh;

  var qs = new URLSearchParams({view: 'summary', range: '30d'});
  qs.append('tags', 'billing');
  qs.append('tags', 'ops');

  var url = '/api/dashboard?' + qs;

  (dm.arrived = dm.arrived || []).push([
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

  A *different* media type is a different identity, and then the target has to say so, or the app's
  call computes another key and quietly re-requests:

  ```js
  (dm.arrived = dm.arrived || []).push([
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

## The `ready` event

Installation fires a one-time [event](events): `io.on('ready', () => …)`.

## See also

- [track](services-track) · [cache](services-cache) · [events](events) · [Core API](Core-API)
