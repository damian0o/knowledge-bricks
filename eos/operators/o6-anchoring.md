---
type: EOS Operator
title: O6_ANCHORING
description: Anchoring operator that attaches evidence produced by the thing in question, not by the model, to a concept or claim before reasoning builds on it.
tags: [eos, operator, anchoring, evidence, bundle-extension]
timestamp: 2026-12-15
---

## Transformation

```
O6_ANCHORING : C → C + evidence_anchor
```

An anchoring operator. It attaches to a concept or a claim about the world evidence that was
produced by the thing in question, not by the model. Valid anchors:
- execution output or a test result,
- a read of the actual file or system state,
- a measurement,
- a direct check by a person with access to the thing, recorded as their observation rather
  than as their summary.

Two things are not anchors: re-reading one's own reasoning, and another model agreeing. Both
are produced by models.

An anchor also reaches the agent as text: tool output arrives as tokens like everything else.
What differs is its **provenance**. It was produced by the thing it is about, which makes it an
index in Peirce's sense. It is still a report, and it can be wrong: a flaky test, a stale read,
a misconfigured probe. So it stays revisable. The
[Testimony ↔ Observation tension](/philosophy/tensions/testimony-observation.md) names the same
twist: every observation layer must still report what it observed.

> **Bundle extension.** O6 is not part of the ACA v5 specification this bundle encodes. It was
> added here (2026-12-15) as a new operator class in the sense of
> [O_META](/eos/operators/o-meta.md). A stable pattern became visible once the bundle described
> the [substrate EOS runs on](/eos/substrate.md): the agent is a language model, and its symbols
> were learned only from other symbols. Whether such symbols reach the world unaided is disputed.

## Engineering mapping

Run it; don't recite it. Execute the test instead of asserting it passes. Read the file instead
of recalling it. Check the version that is actually installed. Query the running system instead
of trusting a report about it. This is the idea of the World State / Kernel Truth layer, drafted
in the July 2026 engineering spec (v4.2) kept with this bundle's design documents. Accounts of
what was done, by the user or by the agent, are testimony. What the execution environment
shows, or what someone sees by checking it directly, is observation.

Before claiming that a change works, state which observation would show that it does not. Then
look. This follows [Popper](/philosophy/nineteenth-twentieth/popper.md): commit to a claim that
could fail before checking it, rather than fitting the evidence after the fact.

## Philosophical grounding

Grounded in [Harnad](/philosophy/mind-and-machine/harnad.md): symbols learned only from other
symbols need something that ties them to what they name. Also grounded in
[Peirce](/philosophy/nineteenth-twentieth/peirce.md): a symbol signifies by convention, an index
by a real connection to its object. Anchoring adds indices to a reasoning made of symbols. Only
this distinction is drawn on, not Peirce's wider account of the real as what inquiry converges
on.

O6 is a working discipline, not an answer. The agent anchors because without anchors it gets
things wrong. Whether anchoring amounts to grounding in Harnad's sense or only to better
calibration is left open, as is the question the
[Embodied ↔ Symbolic tension](/philosophy/tensions/embodied-symbolic.md) asks: is some ground
needed anyway? (O6 links to these two tensions, an exception to the one-way tension→operator
rule recorded in AGENTS.md, because it was derived from them.)

## Composition rules

**Invariant: no claim about the state of the world without an anchor.** A claim that cannot be
anchored is marked as unanchored, not asserted silently.

In the default chain `O1 ∘ O6 ∘ O4 ∘ O2 ∘ O5 ∘ O3`, O6 first follows
[O1_FOUNDATION](/eos/operators/o1-foundation.md). O1 constructs the frame (invariants,
contracts, conventions), and O6 checks that frame against what the system actually does. The
invariant is not tied to that slot. O6 recurs wherever a new world-claim appears later in the
chain. For example, the dependency map from O4 is a claim about the code, and it is anchored by
reading the code. The chain has depth 6, which does not trigger O_META's optimization rule for
chains deeper than 6.

## Relations

- Follows and tests [O1_FOUNDATION](/eos/operators/o1-foundation.md).
- Feeds [O5_DE_REFERENTIALIZATION](/eos/operators/o5-de-referentialization.md): anchor what the
  system actually does before questioning why it does it. An unanchored "best practice" is a
  target for O5, not something O5 should spare.
- Its invariant is enforced by [O_META](/eos/operators/o-meta.md), alongside O1-before-O5.
- Answers several of the substrate limits listed in [EOS Substrate](/eos/substrate.md).
- Consistent with the axiom [concepts have no fixed grounding](/eos/axioms/no-fixed-grounding.md):
  an anchor is constructed, local and revisable, not a fixed ground.
- Consistent with the axiom
  [no privileged reference system exists](/eos/axioms/no-privileged-reference.md): an anchor is
  authoritative only locally, and only until a better observation replaces it.
