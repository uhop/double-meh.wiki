# Cookbook: Requests and responses

Inspectors are the hooks for cross-cutting concerns. `io.inspect.request(fn)` runs after a request is prepared but before it is dispatched; `io.inspect.response(fn)` runs after a response lands but before a bad status throws. Both run in registration order and can mutate in place or return a replacement.

## Rewrite requests

A request inspector receives the prepared `{url, method, headers, body, signal}` and the resolved `options`. `headers` is a live `Headers` object; `url` is a plain string. Mutating either sticks — no return needed.

```js
import io from 'double-meh';

io.inspect.request(request => {
  console.log(request.method, request.url); // trace every call
});
```

## Map virtual hosts to real base URLs

Give short, environment-independent tags to your services and expand them to real origins at request time. Callers never hardcode a host, and you swap prod/staging in one place.

```js
const bases = {
  '@api': 'https://api.example.com',
  '@auth': 'https://auth.example.com'
};

io.inspect.request(request => {
  const slash = request.url.indexOf('/');
  const tag = slash < 0 ? request.url : request.url.slice(0, slash);
  if (bases[tag]) request.url = bases[tag] + request.url.slice(tag.length);
});

await io.get('@api/users/1');   // -> https://api.example.com/users/1
await io.post('@auth/login', creds);
```

## Inject an Authorization header for matching hosts

Attach credentials per host, and only when the caller has not already set them. Register this **after** any URL-rewriting inspector so the URL is already absolute when it runs.

```js
const tokens = {
  'api.example.com': () => sessionStorage.getItem('api_token'),
  'auth.example.com': () => sessionStorage.getItem('auth_token')
};

io.inspect.request(request => {
  if (request.headers.has('authorization')) return;
  const getToken = tokens[new URL(request.url).host];
  const token = getToken && getToken();
  if (token) request.headers.set('Authorization', 'Bearer ' + token);
});
```

## Post-process every response

A response inspector receives the envelope and the request context. Use it to unwrap an envelope-in-an-envelope, normalize shapes, or record timing. Mutating `envelope.data` in place is enough.

```js
io.inspect.response(envelope => {
  const body = envelope.data;
  if (body && typeof body === 'object' && 'result' in body) {
    envelope.data = body.result; // unwrap {result: ...} into the bare payload
  }
});

io.inspect.response((envelope, ctx) => {
  for (const metric of envelope.serverTiming) {
    console.debug(ctx.key, metric.name, metric.dur);
  }
});
```

## Centralize error handling

Wrap the verbs once and classify failures in a single place. `io.BadStatus` means the server answered with a non-2xx (use `.status` / `.data`); a plain `io.FailedIO` that is *not* a `BadStatus` means the request never got an answer — offline, DNS, CORS, or a timeout (`io.TimedOut`).

```js
const request = async (fn) => {
  try {
    return await fn();
  } catch (error) {
    if (error instanceof io.BadStatus) {
      if (error.status === 401 || error.status === 403) {
        location.assign('/login'); // expired or missing credentials
      }
      throw error;
    }
    if (error instanceof io.FailedIO) {
      showOfflineBanner(); // no response — treat as offline
    }
    throw error;
  }
};

const user = await request(() => io.get('@api/users/1'));
```

## See also

- [Basics](Cookbook%3A-basics)
- [Caching](Cookbook%3A-caching)
- [Retries](Cookbook%3A-retries)
- [The fetch transport](transports-fetch)
