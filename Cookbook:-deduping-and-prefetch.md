# Cookbook: Deduping and prefetch

The `io.track` service collapses concurrent identical GETs into a single in-flight request and lets you register interest in a URL before anyone fetches it. It is attached and active by default — no configuration needed for the common case.

## Dedupe concurrent GETs

Fire the same GET from several places at once and only one network request goes out; every caller shares the one decoded envelope. This is automatic for GETs.

```js
import io from 'double-meh';

const [a, b, c] = await Promise.all([
  io.get('https://api.example.com/me'),
  io.get('https://api.example.com/me'),
  io.get('https://api.example.com/me')
]);
// one request; a, b, and c are the same data
```

Keys are canonicalized, so query order does not matter — `?a=1&b=2` and `?b=2&a=1` dedupe together.

## Control what gets deduped

By default only GETs are tracked. Force tracking for another verb with `track: true`, or opt a specific GET out with `track: false`. Streaming requests (`stream: true`) are never deduped.

```js
await io.post('https://api.example.com/search', body, {track: true});  // dedupe this POST
await io.get('https://api.example.com/now', null, {track: false});     // always hit the network
```

## Register interest without firing a request

`wait: true` returns a promise that resolves when a *real* request for the same URL lands later — but never issues a request itself. Use it to subscribe to data that another part of the app is about to fetch.

```js
const waiter = io.get({url: 'https://api.example.com/profile', wait: true});
// nothing has been sent yet...

const real = io.get('https://api.example.com/profile'); // this one actually fires
const [subscribed, fetched] = await Promise.all([waiter, real]);
// both resolve with the same landed data
```

## Prefetch by adopting an external response

`io.adopt(url, response)` fulfills the tracked entry for a URL from a `Response` (or a promise of one) you already have — a server-rendered payload, a push message, a preload. A later `io.get` of that URL resolves from the adopted response instead of hitting the network.

```js
// e.g. a payload the page was bootstrapped with
io.adopt('https://api.example.com/me', new Response(
  JSON.stringify(window.__ME__),
  {headers: {'content-type': 'application/json'}}
));

const me = await io.get('https://api.example.com/me'); // resolves from the adopted response
```

If the cache is active and the request is a cacheable GET, `adopt` also populates the cache, so the prefetched body survives past the in-flight window.

## See also

- [Basics](Cookbook%3A-basics)
- [Caching](Cookbook%3A-caching)
- [Retries](Cookbook%3A-retries)
- [Requests & responses](Cookbook%3A-requests-and-responses)
