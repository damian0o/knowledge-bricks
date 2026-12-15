---
type: Philosophical Model of Reality
title: Claude Shannon — Information as Surprise
description: Information is measured by how much a message reduces uncertainty, a quantity defined over what could have been sent and blind to what the message means.
tags: [20th-century, information-theory, entropy, communication, mathematics]
timestamp: 2026-12-15
---

## The model of reality
In "A Mathematical Theory of Communication" (1948), Shannon measures a source by its **entropy**:
the average uncertainty, or freedom of choice, over which message it will send, counted in bits.
Later readers sum this up as information being the reduction of uncertainty: a message informs
to the extent that it was not predictable. A fair coin carries one bit; a
certain outcome carries none. He states outright that the meaning of messages is irrelevant to
the engineering problem. What counts is the space of possible messages and their probabilities.
His source coding theorem follows: the more predictable a source, the more it can be compressed.
In a 1951 paper he estimated how predictable English is by having people guess the next letter
of a text, the task a language model is now trained on.

## Key concept
Entropy; information as reduction of uncertainty; the separation of information from meaning.

## Relations
Shannon built on the earlier telegraph and transmission work of Nyquist and Hartley. He
**influenced** [Andrey Kolmogorov](/philosophy/information/kolmogorov.md), who gave information a
non-probabilistic foundation in the length of programs. His next-letter guessing experiment
**anticipates** the training objective of
[large language models](/philosophy/mind-and-machine/large-language-models.md). His deliberate
bracketing of meaning is what [Stevan Harnad](/philosophy/mind-and-machine/harnad.md)'s grounding
problem and [John Searle](/philosophy/mind-and-machine/searle.md)'s syntax-without-semantics
argument press on from the other side.

He **takes-position** on the Compression pole of the
[Compression ↔ Fidelity tension](/philosophy/tensions/compression-fidelity.md): what can be
predicted can be dropped, because it carries no information.
