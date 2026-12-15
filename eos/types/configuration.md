---
type: EOS Type
title: Configuration
description: A composition of operators forming a reasoning chain over concept space.
tags: [eos, type]
timestamp: 2026-06-21
---

## Definition

A Configuration is a composition of [Operators](/eos/types/operator.md) forming a reasoning chain. It is how EOS produces a result: not a single operator but an ordered pipeline whose order matters.

## Form

```
O1 ∘ O2 ∘ … ∘ On
```

The safe default configuration for code review is:

```
O1 ∘ O6 ∘ O4 ∘ O2 ∘ O5 ∘ O3
```

Stabilize → anchor the frame in evidence → map relations → internalize → challenge assumptions → reframe in domain language. Two invariants: never place [O5_DE_REFERENTIALIZATION](/eos/operators/o5-de-referentialization.md) before [O1_FOUNDATION](/eos/operators/o1-foundation.md), and never assert a claim about the state of the world without an anchor from [O6_ANCHORING](/eos/operators/o6-anchoring.md) (or without marking it unanchored). O6 recurs wherever a new world-claim appears, not only in its slot after O1. [O_META](/eos/operators/o-meta.md) optimizes a Configuration when its depth exceeds 6 operators.
