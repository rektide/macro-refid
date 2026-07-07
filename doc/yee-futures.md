# yee futures: with vs without dependency

`macro-refid` and `yee` are sibling projects under the same family. The question is whether `macro-refid` *depends* on yee at runtime. This doc lays out the three paths and why we default to the hybrid.

## Path A — pure autonomous custom elements

Every container is a plain CE. No imports from `yee`. The contract is DOM-native:

- Attributes are the protocol fields (`root`, `membership-resource`, `membership-predicate`, ...).
- Standard DOM events (`member-added`, `member-removed`, `member-changed`) carry the LDP vocabulary.
- Imperative methods (`members()`, `addMember(target)`, `removeMember(target)`) on the element prototype.
- RDFa / microdata attrs (`itemid`, `itemtype`, `itemprop`) carry identity and typing.

Any consumer — vanilla JS, React via refs, Lit, yee via adapter, a service worker via MessagePort — can use the containers. Maximum reach, minimum magic.

**Cost:** every consumer does its own wiring. There's no "drop the container in, get reactive UI for free" story out of the box.

## Path B — yee-native target sources

Containers implement yee's `TargetSource` interface directly. yee-mix can point at a container; appliers react to member lifecycle automatically.

```html
<mref-basic id="tasks" root="/tasks/"></mref-basic>

<yee-mix source="#tasks">
  <yee-stamp template="#task-row"></yee-stamp>
  <yee-listen event="click" href="./complete.js#toggle"></yee-listen>
</yee-mix>
```

Adding a member to `#tasks` causes `yee-stamp` to stamp a row and `yee-listen` to wire a click handler — declaratively, reactively.

**Cost:** macro-refid drags in yee. If yee evolves its interface, macro-refid has to keep up. Consumers who don't want yee can't use the containers without taking the dep.

## Path C — hybrid (default)

Core packages (`basic`, `direct`, `indirect`, `type-index`, `acl`, `refining`, `mix`) are pure CEs — Path A. They ship in any HTML page.

A separate adapter package (`@macro-refid/yee-adapter`) implements `TargetSource` for each container — Path B for yee consumers.

The `mix` package is the exception: it's natively yee-aware because its whole purpose is to host yee-mixes inside a container. It lives in the core set but pulls yee as a peer dep.

Demos ship both ways:

- `demo-vanilla` — containers without yee. Shows the universal / flagship-mission story.
- `demo-yee` — containers driving yee-mix. Shows the magical declarative story.

## Why hybrid is right

The flagship mission — *containerize anything* — is universal. Arrow tables, MoQ tracks, chat messages, file uploads, anything you can put an `itemid` on. Most of those consumers won't be yee pages; they'll be SOLID pods, HTML pages, services. Path A serves them.

But yee is the **primary consumer we're designing for**. yee's value proposition is *declarative reactive apply to typed targets*, and `macro-refid` containers are the richest typed-target source we have. Path B serves that.

Path C gets both. The cost is one extra package and the discipline of keeping `yee-adapter` in lockstep with core API changes. That's a small price.

## What this means for the beads graph

The yee integration is its own epic — `mref-yee` — and explicitly **does not gate** the container epics. Each container epic (`mref-basic`, `mref-direct`, ...) lands in pure-CE form first. The adapter is then a follow-up ticket per container, all under `mref-yee`.

This matches what moqy is doing (pure elements + a `moqy-yee` epic). The pattern is now consistent across the family.
