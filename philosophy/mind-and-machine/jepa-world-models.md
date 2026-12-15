---
type: Philosophical Model of Reality
title: JEPA and World Models — Reality as What Is Predictable
description: A world model learned by predicting abstract representations of unseen parts of perception treats reality as the predictable structure that survives abstraction, not as every detail or every word.
tags: [21st-century, artificial-intelligence, world-models, perception, prediction]
timestamp: 2026-12-15
---

## The model of reality
In the position paper "A Path Towards Autonomous Machine Intelligence" (2022), Yann LeCun argues that most of what
humans and animals know about the world comes from observing it, not from language. He proposes
the **Joint Embedding Predictive Architecture** (JEPA) as the core of a learned world model.
Given part of an input, such as an image with regions masked or the earlier frames of a video,
JEPA predicts the **representation** of the missing part, not its pixels. The model is
non-generative: it never has to reproduce the input, so it can drop details that cannot be
predicted, such as the exact motion of leaves, and keep the structure that can. Later models
applied this to images (I-JEPA) and video (V-JEPA), and then, in V-JEPA 2 (2025), a few dozen hours of robot
video so that the model could plan simple pick-and-place actions in labs it had not seen. The implicit model of reality is the
**predictable structure of the perceived world**, at whatever level of abstraction makes it
predictable.

## Key concept
Prediction in representation space; the world model.

## Relations
JEPA **contrasts** with
[large language models](/philosophy/mind-and-machine/large-language-models.md): both learn by
prediction, but one predicts the next word and the other predicts what it has not yet seen. It is
one engineering answer to [Stevan Harnad](/philosophy/mind-and-machine/harnad.md)'s grounding
problem, with representations anchored in perception rather than in other symbols. It takes the
second of the two routes [Alan Turing](/philosophy/mind-and-machine/turing.md) named for
educating a machine: sense organs first. Its kind of understanding is learned anticipation. That
**resonates** with [David Hume](/philosophy/empiricism-kant/hume.md)'s account of expectation as
custom, which raises Hume's question again: is prediction understanding, or only habit?

It **mediates** the [Embodied ↔ Symbolic tension](/philosophy/tensions/embodied-symbolic.md): it
is grounded in perception rather than text, but it perceives without a body. Action enters only
as a later addition, not as the ground of meaning that
[Merleau-Ponty](/philosophy/nineteenth-twentieth/merleau-ponty.md) describes.

It **takes-position** on the Compression pole of the [Compression ↔ Fidelity tension](/philosophy/tensions/compression-fidelity.md): by design it keeps the predictable structure and drops the rest.
