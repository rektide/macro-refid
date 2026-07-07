# macro-refid

> The **Macro-data Refinement** system for processing SOLID matter.
>
> Web components that *containerize* anything: each element establishes a path scope, tracks membership, and emits lifecycle events. Named for the macrodata-refinement department — we sort matter into containers, refine ids into URIs.

`macro-refid` is a monorepo of container elements built on the LDP / SOLID vocabulary and the [yee](https://github.com/rektide/yee) mixing architecture. The flagship mission is **containerize anything**: any resource on the page — an `<arrow-data>`, a `<moq-track>`, a plain `<article>` — should be able to live inside a `macro-refid` container, pick up a URI, and participate in the broader ecosystem.

## What a container does

Three roles in one element:

1. **Establishes a path scope.** A `root=` attribute defines a base URI. Descendant `itemid="./slug"` attributes resolve against it. Nested containers re-scope (lexical scope for resource identity — see [`doc/scoping.md`](doc/scoping.md)).
2. **Tracks membership.** Children aren't just structurally contained — they're *members*. Adding/removing a child (or a child's `itemid`) emits `member-added` / `member-removed` events with the membership triple.
3. **Bridges to LDP / SOLID.** Eventually. In v1 the containers are **DOM-only** — no service worker, no HTTP. The SW-backed container that POSTs/PATCHes against a real LDP pod is its own epic; see [`doc/flightcomp-relationship.md`](doc/flightcomp-relationship.md).

## Container set

LDP's three, plus Solid extensions, plus two `macro-refid`-flavored inventions.

| Element | Source | What it does |
|---|---|---|
| `<mref-basic>` | [LDP](https://www.w3.org/TR/ldp/) `BasicContainer` | Containment only. Children are members; no extra triples. |
| `<mref-direct>` | [LDP](https://www.w3.org/TR/ldp/) `DirectContainer` | Adds membership triples to a `membership-resource` (default: self) using `membership-predicate`. |
| `<mref-indirect>` | [LDP](https://www.w3.org/TR/ldp/) `IndirectContainer` | Membership subject derived from each member's content via `inserted-content-relation`. |
| `<mref-type-index>` | [SOLID TypeIndex](https://solid.github.io/type-index-spec/) | Registry of (type → instance) registrations; public or private. |
| `<mref-acl>` | SOLID WAC / ACP | Authorization entries as children. |
| `<mref-refining>` | ours | Applies a refinement pipeline to members — sort-into-bins, transform, classify. The MDR department, played straight. |
| `<mref-mix>` | ours | Children are [`<yee-mix>`](https://github.com/rektide/yee)es; the container's root is the implicit `mix=` scope. |

## Positioning vs flightcomp

[`flightcomp`](https://github.com/rektide/flightcomp) builds Apache Arrow / Flight web components and a service worker that exposes them as HTTP-addressable entities via LDP `BasicContainer`s. The container story there is *embedded in the SW* — it isn't reusable, and it conflates "this is an LDP container" with "this is how arrow-data elements get URLs."

`macro-refid` **extracts the container concept** and makes it primary, then ships it as standalone DOM elements. The plan is that flightcomp eventually rebases its entity identity layer atop `macro-refid` — arrow-data becomes a member of a `macro-refid` container rather than rolling its own. See [`doc/flightcomp-relationship.md`](doc/flightcomp-relationship.md).

## Relationship to yee

`macro-refid` core **does not depend on yee at runtime**. Every container is a plain autonomous custom element emitting DOM events. A separate adapter package (`@macro-refid/yee-adapter`) implements yee's upcoming `TargetSource` interface for each container, so yee-mix can be pointed at a container directly and appliers react to member lifecycle.

yee is the **primary but not exclusive** consumer. The flagship mission is universal containerization, and that has to work without yee. One demo component will ship without the adapter for contrast. Full discussion in [`doc/yee-futures.md`](doc/yee-futures.md).

## The pattern this exposes

Across [`yee`](https://github.com/rektide/yee), [`command-auto-yee`](https://github.com/rektide/command-auto-yee), [`cast-yee`](https://github.com/rektide/cast-yee), [`moqy`](https://github.com/rektide/moqy), and now `macro-refid`, the same abstraction keeps recurring: **a target source** — something that emits and withdraws typed targets over time, with each target carrying identity, type, and lifecycle. `macro-refid` containers, `moqy` catalogs, and even command-auto pairings are all instances. The cross-project writeup is in [`doc/target-source.md`](doc/target-source.md).

## Monorepo layout

One package per container. Core packages are pure CEs; the adapter is the only yee-aware package.

```
packages/
  basic/             <mref-basic>        LDP BasicContainer
  direct/            <mref-direct>       LDP DirectContainer
  indirect/          <mref-indirect>     LDP IndirectContainer
  type-index/        <mref-type-index>   SOLID TypeIndex
  acl/               <mref-acl>          SOLID authorization
  refining/          <mref-refining>     RefiningContainer (ours)
  mix/               <mref-mix>          MixContainer (ours, yee-aware)
  yee-adapter/       TargetSource adapter for every container above
  demo-vanilla/      path-A demo: containers without yee
  demo-yee/          path-C demo: containers driving yee-mix
```

Package managers, build tooling, and a `pnpm-workspace.yaml` land in the first implementation ticket, not in the baseline.

## Status

Baseline. Architecture and design docs only — no element implementations yet. Work tracks under beads prefix `mref`.

## License

MIT
