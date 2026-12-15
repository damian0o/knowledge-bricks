---
type: Philosophical Model of Reality
title: Large Language Models — Reality as What Is Said
description: A model trained to predict the next token learns the world only as the distribution of what people write about it, so its implicit reality is the structure of discourse.
tags: [21st-century, artificial-intelligence, language, distributional-semantics, prediction]
timestamp: 2026-12-15
---

## The model of reality
A large language model is a transformer pretrained to predict the next token of human text, then
post-trained (instruction tuning, reinforcement learning from human feedback and its successors). It is not given a theory of the world. Whatever world it has is
what can be inferred from how words co-occur across a vast corpus. This continues the
**distributional hypothesis** of mid-20th-century linguistics (Harris, Firth): a word is known by
the company it keeps. Its implicit model of reality is therefore the **structure of what is
said**. Relations between concepts are learned as relations between expressions. Many current
models also take images or audio, so "text-only" is increasingly a limit case rather than the
norm. The philosophical question stays the same.

## Key concept
Next-token prediction over human discourse; meaning as distribution.

## Relations
The LLM is the working system that [Alan Turing](/philosophy/mind-and-machine/turing.md)'s
text-only imitation game anticipated. It is the clearest case yet for
the older critiques: it falls squarely under
[John Searle](/philosophy/mind-and-machine/searle.md)'s syntax-without-semantics argument and of
[Stevan Harnad](/philosophy/mind-and-machine/harnad.md)'s dictionary-go-round. Bender and Koller's
"octopus" argument (2020) restates that critique for LLMs. A system trained only on form has no
way to learn meaning, taken as the link between form and what a speaker intends to communicate. On the other
side, a conceptual-role defence (Piantadosi and Hill, 2022) holds that relations among concepts can
carry meaning without reference. That defence **resonates** with the picture theory of
[Ludwig Wittgenstein](/philosophy/nineteenth-twentieth/wittgenstein.md): if language can picture
the world, it carries its structure. It **contrasts** with
[JEPA and world models](/philosophy/mind-and-machine/jepa-world-models.md), which predict in
perception rather than in discourse.

It **takes-position** on the Symbolic pole of the
[Embodied ↔ Symbolic tension](/philosophy/tensions/embodied-symbolic.md): the most complete
attempt yet to see how far the world can be learned from what is said about it.

It **takes-position** on the Compression pole of the [Compression ↔ Fidelity tension](/philosophy/tensions/compression-fidelity.md), and shows its risk. A model of a culture's text tends to reproduce the culture's most common patterns. And as [Borges](/philosophy/information/borges.md)'s Pierre Menard suggests, its text arrives with no author whose intent a reader could reconstruct.
