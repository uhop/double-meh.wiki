# Cookbook: Code-forward snippets

A code-forward script runs before anything has loaded, so it can import nothing. These pieces are
written to be **cut, pasted and edited in place**, never installed. See
[code-forward](Concepts%3A-code-forward) for what the slot is and when to reach for it.

## Why these are pasted and never packaged

The slot's defining constraint is that nothing has loaded yet: no modules, no library, no applied
CSS. A helper module would have to be fetched and evaluated before the snippet could run, spending
exactly the time the slot exists to save. A collection of small self-contained pieces is therefore
the correct form, and packaging it would destroy the property it exists for.

Three consequences. Each snippet stands alone, referring to another only when that one is pasted
too. Each survives a hostile page, because storage can throw, a cookie can be malformed and a
parameter can be absent — and a snippet that throws takes the rest of the slot with it, including
the prefetch that was supposed to follow. And each declares as little as possible, because classic
scripts share one global scope:

| in an inline script           | lands on `window`? | survives being pasted twice?                                  |
| ----------------------------- | ------------------ | ------------------------------------------------------------- |
| `var dm = …`                  | yes                | yes                                                           |
| `const dm = …` at top level   | no                 | no — `SyntaxError: Identifier 'dm' has already been declared` |
| `const dm = …` inside `{ … }` | no                 | yes                                                           |
| no declaration at all         | no                 | yes                                                           |

`var` dodges the redeclaration error by putting the name on `window`. A top-level `const` keeps
`window` clean and brings the error back, raised at parse time, which kills the whole block before a
line of it runs. A `{ … }` block gets both properties at once: nothing escapes, and the next pasted
block may declare the same names. A `var` inside a block still leaks, so the brace helps `const` and `let` only. Nothing on this page uses `var`; the row is there to explain why it looks tempting. Anything that genuinely has to be global is written onto `window` by name, the way the hand-over does.

Helpers meant for reuse are the exception. Paste those at top level once, or put them in the same
block as the code that uses them.

## The hand-over, declaring nothing

```js
((window.__doubleMeh ||= {}).arrived ||= []).push(['/api/me', fetch('/api/me')]);
```

Safe to paste as many times as there are requests worth starting. The same shape queues setup:

```js
((window.__doubleMeh ||= {}).setup ||= []).push(io => (io.bundle.writeThrough = true));
```

## Reading the location

```js
const params = new URLSearchParams(location.search);
const view = params.get('view'); // null when absent
const tags = params.getAll('tag'); // every value of a repeated key
const all = Object.fromEntries(params); // last value wins for a repeated key
```

A hash carrying parameters reads the same way, without the leading `#`:

```js
const hashParams = new URLSearchParams(location.hash.slice(1)); // '#view=edit&tag=a'
```

A hash that is a plain fragment rather than a query is a string, `location.hash.slice(1)`. Read one
through `URLSearchParams` and you get a key whose value is `''`, easy to mistake for a real value.

## Building a URL from a base and a bag

Identity is method plus the built URL, so a hand-over lands only when the head script produces the
same URL the application will: arrays become repeated keys, nullish values are dropped, a relative
base resolves against the page.

```js
const makeUrl = (base, params = {}) => {
  const url = new URL(base, location.href);
  for (const [key, value] of Object.entries(params)) {
    if (value == null) continue;
    url.searchParams.delete(key);
    [].concat(value).forEach(item => url.searchParams.append(key, item));
  }
  return url.href;
};

// makeUrl('/api/dashboard', {view: 'summary', tags: ['billing', 'ops'], cursor: null})
//   -> 'https://host/api/dashboard?view=summary&tags=billing&tags=ops'
```

## Cookies

`document.cookie` is one string, and nothing parses it for you:

```js
const dec = s => {
  try {
    return decodeURIComponent(s);
  } catch {
    return s;
  }
};
const cookies = Object.fromEntries(
  document.cookie.split('; ').flatMap(pair => {
    const eq = pair.indexOf('=');
    return eq < 0 ? [] : [[dec(pair.slice(0, eq)), dec(pair.slice(eq + 1))]];
  })
);
```

An empty `document.cookie` yields `{}`, a value containing `=` survives intact, and a malformed
percent-escape returns the raw text instead of throwing.

## Storage that cannot throw

Web Storage throws rather than returning `null` in a browser configured against it, and Safari's
private mode has thrown on write with the API present:

```js
const read = (store, key) => {
  try {
    return store.getItem(key);
  } catch {
    return null;
  }
};
const write = (store, key, value) => {
  try {
    store.setItem(key, value);
    return true;
  } catch {
    return false;
  }
};
```

Clearing at page init is the simplest client-cache reset there is, but clear only your own keys:
`store.clear()` wipes the whole origin, the application's auth token included. `Array.from`
snapshots the keys, so nothing shifts under the removal loop.

```js
const clearPrefixed = (store, prefix) => {
  try {
    const doomed = Array.from({length: store.length}, (_, i) => store.key(i)).filter(key =>
      key?.startsWith(prefix)
    );
    doomed.forEach(key => store.removeItem(key));
    return doomed.length;
  } catch {
    return 0;
  }
};
```

## Dates

```js
const isFresh = (stamp, maxAgeMs) => Date.now() - Number(stamp) < maxAgeMs;
const localDay = (d = new Date()) => d.toLocaleDateString('en-CA'); // '2026-09-19', local
const timeZone = Intl.DateTimeFormat().resolvedOptions().timeZone; // 'America/Chicago'
```

`isFresh` needs no guard on the input: anything unparseable becomes `NaN`, and every comparison
against `NaN` is already `false`. `localDay` is local by construction, where the reflex
`toISOString().slice(0, 10)` reports the UTC day and is wrong for part of every day across most of
the world.

## A worked slot

Order inside the slot is load-bearing. The post-login bounce reads what the cache clear would erase,
so it goes first, and nothing paints on that path.

```html
<script>
  {
    // paste read and clearPrefixed above this, or inside the braces
    const back = read(sessionStorage, 'app.returnTo');
    if (back && location.pathname === '/') {
      sessionStorage.removeItem('app.returnTo'); // 1. read before anything can clear it
      location.replace(back);
    } else {
      clearPrefixed(sessionStorage, 'app.cache.'); // 2. a refresh resets the client cache
      document.documentElement.dataset.view = // 3. mark before the first paint
        new URLSearchParams(location.search).get('view') || 'split';
      ((window.__doubleMeh ||= {}).arrived ||= []).push(['/api/me', fetch('/api/me')]); // 4. network
    }
  }
</script>
```

**The queue form is head-only.** Once the library has drained, `arrived` is a function rather than an
array, so pushing to it raises `TypeError: dm.arrived.push is not a function`. A block that runs
after the module has loaded calls `__doubleMeh.arrived(target, response)` instead; see
[code-forward](Concepts%3A-code-forward) for the three functions that stay live.

Put the `<style>` that reads `data-view` in the same `<head>`; see
[code-forward](Concepts%3A-code-forward) for the rules and for why the script belongs before the
first stylesheet link.

## See also

- [code-forward](Concepts%3A-code-forward) · [bundle](bundle) · [caching](Cookbook%3A-caching) ·
  [deduping & prefetch](Cookbook%3A-deduping-and-prefetch)
