# Activity

`io.activity` counts the requests in flight and the writes that have not finished. Use it to show a spinner while a page waits, and to warn a person who leaves while a write runs. The main entry does not install it, so install it yourself.

> Version 1.3.2 and earlier don't have this module.

```js
import io from 'double-meh';
import {installActivity} from 'double-meh/services/activity.js';

installActivity(io);

const warn = event => event.preventDefault();

io.activity.watch(({pending, writes}) => {
  document.documentElement.toggleAttribute('data-io', pending > 0);
  if (writes > 0) addEventListener('beforeunload', warn);
  else removeEventListener('beforeunload', warn);
});
```

A style sheet shows the spinner while `<html>` has the `data-io` attribute. The `beforeunload` listener is there only while a write runs, because a standing one can keep the page out of the back-forward cache.

## Watch the counts

`io.activity.watch(fn)` calls `fn` at once with the counts, then again at each change. It returns a function that stops it.

- `pending` is the number of requests in flight.
- `writes` is the number of writes that have not finished.

```js
const stop = io.activity.watch(({pending, writes}) => console.log(pending, writes)); // 0 0
await io.post('https://example.com/things', {name: 'a'}); // 1 1, then 0 0
stop();
```

A call counts once, from its `'request'` [event](events) to its `'success'` or `'failure'`:

- [Retries](services-retry) add nothing, and a call stays in flight during the wait between its attempts.
- Identical GETs that share one run through [track](services-track) count as one.
- A [cache](services-cache) hit counts for the short time that its run takes.
- A streamed response counts until its headers arrive. Reading its body is up to you.
- A call already under way when you install the service is left out.

## Tell a write from a read

By default a write is any method but `GET`, `HEAD`, `OPTIONS`, and `QUERY`. The request that carries a [bundle](bundle) counts as a read, because a bundle holds only reads.

If your server takes a `POST` that only reads, pass `isWrite`. It receives the prepared request once per call, and it replaces the default rule.

```js
const reads = new Set(['GET', 'HEAD', 'OPTIONS', 'QUERY']);

installActivity(io, {
  isWrite: ({method, url}) => !reads.has(method) && new URL(url).pathname !== '/search'
});
```

If the page also bundles requests, return `false` for the bundler's URL.

## Hold a request between sends

A [service](Concepts%3A-the-pipeline) of your own can wait before it sends a request again, for example when the server limits the rate. During that wait the request is out of flight, and a write is still unfinished. Tell the counter with the `ctx` that the service receives:

```js
io.attach({
  name: 'rate-limit',
  priority: 60,
  async handle(request, ctx, next) {
    let response = await next();
    while (response.status === 429) {
      const seconds = Number(response.headers.get('retry-after')) || 1;
      io.activity.hold(ctx);
      await new Promise(resolve => setTimeout(resolve, seconds * 1000));
      io.activity.resume(ctx);
      response = await next();
    }
    return response;
  }
});
```

- `io.activity.hold(ctx)` takes the call out of `pending`. A held write stays in `writes`.
- `io.activity.resume(ctx)` puts it back.
- `io.activity.end(ctx)` lets go of the call before it settles, for example when the page leaves for a sign-in page and must not ask about it.

After a call ends, these functions ignore it. A call that is aborted while it is held ends at the abort, and its resend is left out.

## Count what a head script hands over

A response adopted through [code-forward](Concepts%3A-code-forward) counts from its adoption. The main entry adopts what a head script queued as it loads, before your own modules run. To count those requests, install the service from a `setup` callback:

```js
((window.__doubleMeh ||= {}).setup ||= []).push(async io => {
  const {installActivity} = await import('double-meh/services/activity.js');
  installActivity(io);
});
```

With a bare pipeline from `createIO()`, call `installActivity(io)` before `installCodeForward(io)`.

## See also

- [Events](events)
- [Retry](services-retry)
- [Track](services-track)
- [Bundle](bundle)
- [The pipeline](Concepts%3A-the-pipeline)
