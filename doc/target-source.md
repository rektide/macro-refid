# The target-source pattern

A concept that has surfaced across `yee`, `command-auto-yee`, `cast-yee`, `moqy`, and now `macro-refid`. This doc extracts it so we can name it, design around it, and stop re-deriving it in each repo.

## Definition

A **target source** is anything that emits and withdraws **typed targets** over time. Each target carries:

- **identity** — a URI (today: microdata `itemid`; possibly `rdf:about` or other vocabularies later)
- **type** — one or more class memberships (microdata `itemtype`; `rdf:type`)
- **lifecycle** — `added` / `removed` / `changed`
- **optionally** — a payload (data, peer references, derived state)

The shape, loosely:

```ts
interface Target {
  id: string                 // absolute URI
  types: string[]            // class URIs
  element?: Element          // the DOM node, when the target *is* an element
  data?: unknown             // payload, when the target is non-DOM
}

type TargetEvent =
  | { type: 'added', target: Target }
  | { type: 'removed', target: Target }
  | { type: 'changed', target: Target, delta?: unknown }

interface TargetSource {
  snapshot(): Target[]
  subscribe(listener: (event: TargetEvent) => void): () => void
  // or async-iterable form, for backpressure-aware consumers
  events(): AsyncIterable<TargetEvent>
}
```

The interface is deliberately DOM-agnostic. A target can be an element, but it can also be a row in a remote catalog, a SOLID resource, a synthetic pairing of two elements (command-auto), or anything else that wants to participate in apply/unapply semantics.

## Where it's already showing up

| Repo | Element | What it emits |
|---|---|---|
| `yee` | `<yee-mix>` | targets matching a CSS query — DOM-only, polled via `<yee-query>` |
| `command-auto-yee` | synthesized per-pair mixes | pairings of `(commander, commandable)` — bipartite, relational |
| `cast-yee` | (an applier, not a source, but adjacent) | a single target with stateful apply/unapply |
| `moqy` | `<moq-catalog>` | renditions from a live MSF merge-patch stream |
| `moqy` | `<moq-repo>` | tracks announced by a relay's `SUBSCRIBE_NAMESPACE` |
| `moqy` | `<moq-subscribe>` | objects/groups as they arrive (a higher-rate source) |
| `macro-refid` | `<mref-basic>`, `<mref-direct>`, `<mref-indirect>` | members with LDP membership triples |

The pattern is now repeated enough that yee should formalize it.

## Why this is the right cut

Today yee's `<yee-mix>` has two jobs bundled together:

1. **Find targets** — via `<yee-query>` against the DOM, using CSS selectors or microdata `itemtype`.
2. **Apply appliers** to each target, tracking `MixRecord`s for apply/unapply.

(1) is the target source. (2) is the consumer. They're coupled because (1) only knows about the DOM.

Splitting them lets `yee-mix` consume *any* target source — a `macro-refid` container, a `moqy` catalog, a custom source backed by Webfinger or a SOLID TypeIndex — without `<yee-mix>` knowing anything about where the targets come from.

## What yee v2 should grow

The `mix=` attribute (CSS selector) is the **DOM form** of a more general `source=` form:

```html
<!-- DOM form (today) -->
<yee-mix mix="[itemtype~='mref-basic'] > *">
  <yee-listen ...></yee-listen>
</yee-mix>

<!-- source form (proposed) -->
<yee-mix source="#myContainer">
  <yee-listen ...></yee-listen>
</yee-mix>
```

`source=` references any element that implements `TargetSource`. `<mref-basic>` implements it. So does `<moq-catalog>`. So does a future `<yee-source>` that wraps arbitrary external sources (a WebSocket, a fetch+poll, a Webfinger lookup).

The DOM form is preserved as sugar for `<yee-source src="dom" selector="...">`.

## What this buys us across the family

- **`yee` v2**: consumer/source split; `mix=` and `source=` unified; applier protocol unchanged.
- **`command-auto-yee`**: stops needing synthesized per-pair mixes. A `command-auto` element *is* a target source that emits (commander, commandable) pairs as targets with a `peer` slot.
- **`cast-yee`**: lifecycle pressure still real (teardown phase), but the cast connection itself can be modeled as a single-target source — useful when one connection serves many viewers.
- **`moqy`**: catalogs, repos, and subscriptions all become yee target sources natively, no adapter layer.
- **`macro-refid`**: containers ARE target sources. yee integration is *the same shape* as for moqy. The moqy-yee epic and the macro-refid yee-adapter package become near-duplicates of each other; both should be implemented against the same v2 interface.

## What's still open

- **Backpressure.** Async-iterable form lets consumers pace producers; callback form doesn't. yee probably needs both.
- **Target identity stability.** A target re-emitted with a different `id` — is it `removed`+`added` or `changed`? SOLID containers handle this with membership triple diffs; command-auto has the same problem with re-pairings.
- **Payloads vs DOM.** A target from a `moq-catalog` carries data (codec, rendition fields); a target from an `mref-basic` is a DOM element. The interface has to accommodate both without forcing consumers to special-case.
- **Order.** LDP membership is a set; command-auto pairings want a graph. The source interface is set-shaped today; graph sources probably need their own extension.

These are yee's problems to solve, but `macro-refid` and `moqy` are the two test cases that will force the answers.
