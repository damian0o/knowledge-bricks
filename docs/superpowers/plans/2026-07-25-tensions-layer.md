# Philosophical Tensions Layer (Proposal B) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build ROADMAP Proposal B — a `philosophy/tensions/` cluster of six `Philosophical Tension` bricks (Being↔Becoming, Absolute↔Relational, Realism↔Anti-realism, Mind-dependent↔Mind-independent, One↔Many, and the new Testimony↔Observation axis), with bidirectional links to the thinkers who take positions and mappings onto EOS operators.

**Architecture:** One conventions-and-scaffolding task, then one task per axis (brick + cluster-index bullet + back-link sentences in that axis's thinker bricks), then a finalization task (stats line, ROADMAP tick, site build check). Each task is one commit with its `log.md` bullet, verified by the bundle's two shell checks.

**Tech Stack:** Markdown, OKF v0.1 conventions (AGENTS.md), zsh/awk/grep verification, git Conventional Commits. The Astro builder (`tools/okf-to-astro`) accepts any frontmatter `type` string, so no site changes are needed; Task 8 confirms with a build.

## Global Constraints

- Every new concept file: YAML frontmatter with `type: Philosophical Tension`, then `title`, `description` (one sentence), `tags` (YAML list), `timestamp: 2026-07-25`, in that order.
- Links bundle-relative `[text](/path/file.md)`, leading slash, `.md` suffix, only to files that exist.
- Thinker back-links: append the exact sentence given in the task as a **new final paragraph of the thinker's `## Relations` section** — before any `## Grounds` section if the file has one. Do not alter existing prose.
- Commit messages: Conventional Commits `<type>(<scope>): <summary ≤72 chars>` + body explaining why. **No AI-tool annotations of any kind.**
- Every commit includes its `log.md` bullet directly under a `## 2026-07-25` heading (create the heading above `## 2026-07-24` in Task 1; later tasks insert their bullet directly under it, newest-first).
- After every task, run the bundle verification (Task 1 Step 5 shows the commands); expected output: only `verification done`.
- The deliberately-empty "next step for philosophy to resolve" node must NOT be created; no tension brick may present itself as that answer.
- Do not modify `eos/` operator/axiom files — tension→operator links are one-way by design (documented in Task 1).
- Untracked `.superpowers/` and `docs/superpowers/plans/` are controller scratch; leave them out of commits.
- Work on `main`.

## Reference: the six axes and their position-takers

| Axis (file in `philosophy/tensions/`) | Position-takers (each gets a back-link) |
|---|---|
| `being-becoming.md` | Parmenides, Heraclitus, Plato, Whitehead, Zhuangzi |
| `absolute-relational.md` | Newton, Leibniz, Einstein, Nāgārjuna, Dependent Origination, Quine, Latour |
| `realism-antirealism.md` | Aristotle, Einstein, Bohr, Kant, Putnam |
| `mind-independence.md` | Berkeley, Locke, Husserl, Measurement Problem |
| `one-many.md` | Plotinus, Spinoza, Advaita Vedānta, Atomists, Leibniz, Deleuze |
| `testimony-observation.md` | Bacon, Hume, Reid, Peirce, Foucault, Latour, Measurement Problem |

(Einstein, Leibniz, Latour, and the Measurement Problem each take positions on two axes — they get one back-link sentence per axis.)

---

### Task 1: Conventions and scaffolding

**Files:**
- Modify: `AGENTS.md` (layout tree, type table, brick conventions, linking model)
- Create: `philosophy/tensions/index.md`
- Modify: `philosophy/index.md`
- Modify: `log.md`

**Interfaces:**
- Produces: the `Philosophical Tension` conventions all later tasks follow; the cluster index each axis task appends its bullet to; the `## 2026-07-25` log heading later tasks insert under.

- [ ] **Step 1: AGENTS.md — layout tree.** In the repository-layout code block, after the line containing `poststructuralist/`, insert:

```
  tensions/                 cross-era dialectical axes (Being↔Becoming … Testimony↔Observation)
```

- [ ] **Step 2: AGENTS.md — type table.** Add a final row to the "Concept types in this bundle" table:

```markdown
| `Philosophical Tension`          | `philosophy/tensions/` |
```

- [ ] **Step 3: AGENTS.md — brick conventions and linking model.** After the paragraph beginning `**EOS Operator** sections:` add:

```markdown
**Philosophical Tension** sections: `## The tension`, `## Poles`, `## Positions`,
`## Operator mapping`, `## Relations`.
```

Then extend the relationship vocabulary sentence: replace
`one of: influenced / reacts-against / refines / opposes / synthesizes / grounds.`
with
`one of: influenced / reacts-against / refines / opposes / synthesizes / grounds; tension edges additionally use: anchors / takes-position / mediates / maps-onto.`

Then, after the "### Grounding edges" section's table and O2 note, add:

```markdown
### Tension edges (the dialectical axes)

Each `Philosophical Tension` brick links to the thinkers who take positions on it; each named
thinker links back with one sentence at the end of its `## Relations` section. Keep both
directions in sync. Tension→operator links (`## Operator mapping`) are one-way by design —
operators do not link back to tensions.
```

- [ ] **Step 4: Create `philosophy/tensions/index.md`** (no frontmatter — index files never carry any):

```markdown
# Philosophical Tensions — Dialectical Axes

Recurring dialectics that cut across eras: axes on which thinkers take positions rather than
schools they belong to. Each tension names its poles, the positions taken across the graph, and
the [EOS operators](/eos/index.md) that move concepts along it. Axis bricks are added by the
tasks that author them.
```

- [ ] **Step 5: `philosophy/index.md`** — after the `## Physics of Reality` section's bullet, insert:

```markdown
## Tensions
* [Tensions](/philosophy/tensions/index.md) - cross-era dialectical axes (Being↔Becoming … Testimony↔Observation) on which thinkers take positions; each maps onto EOS operators
```

Place it before the `## Cross-Cultural & Non-Western` section.

- [ ] **Step 6: `log.md`** — create the new date heading above `## 2026-07-24`:

```markdown
## 2026-07-25

* **Creation** — Opened the `philosophy/tensions/` cluster (Proposal B): defined the `Philosophical Tension` node type, its section conventions, and the tension-edge linking rules in AGENTS.md.
```

- [ ] **Step 7: Run bundle verification** (from repo root):

```sh
for f in $(find eos philosophy -name '*.md' ! -name 'index.md'); do
  awk 'NR==1&&$0=="---"{f=1;next} f&&/^type:[[:space:]]*[^[:space:]]/{ok=1;exit} f&&$0=="---"{exit} END{exit !ok}' "$f" \
    || echo "MISSING type: $f"
done
grep -rhoE '\]\(/[A-Za-z0-9_./-]+\.md\)' eos philosophy index.md \
  | sed -E 's/^\]\((\/.*)\)$/\1/' | sort -u \
  | while read -r l; do [ -f ".$l" ] || echo "BROKEN -> $l"; done
echo "verification done"
```

Expected: only `verification done`.

- [ ] **Step 8: Commit**

```bash
git add AGENTS.md philosophy/tensions/index.md philosophy/index.md log.md
git commit -m "feat(philosophy): define the Philosophical Tension node type

Opens ROADMAP Proposal B: a tensions cluster for cross-era dialectical
axes thinkers take positions on. Establishes the type-table row, brick
section conventions, tension-edge vocabulary and bidirectionality rules
in AGENTS.md, plus the cluster scaffolding, before any axis is authored."
```

---

### Task 2: Being ↔ Becoming

**Files:**
- Create: `philosophy/tensions/being-becoming.md`
- Modify: `philosophy/tensions/index.md`, `philosophy/ancient/parmenides.md`, `philosophy/ancient/heraclitus.md`, `philosophy/ancient/plato.md`, `philosophy/nineteenth-twentieth/whitehead.md`, `philosophy/cross-cultural/zhuangzi.md`, `log.md`

**Interfaces:**
- Consumes: Task 1's conventions and cluster index.
- Produces: `/philosophy/tensions/being-becoming.md`, which Task 6's `one-many.md` links in its Relations.

- [ ] **Step 1: Create the brick** with exactly this content:

```markdown
---
type: Philosophical Tension
title: Being ↔ Becoming
description: Is reality ultimately unchanging being or perpetual change — and what may a reasoning agent treat as stable?
tags: [tension, ontology, stability, process]
timestamp: 2026-07-25
---

# Being ↔ Becoming

## The tension

The founding dialectic of Western metaphysics: is what is real that which never changes, or is
change itself the only reality? Every stabilization a reasoning agent performs quietly takes a
side — to fix a concept is to treat it, for now, as Being.

## Poles

- **Being** — reality is complete, self-identical, unchanging; change is appearance or privation.
- **Becoming** — reality is process; permanence is an abstraction laid over flux.

## Positions

- [Parmenides](/philosophy/ancient/parmenides.md) anchors the Being pole: what-is is one,
  unchanging, and complete.
- [Heraclitus](/philosophy/ancient/heraclitus.md) anchors the Becoming pole: everything flows;
  apparent stability is a tension of opposites.
- [Plato](/philosophy/ancient/plato.md) mediates the poles: unchanging Forms above, a becoming
  sensible world below.
- [Whitehead](/philosophy/nineteenth-twentieth/whitehead.md) takes-position on the Becoming pole,
  refining it into a systematic process metaphysics.
- [Zhuangzi](/philosophy/cross-cultural/zhuangzi.md) takes-position on the Becoming pole from
  outside the Western line: reality as ceaseless transformation to be ridden, not resisted.

## Operator mapping

- [O1_FOUNDATION](/eos/operators/o1-foundation.md) maps-onto the Being pole: it stabilizes a
  concept into a fixed frame.
- [O5_DE_REFERENTIALIZATION](/eos/operators/o5-de-referentialization.md) maps-onto the Becoming
  pole: it dissolves fixed reference.
- [EOS System Dynamics](/eos/dynamics.md) holds both poles at once: local stability inside global
  drift.

## Relations

This axis is refined by the One ↔ Many tension, which asks how the stable is counted rather than
whether it changes.
```

(The One ↔ Many mention is deliberately unlinked — that brick does not exist yet; Task 6 upgrades
it to a link. We never author a link to a file that doesn't exist, even mid-branch.)

- [ ] **Step 2: Cluster index bullet.** Append to `philosophy/tensions/index.md`:

```markdown

* [Being ↔ Becoming](/philosophy/tensions/being-becoming.md) - is the real what never changes, or is change the only reality?
```

- [ ] **Step 3: Back-links.** Append each sentence as a new final paragraph of that thinker's `## Relations` section (before `## Grounds` if present):

- `parmenides.md`: `He **anchors** the Being pole of the [Being ↔ Becoming tension](/philosophy/tensions/being-becoming.md).`
- `heraclitus.md`: `He **anchors** the Becoming pole of the [Being ↔ Becoming tension](/philosophy/tensions/being-becoming.md).`
- `plato.md`: `He **mediates** the [Being ↔ Becoming tension](/philosophy/tensions/being-becoming.md), splitting reality into unchanging Forms and a becoming sensible world.`
- `whitehead.md`: `He **takes-position** on the Becoming pole of the [Being ↔ Becoming tension](/philosophy/tensions/being-becoming.md).`
- `zhuangzi.md`: `He **takes-position** on the Becoming pole of the [Being ↔ Becoming tension](/philosophy/tensions/being-becoming.md), from outside the Western line.`

- [ ] **Step 4: log.md** — insert directly under `## 2026-07-25`:

```markdown
* **Creation** — Added the Being ↔ Becoming tension axis with positions (Parmenides, Heraclitus, Plato, Whitehead, Zhuangzi) and O1/O5/dynamics operator mappings.
```

- [ ] **Step 5: Run bundle verification** (Task 1 Step 7). Expected: only `verification done`.

- [ ] **Step 6: Commit**

```bash
git add philosophy/tensions/being-becoming.md philosophy/tensions/index.md philosophy/ancient/parmenides.md philosophy/ancient/heraclitus.md philosophy/ancient/plato.md philosophy/nineteenth-twentieth/whitehead.md philosophy/cross-cultural/zhuangzi.md log.md
git commit -m "feat(tensions): add the Being ↔ Becoming axis

The founding dialectic as the first tension brick: poles, five positions
across three clusters (including Zhuangzi outside the Western line), and
the O1/O5/dynamics mapping that makes stabilization itself a stance."
```

---

### Task 3: Absolute ↔ Relational

**Files:**
- Create: `philosophy/tensions/absolute-relational.md`
- Modify: `philosophy/tensions/index.md`, `philosophy/physics-of-reality/newton.md`, `philosophy/medieval-rationalist/leibniz.md`, `philosophy/physics-of-reality/einstein.md`, `philosophy/cross-cultural/nagarjuna.md`, `philosophy/cross-cultural/dependent-origination.md`, `philosophy/nineteenth-twentieth/quine.md`, `philosophy/poststructuralist/latour.md`, `log.md`

**Interfaces:**
- Consumes: Task 1's conventions.
- Produces: `/philosophy/tensions/absolute-relational.md`; Task 6 links back to it and upgrades its unlinked One ↔ Many mention.

- [ ] **Step 1: Create the brick** with exactly this content:

```markdown
---
type: Philosophical Tension
title: Absolute ↔ Relational
description: Does anything exist intrinsically, in its own right, or is every entity constituted by its relations?
tags: [tension, ontology, relations, intrinsic-existence]
timestamp: 2026-07-25
---

# Absolute ↔ Relational

## The tension

Does reality contain absolutes — entities, frames, or natures that are what they are regardless of
anything else — or is every entity constituted by its web of relations? The axis runs from physics
(is space a thing or a system of relations?) to metaphysics (does anything have intrinsic nature?).

## Poles

- **Absolute** — some things exist in their own right: absolute space, intrinsic natures,
  self-grounded substances.
- **Relational** — to be is to be related; strip away the relations and nothing remains.

## Positions

- [Newton](/philosophy/physics-of-reality/newton.md) anchors the Absolute pole: space and time as
  God's sensorium, real containers independent of their contents.
- [Leibniz](/philosophy/medieval-rationalist/leibniz.md) opposes Newton from the Relational pole:
  space is nothing but the order of coexistences.
- [Einstein](/philosophy/physics-of-reality/einstein.md) takes-position on the Relational pole for
  spacetime: no privileged frame, geometry shaped by its contents.
- [Nāgārjuna](/philosophy/cross-cultural/nagarjuna.md) radicalizes the Relational pole: nothing
  whatsoever has svabhāva, intrinsic existence.
- [Dependent Origination](/philosophy/cross-cultural/dependent-origination.md) anchors the
  Relational pole outside the Western line: phenomena arise only in dependence.
- [Quine](/philosophy/nineteenth-twentieth/quine.md) takes-position on the Relational pole for
  meaning: statements face experience as a web, not one by one.
- [Latour](/philosophy/poststructuralist/latour.md) takes-position on the Relational pole for
  actors: an entity is exactly its network of alliances.

## Operator mapping

- [O4_RELATIONALIZATION](/eos/operators/o4-relationalization.md) maps-onto the Relational pole: it
  re-describes a concept as its position in a network.
- [O5_DE_REFERENTIALIZATION](/eos/operators/o5-de-referentialization.md) moves concepts from
  Absolute toward Relational by dissolving intrinsic reference.
- The axiom [no privileged reference system exists](/eos/axioms/no-privileged-reference.md) states
  the Relational pole as law for the whole system.

## Relations

This axis is refined by the One ↔ Many tension — a fully relational reality still owes an answer
to how many relata there are.
```

(The One ↔ Many mention is deliberately unlinked until Task 6 upgrades it — same rule as Task 2.)

- [ ] **Step 2: Cluster index bullet.** Append to `philosophy/tensions/index.md`:

```markdown
* [Absolute ↔ Relational](/philosophy/tensions/absolute-relational.md) - does anything exist intrinsically, or is every entity its web of relations?
```

- [ ] **Step 3: Back-links** (same placement rule as Task 2; note Latour has a `## Grounds` section — insert before it):

- `newton.md`: `He **anchors** the Absolute pole of the [Absolute ↔ Relational tension](/philosophy/tensions/absolute-relational.md).`
- `leibniz.md`: `He **takes-position** on the Relational pole of the [Absolute ↔ Relational tension](/philosophy/tensions/absolute-relational.md), against Newton's absolute space.`
- `einstein.md`: `He **takes-position** on the Relational pole of the [Absolute ↔ Relational tension](/philosophy/tensions/absolute-relational.md) for spacetime.`
- `nagarjuna.md`: `He **takes-position** on the Relational pole of the [Absolute ↔ Relational tension](/philosophy/tensions/absolute-relational.md), radicalized as the denial of svabhāva.`
- `dependent-origination.md`: `It **anchors** the Relational pole of the [Absolute ↔ Relational tension](/philosophy/tensions/absolute-relational.md) outside the Western line.`
- `quine.md`: `He **takes-position** on the Relational pole of the [Absolute ↔ Relational tension](/philosophy/tensions/absolute-relational.md) for meaning.`
- `latour.md`: `He **takes-position** on the Relational pole of the [Absolute ↔ Relational tension](/philosophy/tensions/absolute-relational.md) for actors and networks.`

- [ ] **Step 4: log.md** — insert directly under `## 2026-07-25`:

```markdown
* **Creation** — Added the Absolute ↔ Relational tension axis with positions (Newton, Leibniz, Einstein, Nāgārjuna, Dependent Origination, Quine, Latour) and O4/O5/no-privileged-reference mappings.
```

- [ ] **Step 5: Run bundle verification.** Expected: only `verification done`.

- [ ] **Step 6: Commit**

```bash
git add philosophy/tensions/absolute-relational.md philosophy/tensions/index.md philosophy/physics-of-reality/newton.md philosophy/medieval-rationalist/leibniz.md philosophy/physics-of-reality/einstein.md philosophy/cross-cultural/nagarjuna.md philosophy/cross-cultural/dependent-origination.md philosophy/nineteenth-twentieth/quine.md philosophy/poststructuralist/latour.md log.md
git commit -m "feat(tensions): add the Absolute ↔ Relational axis

Runs from the Newton-Leibniz space debate through relativity to
Nagarjuna's denial of intrinsic existence, and names O4/O5 plus the
no-privileged-reference axiom as EOS's relational commitments."
```

---

### Task 4: Realism ↔ Anti-realism

**Files:**
- Create: `philosophy/tensions/realism-antirealism.md`
- Modify: `philosophy/tensions/index.md`, `philosophy/ancient/aristotle.md`, `philosophy/physics-of-reality/einstein.md`, `philosophy/physics-of-reality/bohr.md`, `philosophy/empiricism-kant/kant.md`, `philosophy/nineteenth-twentieth/putnam.md`, `log.md`

**Interfaces:**
- Consumes: Task 1's conventions.
- Produces: `/philosophy/tensions/realism-antirealism.md`, which Task 5's `mind-independence.md` links in its Relations.

- [ ] **Step 1: Create the brick** with exactly this content:

```markdown
---
type: Philosophical Tension
title: Realism ↔ Anti-realism
description: Is truth correspondence to a mind-independent structure, or internal to our schemes of description?
tags: [tension, epistemology, truth, reference]
timestamp: 2026-07-25
---

# Realism ↔ Anti-realism

## The tension

When a theory is true, what makes it true? The Realist answers: correspondence to a structure the
world has anyway. The Anti-realist answers: nothing beyond the theory's success inside our schemes
of description — evidence, coherence, use. The quantum debates made this a live question inside
physics itself.

## Poles

- **Realism** — the world has a determinate structure independent of our descriptions, and true
  theories latch onto it.
- **Anti-realism** — truth is internal to a scheme; asking how theories match unconceptualized
  reality is asking a question with no cash value.

## Positions

- [Aristotle](/philosophy/ancient/aristotle.md) anchors the Realist pole: forms are real and in
  the things themselves, and knowledge grasps them.
- [Einstein](/philosophy/physics-of-reality/einstein.md) takes-position on the Realist pole inside
  physics: a complete theory must describe an observer-independent reality.
- [Bohr](/philosophy/physics-of-reality/bohr.md) opposes Einstein from the Anti-realist pole:
  physics concerns what we can say about nature, not what nature is in itself.
- [Kant](/philosophy/empiricism-kant/kant.md) mediates the axis: empirical realism inside
  transcendental idealism — objects are real for us, unknowable in themselves.
- [Putnam](/philosophy/nineteenth-twentieth/putnam.md) mediates the axis late: internal realism,
  truth as idealized rational acceptability within a scheme.

## Operator mapping

- [O5_DE_REFERENTIALIZATION](/eos/operators/o5-de-referentialization.md) moves concepts from the
  Realist toward the Anti-realist pole: it severs the assumption of a fixed referent.
- [O3_LINGUISTIC_SHIFT](/eos/operators/o3-linguistic-shift.md) operates on the Anti-realist pole:
  it treats truth-talk as scheme-relative and re-describes.
- The axiom [meaning emerges from transformations](/eos/axioms/meaning-from-transformation.md)
  encodes the Anti-realist lesson without abandoning discipline.

## Relations

This axis is refined by the Mind-dependent ↔ Mind-independent tension: realism is a claim about
truth, mind-independence a claim about existence — they usually travel together but can come
apart.
```

(The Mind-dependent ↔ Mind-independent mention is deliberately unlinked until Task 5 upgrades it —
same rule as Task 2.)

- [ ] **Step 2: Cluster index bullet.** Append to `philosophy/tensions/index.md`:

```markdown
* [Realism ↔ Anti-realism](/philosophy/tensions/realism-antirealism.md) - is truth correspondence to the world's own structure, or internal to our schemes?
```

- [ ] **Step 3: Back-links** (Kant has a `## Grounds` section — insert before it):

- `aristotle.md`: `He **anchors** the Realist pole of the [Realism ↔ Anti-realism tension](/philosophy/tensions/realism-antirealism.md).`
- `einstein.md`: `He **takes-position** on the Realist pole of the [Realism ↔ Anti-realism tension](/philosophy/tensions/realism-antirealism.md), against Bohr.`
- `bohr.md`: `He **takes-position** on the Anti-realist pole of the [Realism ↔ Anti-realism tension](/philosophy/tensions/realism-antirealism.md), against Einstein.`
- `kant.md`: `He **mediates** the [Realism ↔ Anti-realism tension](/philosophy/tensions/realism-antirealism.md): empirical realism inside transcendental idealism.`
- `putnam.md`: `He **mediates** the [Realism ↔ Anti-realism tension](/philosophy/tensions/realism-antirealism.md) with internal realism.`

- [ ] **Step 4: log.md** — insert directly under `## 2026-07-25`:

```markdown
* **Creation** — Added the Realism ↔ Anti-realism tension axis with positions (Aristotle, Einstein, Bohr, Kant, Putnam) and O5/O3/meaning-from-transformation mappings.
```

- [ ] **Step 5: Run bundle verification.** Expected: only `verification done`.

- [ ] **Step 6: Commit**

```bash
git add philosophy/tensions/realism-antirealism.md philosophy/tensions/index.md philosophy/ancient/aristotle.md philosophy/physics-of-reality/einstein.md philosophy/physics-of-reality/bohr.md philosophy/empiricism-kant/kant.md philosophy/nineteenth-twentieth/putnam.md log.md
git commit -m "feat(tensions): add the Realism ↔ Anti-realism axis

Truth-as-correspondence versus scheme-internal truth, carried into
physics by the Einstein-Bohr debate and mediated twice (Kant, Putnam);
mapped onto O5/O3 and the meaning-from-transformation axiom."
```

---

### Task 5: Mind-dependent ↔ Mind-independent

**Files:**
- Create: `philosophy/tensions/mind-independence.md`
- Modify: `philosophy/tensions/index.md`, `philosophy/tensions/realism-antirealism.md`, `philosophy/empiricism-kant/berkeley.md`, `philosophy/empiricism-kant/locke.md`, `philosophy/nineteenth-twentieth/husserl.md`, `philosophy/physics-of-reality/measurement-problem.md`, `log.md`

**Interfaces:**
- Consumes: Task 4's `realism-antirealism.md` (linked in Relations).
- Produces: `/philosophy/tensions/mind-independence.md`, resolving Task 4's pending link.

- [ ] **Step 1: Create the brick** with exactly this content:

```markdown
---
type: Philosophical Tension
title: Mind-dependent ↔ Mind-independent
description: Does reality exist independently of being perceived or known, or is mind woven into what there is?
tags: [tension, ontology, idealism, observation]
timestamp: 2026-07-25
---

# Mind-dependent ↔ Mind-independent

## The tension

Would the world still be there, just as it is, with no one to perceive it? The axis separates
those for whom mind is a latecomer inside an indifferent reality from those for whom reality is
constitutively tied to perception, consciousness, or measurement. Quantum mechanics reopened the
question at the level of experiment.

## Poles

- **Mind-independent** — reality's existence and character owe nothing to being perceived,
  conceived, or measured.
- **Mind-dependent** — to be is to be perceived, constituted, or registered; subtract every
  observer and the residue is indeterminate.

## Positions

- [Locke](/philosophy/empiricism-kant/locke.md) takes-position on the Mind-independent pole for
  primary qualities: extension and motion belong to bodies themselves.
- [Berkeley](/philosophy/empiricism-kant/berkeley.md) anchors the Mind-dependent pole: esse est
  percipi — the sensible world exists only in being perceived.
- [Husserl](/philosophy/nineteenth-twentieth/husserl.md) mediates the axis methodologically: he
  brackets the existence question to describe how objectivity is constituted for consciousness.
- [The Measurement Problem](/philosophy/physics-of-reality/measurement-problem.md) reopens the
  axis inside physics: whether observation merely reveals or partly determines outcomes is
  exactly what is unresolved.

## Operator mapping

- [O2_INTERNALIZATION](/eos/operators/o2-internalization.md) maps-onto the Mind-dependent pole in
  engineering form: it relocates a concept into a particular user's cognitive frame.
- [O1_FOUNDATION](/eos/operators/o1-foundation.md) supplies the working Mind-independent pole:
  shared anchors treated as there-for-everyone, for now.

## Relations

This axis refines the [Realism ↔ Anti-realism tension](/philosophy/tensions/realism-antirealism.md):
realism concerns truth, mind-independence concerns existence — related, not identical, questions.
```

- [ ] **Step 2: Cluster index bullet.** Append to `philosophy/tensions/index.md`:

```markdown
* [Mind-dependent ↔ Mind-independent](/philosophy/tensions/mind-independence.md) - would the world be there, just as it is, with no one to perceive it?
```

- [ ] **Step 3: Back-links:**

- `locke.md`: `He **takes-position** on the Mind-independent pole of the [Mind-dependent ↔ Mind-independent tension](/philosophy/tensions/mind-independence.md) for primary qualities.`
- `berkeley.md`: `He **anchors** the Mind-dependent pole of the [Mind-dependent ↔ Mind-independent tension](/philosophy/tensions/mind-independence.md).`
- `husserl.md`: `He **mediates** the [Mind-dependent ↔ Mind-independent tension](/philosophy/tensions/mind-independence.md) by bracketing the existence question.`
- `measurement-problem.md`: `It reopens the [Mind-dependent ↔ Mind-independent tension](/philosophy/tensions/mind-independence.md) inside physics.`

- [ ] **Step 3b: Upgrade the pending mention.** In `philosophy/tensions/realism-antirealism.md`, replace:

`refined by the Mind-dependent ↔ Mind-independent tension: realism`

with:

`refined by the [Mind-dependent ↔ Mind-independent tension](/philosophy/tensions/mind-independence.md): realism`

- [ ] **Step 4: log.md** — insert directly under `## 2026-07-25`:

```markdown
* **Creation** — Added the Mind-dependent ↔ Mind-independent tension axis with positions (Locke, Berkeley, Husserl, the Measurement Problem) and O2/O1 mappings.
```

- [ ] **Step 5: Run bundle verification.** Remaining BROKEN allowance: only `/philosophy/tensions/one-many.md` (until Task 6).

- [ ] **Step 6: Commit**

```bash
git add philosophy/tensions/mind-independence.md philosophy/tensions/index.md philosophy/tensions/realism-antirealism.md philosophy/empiricism-kant/berkeley.md philosophy/empiricism-kant/locke.md philosophy/nineteenth-twentieth/husserl.md philosophy/physics-of-reality/measurement-problem.md log.md
git commit -m "feat(tensions): add the Mind-dependent <-> Mind-independent axis

Existence-with-or-without-observers as its own axis, distinct from the
realism question it travels with; Berkeley to the measurement problem,
mapped onto O2 (internalization) and O1 (shared anchors)."
```

---

### Task 6: One ↔ Many

**Files:**
- Create: `philosophy/tensions/one-many.md`
- Modify: `philosophy/tensions/index.md`, `philosophy/tensions/being-becoming.md`, `philosophy/tensions/absolute-relational.md`, `philosophy/ancient/plotinus.md`, `philosophy/medieval-rationalist/spinoza.md`, `philosophy/cross-cultural/advaita-vedanta.md`, `philosophy/ancient/atomists.md`, `philosophy/medieval-rationalist/leibniz.md`, `philosophy/poststructuralist/deleuze.md`, `log.md`

**Interfaces:**
- Consumes: Tasks 2 and 3 link to this brick; creating it resolves their pending `/philosophy/tensions/one-many.md` links.
- Produces: `/philosophy/tensions/one-many.md`.

- [ ] **Step 1: Create the brick** with exactly this content:

```markdown
---
type: Philosophical Tension
title: One ↔ Many
description: Is reality ultimately a single unity or an irreducible plurality?
tags: [tension, ontology, unity, plurality]
timestamp: 2026-07-25
---

# One ↔ Many

## The tension

Behind every inventory of the world sits a counting question: is the plurality we experience
grounded in one reality, or is manyness itself fundamental? Monisms differ over what the One is;
pluralisms differ over what the many are — the axis persists through every answer.

## Poles

- **One** — plurality is derivative: emanation, modes, or appearance of a single reality.
- **Many** — plurality is fundamental: irreducible individuals, atoms, or differences.

## Positions

- [Plotinus](/philosophy/ancient/plotinus.md) anchors the One pole: all reality emanates from,
  and strains back toward, the One beyond being.
- [Spinoza](/philosophy/medieval-rationalist/spinoza.md) takes-position on the One pole: exactly
  one substance, God-or-Nature, of which all things are modes.
- [Advaita Vedānta](/philosophy/cross-cultural/advaita-vedanta.md) anchors the One pole outside
  the Western line: non-dual Brahman, with plurality as appearance.
- [The Atomists](/philosophy/ancient/atomists.md) anchor the Many pole: innumerable indivisible
  bodies in the void.
- [Leibniz](/philosophy/medieval-rationalist/leibniz.md) takes-position on the Many pole: an
  infinity of simple monads, each mirroring all the rest.
- [Deleuze](/philosophy/poststructuralist/deleuze.md) radicalizes the Many pole: difference and
  multiplicity as primary, with identity as an effect.

## Operator mapping

- [O1_FOUNDATION](/eos/operators/o1-foundation.md) maps-onto the One pole: it gathers a concept
  under a single stabilizing frame.
- [O4_RELATIONALIZATION](/eos/operators/o4-relationalization.md) maps-onto the Many pole: it
  renders a concept as a plurality of relations.

## Relations

This axis refines the [Being ↔ Becoming tension](/philosophy/tensions/being-becoming.md) — the
count of the real is a different question from its permanence — and completes the
[Absolute ↔ Relational tension](/philosophy/tensions/absolute-relational.md), which still owes an
answer to how many relata there are.
```

- [ ] **Step 2: Cluster index bullet.** Append to `philosophy/tensions/index.md`:

```markdown
* [One ↔ Many](/philosophy/tensions/one-many.md) - is plurality grounded in a single reality, or fundamental?
```

- [ ] **Step 3: Back-links** (Deleuze has a `## Grounds` section — insert before it):

- `plotinus.md`: `He **anchors** the One pole of the [One ↔ Many tension](/philosophy/tensions/one-many.md).`
- `spinoza.md`: `He **takes-position** on the One pole of the [One ↔ Many tension](/philosophy/tensions/one-many.md): one substance, infinitely many modes.`
- `advaita-vedanta.md`: `It **anchors** the One pole of the [One ↔ Many tension](/philosophy/tensions/one-many.md) outside the Western line.`
- `atomists.md`: `They **anchor** the Many pole of the [One ↔ Many tension](/philosophy/tensions/one-many.md).`
- `leibniz.md`: `He **takes-position** on the Many pole of the [One ↔ Many tension](/philosophy/tensions/one-many.md): an infinity of monads.`
- `deleuze.md`: `He **takes-position** on the Many pole of the [One ↔ Many tension](/philosophy/tensions/one-many.md), radicalized as difference without identity.`

- [ ] **Step 3b: Upgrade the pending mentions.** In `philosophy/tensions/being-becoming.md`, replace:

`refined by the One ↔ Many tension, which`

with:

`refined by the [One ↔ Many tension](/philosophy/tensions/one-many.md), which`

In `philosophy/tensions/absolute-relational.md`, replace:

`refined by the One ↔ Many tension — a fully`

with:

`refined by the [One ↔ Many tension](/philosophy/tensions/one-many.md) — a fully`

- [ ] **Step 4: log.md** — insert directly under `## 2026-07-25`:

```markdown
* **Creation** — Added the One ↔ Many tension axis with positions (Plotinus, Spinoza, Advaita Vedānta, the Atomists, Leibniz, Deleuze) and O1/O4 mappings; resolves the pending links from the Being ↔ Becoming and Absolute ↔ Relational bricks.
```

- [ ] **Step 5: Run bundle verification.** Expected: only `verification done` — this task must leave zero unlinked pending mentions (grep check: `grep -rn 'One ↔ Many tension,\? [—w]' philosophy/tensions/*.md` should show only linked forms).

- [ ] **Step 6: Commit**

```bash
git add philosophy/tensions/one-many.md philosophy/tensions/index.md philosophy/tensions/being-becoming.md philosophy/tensions/absolute-relational.md philosophy/ancient/plotinus.md philosophy/medieval-rationalist/spinoza.md philosophy/cross-cultural/advaita-vedanta.md philosophy/ancient/atomists.md philosophy/medieval-rationalist/leibniz.md philosophy/poststructuralist/deleuze.md log.md
git commit -m "feat(tensions): add the One <-> Many axis

The counting question as its own axis, from Plotinus and Advaita to the
Atomists and Deleuze; maps O1 (one frame) against O4 (many relations)
and closes the pending cross-links from the first two axes."
```

---

### Task 7: Testimony ↔ Observation

**Files:**
- Create: `philosophy/tensions/testimony-observation.md`
- Modify: `philosophy/tensions/index.md`, `philosophy/empiricism-kant/bacon.md`, `philosophy/empiricism-kant/hume.md`, `philosophy/empiricism-kant/reid.md`, `philosophy/nineteenth-twentieth/peirce.md`, `philosophy/poststructuralist/foucault.md`, `philosophy/poststructuralist/latour.md`, `philosophy/physics-of-reality/measurement-problem.md`, `log.md`

**Interfaces:**
- Consumes: Task 1's conventions.
- Produces: `/philosophy/tensions/testimony-observation.md` — the axis new to this bundle, surfaced from engineering practice.

- [ ] **Step 1: Create the brick** with exactly this content:

```markdown
---
type: Philosophical Tension
title: Testimony ↔ Observation
description: Is the real what is credibly asserted about the world, or what an instrument independently witnesses?
tags: [tension, epistemology, verification, instruments, trust]
timestamp: 2026-07-25
---

# Testimony ↔ Observation

## The tension

When report and instrument disagree, which is the world? One pole grounds knowledge in testimony —
what agents credibly assert about what they did and saw. The other grounds it in observation —
what a disciplined instrument witnesses regardless of anyone's account. The axis is ancient, but
engineering has made it concrete: systems that distrust self-report and install observation layers
(a kernel watching what a user actually changed, against what they claim they changed) re-enact
this dialectic as architecture. The unresolved twist: every observation layer must still *report*
its observations — compression from raw signal to semantic description re-admits interpretation at
exactly the point where testimony was expelled.

## Poles

- **Testimony** — knowledge of the world routes through trusting agents' reports; most of what
  anyone knows arrives this way.
- **Observation** — reports are defeasible; only what is independently witnessed, by disciplined
  perception or instrument, constrains what is real.

## Positions

- [Bacon](/philosophy/empiricism-kant/bacon.md) anchors the Observation pole: knowledge from
  disciplined experiment, against the idols of received authority.
- [Hume](/philosophy/empiricism-kant/hume.md) radicalizes the Observation pole: no testimony can
  outweigh uniform experience.
- [Reid](/philosophy/empiricism-kant/reid.md) opposes Hume from the Testimony pole: testimony is a
  default-trustworthy faculty, on a par with perception itself.
- [Peirce](/philosophy/nineteenth-twentieth/peirce.md) refines the Observation pole: the real is
  what inquiry converges on independently of what anybody happens to think.
- [Foucault](/philosophy/poststructuralist/foucault.md) destabilizes the axis: observation is
  never neutral — the observing apparatus produces the truths it claims to find.
- [Latour](/philosophy/poststructuralist/latour.md) refines Foucault's point for instruments:
  facts are constructed by chains of inscription devices, not read off the world.
- [The Measurement Problem](/philosophy/physics-of-reality/measurement-problem.md) marks the
  axis's physical limit: at the quantum scale, observation is participation.

## Operator mapping

- [O1_FOUNDATION](/eos/operators/o1-foundation.md) maps-onto the Observation pole in engineering
  form: installing an observation layer stabilizes a locally privileged frame that reasoning can
  push against.
- [O3_LINGUISTIC_SHIFT](/eos/operators/o3-linguistic-shift.md) operates inside every observer:
  compressing raw events into semantic descriptions is a linguistic shift, not a neutral relay.
- [O5_DE_REFERENTIALIZATION](/eos/operators/o5-de-referentialization.md), with the axiom
  [no privileged reference system exists](/eos/axioms/no-privileged-reference.md), keeps the pole
  honest: every observation report — even an instrument's — is itself an interpretation, revisable.

## Relations

This axis refines the
[Mind-dependent ↔ Mind-independent tension](/philosophy/tensions/mind-independence.md):
observation presupposes something there to witness, then asks who may speak for it. Unlike the
other axes it entered this graph from engineering practice — world-state and kernel-observation
architectures — rather than from the historical canon.
```

- [ ] **Step 2: Cluster index bullet.** Append to `philosophy/tensions/index.md`:

```markdown
* [Testimony ↔ Observation](/philosophy/tensions/testimony-observation.md) - when report and instrument disagree, which is the world?
```

- [ ] **Step 3: Back-links** (Foucault and Latour have `## Grounds` sections — insert before them):

- `bacon.md`: `He **anchors** the Observation pole of the [Testimony ↔ Observation tension](/philosophy/tensions/testimony-observation.md).`
- `hume.md`: `He **takes-position** on the Observation pole of the [Testimony ↔ Observation tension](/philosophy/tensions/testimony-observation.md): no testimony outweighs uniform experience.`
- `reid.md`: `He **takes-position** on the Testimony pole of the [Testimony ↔ Observation tension](/philosophy/tensions/testimony-observation.md), against Hume.`
- `peirce.md`: `He **takes-position** on the Observation pole of the [Testimony ↔ Observation tension](/philosophy/tensions/testimony-observation.md): the real is what inquiry converges on.`
- `foucault.md`: `He **destabilizes** the [Testimony ↔ Observation tension](/philosophy/tensions/testimony-observation.md): observation produces the truths it claims to find.`
- `latour.md`: `He **takes-position** on the [Testimony ↔ Observation tension](/philosophy/tensions/testimony-observation.md): facts are constructed by chains of inscription devices.`
- `measurement-problem.md`: `It marks the physical limit of the [Testimony ↔ Observation tension](/philosophy/tensions/testimony-observation.md): observation as participation.`

- [ ] **Step 4: log.md** — insert directly under `## 2026-07-25`:

```markdown
* **Creation** — Added the Testimony ↔ Observation tension axis (new to this graph, surfaced from world-state/kernel-observation engineering practice) with positions (Bacon, Hume, Reid, Peirce, Foucault, Latour, the Measurement Problem) and O1/O3/O5 mappings.
```

- [ ] **Step 5: Run bundle verification.** Expected: only `verification done`.

- [ ] **Step 6: Commit**

```bash
git add philosophy/tensions/testimony-observation.md philosophy/tensions/index.md philosophy/empiricism-kant/bacon.md philosophy/empiricism-kant/hume.md philosophy/empiricism-kant/reid.md philosophy/nineteenth-twentieth/peirce.md philosophy/poststructuralist/foucault.md philosophy/poststructuralist/latour.md philosophy/physics-of-reality/measurement-problem.md log.md
git commit -m "feat(tensions): add the Testimony <-> Observation axis

The one axis surfaced from engineering rather than the canon: report
versus instrument as sources of truth, Bacon through Latour to the
measurement problem, with the observer's own compression named as an O3
shift — the interpretive residue no observation layer expels."
```

---

### Task 8: Finalize — stats, roadmap, site build, assembly review

**Files:**
- Modify: `index.md` (stats line), `docs/ROADMAP.md`, `log.md`
- Read: the whole `philosophy/tensions/` cluster

**Interfaces:**
- Consumes: all six bricks.
- Produces: the finished layer.

- [ ] **Step 1: Stats line.** In `index.md`, replace:

```markdown
*75 concepts · 7 grounding thinkers · 6 operators · 3 axioms · 7 philosophy clusters*
```

with:

```markdown
*81 concepts · 7 grounding thinkers · 6 operators · 3 axioms · 8 philosophy clusters*
```

Verify the count first: `find eos philosophy -name '*.md' ! -name 'index.md' | wc -l` must print `81`.

- [ ] **Step 2: ROADMAP.** In `docs/ROADMAP.md`, change the Proposal B line from `- [ ] **Proposal B — "conceptual tensions" layer.**` to `- [x] **Proposal B — "conceptual tensions" layer.**` and append to the end of that bullet's text: ` (Shipped 2026-07-25: philosophy/tensions/ with 6 axes, including the new Testimony↔Observation axis from engineering practice.)`

- [ ] **Step 3: Assembly review.** Read all six tension bricks and the cluster index fresh. Check: every brick has the five conventional sections in order; every `## Positions` entry has a matching back-link sentence in the named thinker's Relations (spot-check at least one per axis); the cluster index lists all six in creation order; no brick claims to resolve or fill the "next step for philosophy" socket. Fix only real violations.

- [ ] **Step 4: Site build.** Run `cd tools/okf-to-astro && npm run build` — must complete without error and `grep -c 'Philosophical Tension' dist/graph.json` must print a number ≥ 6 (the new nodes are in the graph).

- [ ] **Step 5: log.md** — insert directly under `## 2026-07-25`:

```markdown
* **Update** — Closed out the tensions layer: stats line 75→81 concepts / 7→8 clusters, ROADMAP Proposal B ticked, site build verified with the new node type in the graph.
```

- [ ] **Step 6: Run bundle verification.** Expected: only `verification done`.

- [ ] **Step 7: Commit**

```bash
git add index.md docs/ROADMAP.md log.md
git commit -m "feat(philosophy): finalize the tensions layer

Stats line and cluster count updated per the AGENTS.md staleness guard,
ROADMAP Proposal B marked shipped, and the static-site build confirmed
to carry the new Philosophical Tension nodes into the graph."
```
