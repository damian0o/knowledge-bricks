---
type: EOS Operator
title: O6_ANCHORING
description: Anchoring operator that attaches evidence produced outside the model's own text to a concept or claim before reasoning builds on it.
tags: [eos, operator, anchoring, evidence, bundle-extension]
timestamp: 2026-12-15
---

## Transformation

```
O6_ANCHORING : C → C + evidence_anchor
```

An anchoring operator. It attaches evidence that was produced outside the model's own text to a
concept or a claim about the world. Valid anchors are execution output, a test result, a read of
the actual file or system state, a measurement, or a direct check by a person who has access to the thing in question, recorded as their
observation and not as their summary. Two things are not anchors: re-reading one's own reasoning, and another
model agreeing. Both stay inside text.

> **Bundle extension.** O6 is not part of the ACA v5 specification this bundle encodes. It was
> added here (2026-12-15) as a new operator class in the sense of
> [O_META](/eos/operators/o-meta.md): a stable pattern became visible once the bundle described
> the [substrate EOS runs on](/eos/substrate.md). The agent is a language model, and its symbols
> otherwise point only to other symbols.

## Engineering mapping

Run it; don't recite it. Execute the test instead of asserting it passes. Read the file instead
of recalling it. Check the version that is actually installed. Query the running system instead
of trusting a report about it. This is the idea of the World State / Kernel Truth layer, drafted in the July 2026 engineering spec (v4.2) kept with this bundle's design documents: accounts of what was done, by the user or by the agent, are testimony. What the execution
environment shows, or what someone sees by checking it directly, is observation.

Before claiming that a change works, state which observation would show that it does not. Then
look.

## Philosophical grounding

Grounded in [Harnad](/philosophy/mind-and-machine/harnad.md): symbols that lead only to other
symbols never reach the ground, so something must tie them to what they name. Also grounded in
[Peirce](/philosophy/nineteenth-twentieth/peirce.md): a symbol signifies by convention, an index
by a real connection to its object. Anchoring adds indices to a reasoning made of symbols. Only this distinction is drawn on, not Peirce's wider account of the real as what inquiry converges on. The
composition rule draws on [Popper](/philosophy/nineteenth-twentieth/popper.md): commit to a
claim that could fail before checking it, rather than fitting the evidence after the fact.

O6 is a working discipline, not an answer. The agent anchors because without anchors it gets
things wrong. Whether anchoring amounts to grounding in Harnad's sense or only to better
calibration is left open, as is the question the
[Embodied ↔ Symbolic tension](/philosophy/tensions/embodied-symbolic.md) asks: is some ground
needed anyway?

## Composition rules

**Invariant: no claim about the state of the world without an anchor.** When a claim cannot be
anchored, it is marked as unanchored, not asserted silently.

O6 follows [O1_FOUNDATION](/eos/operators/o1-foundation.md). O1 constructs the frame (invariants,
contracts, conventions); O6 checks that frame against reality before anything is built on it.
The default chain becomes `O1 ∘ O6 ∘ O4 ∘ O2 ∘ O5 ∘ O3`. Its depth is 6, which does not
trigger O_META's optimization rule for chains deeper than 6.

## Relations

- Follows and tests [O1_FOUNDATION](/eos/operators/o1-foundation.md).
- Guards [O5_DE_REFERENTIALIZATION](/eos/operators/o5-de-referentialization.md): what has not
  been anchored should not be the thing that gets destabilized.
- Its invariant is enforced by [O_META](/eos/operators/o-meta.md), alongside O1-before-O5.
- Answers the substrate limits listed in [EOS Substrate](/eos/substrate.md).
- Consistent with the axiom [concepts have no fixed grounding](/eos/axioms/no-fixed-grounding.md):
  an anchor is constructed, local and revisable, not a fixed ground.
