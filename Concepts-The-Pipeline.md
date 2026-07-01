# Concepts: the pipeline & extensibility

Every request flows through one pipeline. Knowing the order is how you know _where_ to hook in — the
whole point of the library is to make that setup cheap so calls stay trivial.

## The request lifecycle

1. **Normalize** — merge `url` / `data` / `options` into one options object.
2. **Prepare** — build the URL ([keys & URLs](Keys-and-URLs)), headers, and body (`encodeBody`).
3. **Request inspectors** — `io.inspect.request(fn)` may rewrite the prepared request.
4. **Key** — the canonical request key (`io.makeKey`) for dedup / cache lookups.
5. **Services onion** — each attached service (by priority) may short-circuit (cache hit, mock,
   in-flight track) or pass through, wrapping the transport.
6. **Transport** — `fetch` by default ([fetch transport](Transports-Fetch)).
7. **Decode** — parse the body by content-type, or hand back the raw stream for `{stream: true}`.
8. **Envelope** — build the [response envelope](Concepts-Response-Envelope); run **response
   inspectors** (`io.inspect.response(fn)`); throw `BadStatus` on a non-2xx (unless
   `ignoreBadStatus`).

## The seams

Everything extensible threads through this one flow:

| Seam | Register with | Runs at |
| --- | --- | --- |
| Request inspector | `io.inspect.request(fn)` | 3 — rewrite the outgoing request |
| Response inspector | `io.inspect.response(fn)` | 8 — post-process / replace the envelope |
| Data processor | `io.registerData(p)` | 2 — encode a request body by type |
| MIME processor | `io.registerMime(p)` | 7 — decode a response by content-type |
| Service | `io.attach(service)` / `io.detach(name)` | 5 — short-circuit or wrap the transport |
| Transport | `io.registerTransport(name, fn)` | 6 — swap the network layer |

Services carry a `priority` (lower runs outermost) and a per-request `optIn` flag, so
[cache](Services-Cache), [track](Services-Track), [retry](Services-Retry), and
[mock](Services-Mock) compose as one onion.

## See also

- [Core API](Core-API) · [cache](Services-Cache) · [fetch transport](Transports-Fetch) · [Return model](Concepts-Return-Model)
