# Container nesting and scope

Stage setting, not a final spec. The goal is to articulate the questions and project a plausible default, leaving the harder corners open for v2.

## Why scope matters

LDP containers are hierarchical — `/a/b/c` is contained by `/a/b` is contained by `/a`. Membership follows containment via `ldp:contains`. That's the easy case.

But `macro-refid` containers live in the **DOM**, not the filesystem, and DOM composition is more flexible than path composition. So we have to decide: when a container is nested inside another container, what happens to:

- **URI resolution?** Does `itemid="./x"` on a grandchild resolve against the inner container's root, the outer container's root, or both?
- **Membership?** Is a grandchild a member of the inner container only, or of both?
- **Typing?** Does an `itemtype` on the outer container propagate to members of the inner?
- **Transclusion?** If the same element appears in two containers (via slot, template stamp, or move), does it have one URI or two?

These are the questions. The answers should be consistent with LDP/SOLID semantics but shaped by what's ergonomic in the DOM.

## Proposed default: lexical scope with explicit isolation

The closest familiar model is **lexical scope** in programming languages, or CSS scope with `@scope`. Defaults:

1. **The nearest enclosing container wins for URI resolution.** `itemid="./x"` on a member resolves against the root of the closest ancestor `<mref-*>`. This mirrors how a local variable shadows an outer one.
2. **Membership is local to the defining container.** A member of `<mref-basic>` is a member of *that* container only. It's not implicitly a member of an outer container just because the DOM nests.
3. **`itemtype` does not propagate** by default. Types are explicit. If you want the outer's type on a member, you write it on the member.
4. **Isolation via attribute.** A container can opt out of inheriting context with `isolate`. An isolated container establishes a fresh root; descendants don't see outer containers' `root` or types.

```html
<mref-basic root="/users/mark/">
  <article itemid="./profile">           <!-- /users/mark/profile -->
    <mref-basic root="notes/" isolate>
      <article itemid="./day-1">         <!-- /users/mark/profile/notes/day-1 -->
                                    <!-- (no inherited types from outer) -->
      </article>
    </mref-basic>
  </article>
</mref-basic>
```

This is intuitive, matches LDP containment semantics, and gives an escape hatch when needed.

## Composed membership — the DirectContainer case

LDP `DirectContainer` lets a container add membership triples to a *different* resource (the `membership-resource`). This is "composed" or "projected" membership — the member belongs to container A, but a triple `A ldp:member X` is written to resource B.

In DOM terms, a `<mref-direct>` with `membership-resource="#other"` means: when a child is added, an event fires *both* from the `<mref-direct>` (member-added) and from the referenced `#other` element (membership-triple-added). The other element doesn't have to be a container.

This is the LDP feature that earns its complexity — it lets you build derived views, type indexes, projection registries. For our v1 we should expose it faithfully, even if the demos are sparse.

## Indirect containers and derived identity

LDP `IndirectContainer` derives the membership subject from each member's *content* via `inserted-content-relation`. In RDF terms, member X has a `foaf:primaryTopic` of Y, and the container records `ldp:member Y`.

In DOM terms, this means: read an `itemprop` (or similar) on the child to find its "real" identity, and use *that* URI in the membership triple. This is the right tool when members are *about* something else — a member record about a person, an annotation about a document, a rendition description about a track.

Open question: does macro-refid need to support both `itemprop` and arbitrary selector-based content extraction? LDP gives the relation by URI; DOM gives us more options. v1 should support `itemprop` (microdata-native) and defer selector-based extraction.

## Transclusion — the unsolved one

If the same element is moved between containers (or appears in two via `<slot>` in different scopes), what is its URI?

- **One URI per (element, container) pair** — the element gets a new identity in each container. Cleanest but means the same DOM node has multiple identities depending on context.
- **One URI per element** — the element carries its identity; containers just list it. Matches LDP resource identity but means a relative `itemid` is resolved once, at insertion.
- **Per-scope resolution** — the URI is computed lazily based on the current enclosing container.

We don't need to pick in v1. The default of "nearest enclosing container" is path-of-least-resistance for the common case (each element lives in exactly one container). Transclusion can be revisited when an actual use case forces it. (Most likely candidate: SOLID TypeIndex rendering, where the same resource is referenced from multiple indexes.)

## What lands in v1 vs later

| Question | v1 default | Defer |
|---|---|---|
| URI resolution | nearest enclosing container | — |
| Membership | local to defining container | — |
| Type propagation | no propagation | explicit opt-in via attribute |
| Isolation | `isolate` attribute | — |
| Composed membership (DirectContainer) | yes, via `membership-resource` | — |
| Derived identity (IndirectContainer) | yes, via `itemprop` | selector-based extraction |
| Transclusion / multi-membership | undefined (one-container-per-element assumption) | revisit when forced |
| Cross-document scope | n/a (DOM-only v1) | SW-backed epic |

This is enough stage setting to write tickets against. The deeper semantics fall out of building it.
