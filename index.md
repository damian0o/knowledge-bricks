---
okf_version: "0.1"
---

# knowledge-bricks — the EOS Knowledge Base

*102 concepts · 9 grounding thinkers · 7 operators · 3 axioms · 10 philosophy clusters*

**The problem this bundle works on is philosophical: what is reality, and how can a reasoning
agent operate on concepts when no fixed grounding for them exists?** Twenty-five centuries of
answers — from Parmenides' unchanging Being to the quantum measurement problem — have not closed
the question. This bundle maps those answers as a graph and builds toward the one node it
deliberately leaves unwritten: the *next step for philosophy to resolve*, the empty socket the
whole graph points at.

## Why

An AI agent that reviews, refactors, and updates knowledge is constantly transforming concepts —
stabilizing them, renaming them, re-relating them, dissolving them. Doing that well is not an
engineering problem first; it is an epistemological one. Each move the agent makes silently takes a
position on what concepts *are* and where their meaning comes from. This bundle makes those
positions explicit: every reasoning operator is grounded in the philosophical tradition that
thought it through first.

The system's distilled position so far is its three axioms:

* [Concepts have no fixed grounding](/eos/axioms/no-fixed-grounding.md) - no external authority or
  final definition fixes what a concept means.
* [Meaning emerges from transformations](/eos/axioms/meaning-from-transformation.md) - what a
  concept means is what the operators can do with it.
* [No privileged reference system exists](/eos/axioms/no-privileged-reference.md) - every
  stabilization is local and revisable.

## What

Two linked graphs, philosophy first:

* [Philosophy — conceptions of reality](/philosophy/index.md) - the foundation: how thinkers from
  Plato's cave to Bell's theorem conceived of what reality fundamentally is; a web of influence,
  reaction, and synthesis, not a timeline.
* [EOS — Epistemic Operator System](/eos/index.md) - the meta-reasoning layer of the AI Code
  Assistant (ACA v5): operators, axioms, types, and system dynamics; how the agent thinks.

The spine between them — each thinker links forward to the operator they ground, and each operator
links back:

| Thinker | Grounds |
|---------|---------|
| [Kant](/philosophy/empiricism-kant/kant.md) | [O1_FOUNDATION](/eos/operators/o1-foundation.md) |
| [Wittgenstein](/philosophy/nineteenth-twentieth/wittgenstein.md) | [O3_LINGUISTIC_SHIFT](/eos/operators/o3-linguistic-shift.md) |
| [Deleuze](/philosophy/poststructuralist/deleuze.md) | [O3_LINGUISTIC_SHIFT](/eos/operators/o3-linguistic-shift.md) and [system dynamics](/eos/dynamics.md) |
| [Quine](/philosophy/nineteenth-twentieth/quine.md) | [O4_RELATIONALIZATION](/eos/operators/o4-relationalization.md) |
| [Latour](/philosophy/poststructuralist/latour.md) | [O4_RELATIONALIZATION](/eos/operators/o4-relationalization.md) |
| [Foucault](/philosophy/poststructuralist/foucault.md) | [O5_DE_REFERENTIALIZATION](/eos/operators/o5-de-referentialization.md) |
| [Derrida](/philosophy/poststructuralist/derrida.md) | [O5_DE_REFERENTIALIZATION](/eos/operators/o5-de-referentialization.md) |
| [Harnad](/philosophy/mind-and-machine/harnad.md) | [O6_ANCHORING](/eos/operators/o6-anchoring.md) *(bundle extension)* |
| [Peirce](/philosophy/nineteenth-twentieth/peirce.md) | [O6_ANCHORING](/eos/operators/o6-anchoring.md) *(bundle extension)* |

[O2_INTERNALIZATION](/eos/operators/o2-internalization.md) is grounded in the user model (ACA §8),
not a philosopher — by design. Cross-cultural antecedents:
[Dependent Origination](/philosophy/cross-cultural/dependent-origination.md) also grounds
O4_RELATIONALIZATION, and [Nāgārjuna](/philosophy/cross-cultural/nagarjuna.md) grounds the
[no-fixed-grounding axiom](/eos/axioms/no-fixed-grounding.md).

## Start here — five ways in

* **The long arc — grounds sought and dissolved.**
  [Parmenides](/philosophy/ancient/parmenides.md) →
  [Plato](/philosophy/ancient/plato.md) →
  [Descartes](/philosophy/medieval-rationalist/descartes.md) →
  [Kant](/philosophy/empiricism-kant/kant.md) →
  [Nietzsche](/philosophy/nineteenth-twentieth/nietzsche.md) →
  [Derrida](/philosophy/poststructuralist/derrida.md) — the stability→destabilization story the
  whole graph tells, written out in full as [The Arc](/philosophy/arc.md).
* **The operator chain.** Read the operators in their default composition order
  [O1](/eos/operators/o1-foundation.md) →
  [O6](/eos/operators/o6-anchoring.md) →
  [O4](/eos/operators/o4-relationalization.md) →
  [O2](/eos/operators/o2-internalization.md) →
  [O5](/eos/operators/o5-de-referentialization.md) →
  [O3](/eos/operators/o3-linguistic-shift.md), then see
  [Configuration](/eos/types/configuration.md) for why that order.
* **Reality as physics found it.**
  [Newton](/philosophy/physics-of-reality/newton.md) →
  [Einstein](/philosophy/physics-of-reality/einstein.md) →
  [Bohr](/philosophy/physics-of-reality/bohr.md) →
  [Bell](/philosophy/physics-of-reality/bell.md) →
  [the Measurement Problem](/philosophy/physics-of-reality/measurement-problem.md).
* **The non-Western entry.**
  [Dependent Origination](/philosophy/cross-cultural/dependent-origination.md) →
  [Nāgārjuna](/philosophy/cross-cultural/nagarjuna.md) →
  [the no-fixed-grounding axiom](/eos/axioms/no-fixed-grounding.md) — reaching the same endpoint
  from outside the Western line.
* **If you work with AI agents.**
    [Embodied ↔ Symbolic](/philosophy/tensions/embodied-symbolic.md) →
  [Compression ↔ Fidelity](/philosophy/tensions/compression-fidelity.md) →
  [O6_ANCHORING](/eos/operators/o6-anchoring.md) →
  [EOS Substrate](/eos/substrate.md) — EOS runs on a language model, and most of its operators
  answer one of that model's limits. The path ends on the substrate's "Why the philosophy".

## How

How to read this bundle:

* Every file is one concept; links between files form a graph spanning
  *philosophy ↔ EOS ↔ engineering practice*.
* Each concept file carries YAML frontmatter with a `type`; the body states the idea and links
  related concepts.
* A link asserts a relationship; the **prose around it** names the kind (influenced /
  reacts-against / refines / opposes / synthesizes / grounds).
* The "next step for philosophy to resolve" is deliberately left unwritten — do not fill it
  without an explicit decision.
* Prefer a picture? The bundle renders as an interactive knowledge graph on the live site:
  <https://damian0o.github.io/knowledge-bricks/>.
* Change history lives in [the change log](/log.md); authoring conventions (frontmatter, link
  rules, verification) live in `AGENTS.md` at the repo root.

## The open question

Every era in this graph proposed a ground for reality — Being, the Forms, God, substance, the
transcendental subject, language, power, différance, the wavefunction — and each ground was
destabilized by what came after. EOS inherits that endpoint as its three axioms. What no node yet
states is the next move. That node — the "next step for philosophy to resolve" — is the empty
socket the whole graph points at, and it is deliberately unwritten. This section names the socket;
it does not fill it. Filling it requires an explicit decision, recorded in
[the change log](/log.md).
