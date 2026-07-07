# Relationship to flightcomp

[`flightcomp`](https://github.com/rektide/flightcomp) is where this all germinated. `macro-refid` is, in part, **extracting the container concept** from flightcomp and re-implementing it as standalone, yee-aware, DOM-primary elements. This doc is honest about the relationship so we don't pretend to be doing something fundamentally different — we're factoring.

## What flightcomp does today

Per its README, flightcomp is a pnpm + cargo monorepo for Apache Arrow / Arrow Flight web components. The pieces relevant to us:

- **A service worker** owns an HTTP namespace (`/-/`) and routes requests for elements' resources to the elements that back them.
- **LDP `BasicContainer`s** at the HTTP layer — `POST`-to-create with `Slug`, containment triples, `Link: <...ldp#BasicContainer>; rel="type"`. Solid-compatible.
- **`DirectContainer` flagged as "a later graduation"** — the next step flightcomp already knows it needs.
- **Microdata `itemid`** as the universal identity. Relative `itemid` resolves against the document base *into* the SW's namespace. "One URI, three faces: microdata subject, HTTP resource, Flight descriptor path."
- **Webfinger** in the SW for any hosted entity.
- **A service document at the root** enumerating workspaces/collections, doubling as `ListFlights`.

The Arrow/Flight/RPC parts are flightcomp's real specialty. The container/entity/identity parts are doing too much and are not flightcomp-specific — they're generic SOLID-pod infrastructure that any element library should be able to reuse.

## What macro-refid extracts

The container concept, lifted from the SW layer into the DOM layer:

| flightcomp (SW-side) | macro-refid (DOM-side) |
|---|---|
| LDP BasicContainer at HTTP | `<mref-basic>` element |
| DirectContainer "later graduation" | `<mref-direct>` element (in scope from day one) |
| IndirectContainer (not implemented) | `<mref-indirect>` element |
| Implicit membership via SW state | Explicit `member-added` / `member-removed` events |
| Microdata `itemid` resolution into `/-/` | `itemid="./x"` resolution against container `root=` |
| Webfinger in the SW | (later) Webfinger as a yee source / standalone element |
| Service document / AtomPub workspaces | (later) `<mref-basic>` aggregating workspaces |

The DOM side is **primary**. The SW side becomes a projection of it — eventually.

## The rebase narrative

After `macro-refid` has its own SW-backed container (the `mref-sw-bridge` epic), flightcomp **rebases its entity/identity layer** atop `macro-refid`:

- `<arrow-data>` stops owning its identity story. It becomes a member of an `<mref-basic>` rather than rolling its own SW-side URL.
- flightcomp's SW container code is **deleted** — replaced by `macro-refid`'s.
- flightcomp's Webfinger, Slug handling, containment triples — all delegated to `macro-refid`.
- flightcomp keeps: the Arrow / Flight / RPC work, the transport bindings (gRPC, Connect, MessagePort, HTTP, WebTransport, MoQ), the stores (Blob / HTTP / Flight), the WebCodecs / view layer.
- Essentially, **flightcomp becomes "arrow atop macro-refid"** rather than "arrow plus a half-finished SW."

This is a *graduation*, not a replacement. flightcomp's SW container was a prototype; macro-refid is the production version.

## What stays in flightcomp after rebase

- All Arrow data plane (`<arrow-data>`, Body mixin, batches, schema, IPC framing).
- All Flight RPC surface (`<flight-client>`, `FlightHandle`).
- All transport bindings.
- The SW's *Flight-over-HTTP* binding (Flight's specific HTTP mapping — distinct from generic LDP HTTP).
- OTel-in-arrow work.

What leaves flightcomp:

- SW's LDP container implementation.
- SW's microdata `itemid` → URL resolution (replaced by `macro-refid` scope).
- SW's Webfinger (or kept as a thin Flight-specific layer atop `macro-refid`).
- SW's "service document / AtomPub workspaces" (replaced by `macro-refid` containers).

The split is clean. flightcomp gets to be smaller and more focused; `macro-refid` becomes the canonical SOLID-on-the-web library.

## Why not just put it in flightcomp?

Three reasons:

1. **Reusability.** `moqy`, `command-auto-yee`, `cast-yee`, and any future sibling want the same container substrate. Embedding it in flightcomp would force them all to depend on flightcomp, which is wrong — flightcomp is arrow-specific.
2. **Scope discipline.** flightcomp is already large (Arrow + Flight + SW + bindings + view). Adding LDP/SOLID semantics as a first-class concern would bloat it further. Factoring out keeps both projects focused.
3. **Pacing.** flightcomp's container work is gated on arrow milestones. `macro-refid` can ship containers without waiting for any of that.

## Cross-refs in the beads graph

- `mref-sw-bridge` epic depends on the core container epics (`mref-ldp`, `mref-solid`).
- A flightcomp-side epic ("rebase arrow entity layer atop macro-refid") lives in flightcomp's beads, not here. We don't control it; we expose what it needs.
- The `mref-target-source` pattern writeup cites flightcomp's sw-registry as one of the places the pattern was implicitly already at work.

## What we are not claiming

We're not claiming to replace SOLID pod servers, or to implement the full SOLID spec. We're building **DOM-side containers that speak LDP vocabulary**, with a path to bridging those to a real pod. flightcomp was a glimpse of how this looks when bolted onto a domain-specific element library; `macro-refid` is the same idea, abstracted out and made primary.
