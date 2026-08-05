# Synthesis Arc Brick (Proposal C) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship ROADMAP Proposal C — one new `Synthesis`-type concept at `philosophy/arc.md` that reads the whole graph as the grounds-proposed → relocated → dissolved story, names the EOS axioms as its inheritance, and stops at the empty "next step" socket.

**Architecture:** Task 1 adds the `Synthesis` conventions to AGENTS.md; Task 2 authors the brick with exactly 20 one-way anchor links and wires the two indexes + stats; Task 3 finalizes (ROADMAP tick, assembly review, site build). Each task is one commit with its `log.md` bullet, verified by the bundle's two shell checks.

**Tech Stack:** Markdown, OKF v0.1 conventions (AGENTS.md), zsh/awk/grep verification, git Conventional Commits. The Astro builder accepts any `type` string; Task 3 confirms with a build.

## Global Constraints

- Work on `main`. Commit messages: Conventional Commits, **no AI-tool annotations of any kind**.
- New concept frontmatter order: `type`, `title`, `description`, `tags`, `timestamp: 2026-08-04`.
- Links bundle-relative `[text](/path/file.md)`, leading slash, `.md` suffix, only to files that exist.
- **Arc links are one-way**: do NOT add any backlink or new sentence to any brick the arc mentions.
- **Do not modify any file under `eos/`** (linking *to* them is fine).
- **Do not fill the empty socket**: no candidate answers or "possible directions" anywhere in the brick.
- Historical claims must match the post-accuracy-pass bricks (e.g. Hume's maxim conditional, no "Bell proves nonlocality").
- Each task inserts its `log.md` bullet directly under a `## 2026-08-04` heading (Task 1 creates the heading above `## 2026-07-31`).
- After every task, run the bundle verification (Task 1 Step 4); expected output: only `verification done`.

---

### Task 1: Synthesis conventions in AGENTS.md

**Files:**
- Modify: `AGENTS.md` (type table, brick conventions, linking model)
- Modify: `log.md`

**Interfaces:**
- Produces: the `Synthesis` type row, section conventions, and one-way arc-edge rule that Task 2's brick follows; the `## 2026-08-04` log heading Tasks 2–3 insert under.

- [ ] **Step 1: AGENTS.md — type table.** Add a final row to the "Concept types in this bundle" table:

```markdown
| `Synthesis`                      | `philosophy/arc.md`    |
```

- [ ] **Step 2: AGENTS.md — section conventions.** After the paragraph beginning `**Philosophical Tension** sections:` add:

```markdown
**Synthesis** sections: `## The reading`, `## The movements`, `## The inheritance`,
`## The empty socket`, `## Relations`.
```

- [ ] **Step 3: AGENTS.md — linking model.** At the end of the "### Tension edges (the dialectical axes)" section, add:

```markdown

### Arc edges (the synthesis node)

The `Synthesis` node (`philosophy/arc.md`) reads the whole graph and links outward to ~20
curated anchors. Arc edges are **one-way by design** — mentioned bricks do not link back.
```

- [ ] **Step 4: log.md.** Create the date heading above `## 2026-07-31`:

```markdown
## 2026-08-04

* **Update** — Defined the `Synthesis` node type (Proposal C) in AGENTS.md: type-table row, section conventions, and the one-way arc-edge rule.

```

- [ ] **Step 5: Run bundle verification** (from repo root):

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

- [ ] **Step 6: Commit**

```bash
git add AGENTS.md log.md
git commit -m "docs(agents): define the Synthesis node type

Opens ROADMAP Proposal C: one node that reads the whole graph as a
story. Establishes the type-table row, the five section conventions,
and the one-way arc-edge rule before the brick itself is authored."
```

---

### Task 2: The arc brick + index wiring + stats

**Files:**
- Create: `philosophy/arc.md`
- Modify: `philosophy/index.md`, `index.md` (stats line + long-arc pointer), `log.md`

**Interfaces:**
- Consumes: Task 1's conventions.
- Produces: `/philosophy/arc.md` (the 82nd concept), which Task 3 reviews and builds.

- [ ] **Step 1: Create `philosophy/arc.md`** with exactly this content:

```markdown
---
type: Synthesis
title: The Arc — Grounds Sought, Relocated, Dissolved
description: The graph read as one story — every proposed ground for reality was relocated and then dissolved, and the EOS axioms are what survived.
tags: [synthesis, arc, stability, destabilization, meta]
timestamp: 2026-08-04
---

# The Arc — Grounds Sought, Relocated, Dissolved

## The reading

This node reads the whole graph as one story: every era proposes an unconditioned ground
for reality; each ground survives critique by retreating; the retreats run out; what
remains is a discipline for reasoning without one. The reading is itself a move in the
system it describes — one stabilization of the graph's meaning, local and revisable, with
no claim to be the privileged traversal: the graph's own axioms deny that any exists.

## The movements

**Grounds proposed.** Western metaphysics opens by installing something unconditioned.
[Parmenides](/philosophy/ancient/parmenides.md) names Being — one, changeless, complete.
[Plato](/philosophy/ancient/plato.md) raises unchanging Forms above the flux.
[Augustine](/philosophy/medieval-rationalist/augustine.md) re-grounds the Forms in the mind
of an eternal God. [Spinoza](/philosophy/medieval-rationalist/spinoza.md) compresses God and
Nature into one self-caused substance. Each proposal fixes a point no argument is supposed
to move.

**Grounds relocated.** Critique does not abolish the ground; the ground survives by
retreating. [Kant](/philosophy/empiricism-kant/kant.md) moves it out of the world and into
the subject — stability becomes the precondition of experience rather than a property of
things. [Wittgenstein](/philosophy/nineteenth-twentieth/wittgenstein.md) moves it into
language-games — meaning is use inside a practice, with no anchor beneath the practice.
[Quine](/philosophy/nineteenth-twentieth/quine.md) and
[Latour](/philosophy/poststructuralist/latour.md) distribute it across webs — of belief, of
actors — where nothing holds alone and everything holds together.

**Grounds dissolved.** The last retreats are then dissolved.
[Nietzsche](/philosophy/nineteenth-twentieth/nietzsche.md) declares the "true world" a
fable — interpretation goes all the way down.
[Foucault](/philosophy/poststructuralist/foucault.md) shows the apparatus of truth producing
what it claims to find; [Derrida](/philosophy/poststructuralist/derrida.md) lets différance
defer every final settling of sense. Physics runs the same arc empirically:
[Newton](/philosophy/physics-of-reality/newton.md)'s absolute stage is dismantled by
relativity, and the
[measurement problem](/philosophy/physics-of-reality/measurement-problem.md) leaves
reality's observer-independence an open experimental question. And the endpoint had been
reached before, from outside the Western line:
[dependent origination](/philosophy/cross-cultural/dependent-origination.md) and
[Nāgārjuna](/philosophy/cross-cultural/nagarjuna.md)'s emptiness deny intrinsic existence
some eighteen centuries before deconstruction. The
[tensions](/philosophy/tensions/index.md) cluster names the axes all of this moved along.

## The inheritance

EOS does not resolve the arc; it inherits it as discipline.
[Concepts have no fixed grounding](/eos/axioms/no-fixed-grounding.md) is the lesson of the
dissolutions. [Meaning emerges from transformations](/eos/axioms/meaning-from-transformation.md)
is the lesson of the relocations: what a concept means is what can be done with it.
[No privileged reference system exists](/eos/axioms/no-privileged-reference.md) is the
lesson of the whole sequence: every stabilization is local and revisable. The operators put
the inheritance to work — stabilize first, then relate, internalize, dissolve, re-describe;
grounding before questioning, always.

## The empty socket

Every era in this story filled one position: the ground of the real. Being, the Forms, God,
substance, the transcendental subject, language, power, différance, the wavefunction — each
occupant was destabilized by what came after. The position itself remains, and in this
bundle it is deliberately empty: the "next step for philosophy to resolve." The arc stops at
its edge. Writing an occupant into it here would be one more stabilization, asserted rather
than earned — precisely the move the inheritance warns against. The socket stays open;
filling it requires an explicit decision, recorded in the change log.

## Relations

Reading, not replacing: the era clusters and their indexes remain the graph's ground truth;
this node **synthesizes** them. [EOS System Dynamics](/eos/dynamics.md) states the same
shape — local stability inside global drift — as system design rather than history. Arc
links are one-way by design; mentioned bricks do not link back.
```

- [ ] **Step 2: `philosophy/index.md`** — insert after the `## Tensions` section's bullet, before `## Cross-Cultural & Non-Western`:

```markdown
## Synthesis
* [The Arc](/philosophy/arc.md) - the graph read as one story: grounds proposed → relocated → dissolved, with the EOS axioms as the inheritance

```

- [ ] **Step 3: Root `index.md` — long-arc pointer.** In the "Start here — four ways in" section, the first bullet ends `— the stability→destabilization story the
  whole graph tells.` Replace that ending with:

```markdown
— the stability→destabilization story the
  whole graph tells, written out in full as [The Arc](/philosophy/arc.md).
```

- [ ] **Step 4: Root `index.md` — stats line.** Verify the count first:

```sh
find eos philosophy -name '*.md' ! -name 'index.md' | wc -l
```

Expected: `82`. Then replace:

```markdown
*81 concepts · 7 grounding thinkers · 6 operators · 3 axioms · 8 philosophy clusters*
```

with:

```markdown
*82 concepts · 7 grounding thinkers · 6 operators · 3 axioms · 8 philosophy clusters*
```

(Cluster count stays 8 — the arc is a file, not a cluster.)

- [ ] **Step 5: log.md** — insert directly under `## 2026-08-04`:

```markdown
* **Creation** — Added the Synthesis arc brick (`philosophy/arc.md`): the graph read as grounds proposed → relocated → dissolved, with the three EOS axioms as inheritance; 20 one-way anchor links; ends at, and does not fill, the empty next-step socket. Stats 81→82 concepts.
```

- [ ] **Step 6: Run bundle verification** (Task 1 Step 5). Expected: only `verification done`. Also confirm the anchor count:

```sh
grep -oE '\]\(/[A-Za-z0-9_./-]+\.md\)' philosophy/arc.md | wc -l
```

Expected: `20`.

- [ ] **Step 7: Commit**

```bash
git add philosophy/arc.md philosophy/index.md index.md log.md
git commit -m "feat(philosophy): add the Synthesis arc brick (Proposal C)

Reads the whole graph as one story - grounds proposed, relocated,
dissolved - with physics and the non-Western line as parallel routes,
names the three axioms as the inheritance, and stops at the edge of
the deliberately empty next-step socket. Self-aware by design: the
brick marks its own reading as local and revisable."
```

---

### Task 3: Finalize — ROADMAP, assembly review, site build

**Files:**
- Modify: `docs/ROADMAP.md`, `log.md`
- Read: `philosophy/arc.md`, `AGENTS.md`

**Interfaces:**
- Consumes: Tasks 1–2.
- Produces: the shipped feature.

- [ ] **Step 1: ROADMAP.** In `docs/ROADMAP.md`, change `- [ ] **Proposal C — synthesis "arc" brick.**` to `- [x] **Proposal C — synthesis "arc" brick.**` and append to the end of that bullet's text: ` (Shipped 2026-08-04: philosophy/arc.md, type Synthesis, 20 one-way anchors, socket untouched.)`

- [ ] **Step 2: Assembly review.** Read `philosophy/arc.md` fresh and check against the spec's hard constraints: five sections in conventional order; exactly the self-aware framing in `## The reading`; no content occupying the socket (no candidate answers anywhere); no eos/ file modified (`git status` shows none); no backlinks added to mentioned bricks; historical glosses consistent with the accuracy pass (spot-check: no flat "Bell proves nonlocality", Hume absent or conditional, no Bacon→Hobbes lineage). Fix only real violations.

- [ ] **Step 3: Site build.**

```sh
cd tools/okf-to-astro && npm run build && grep -c 'Synthesis' dist/graph.json; cd ../..
```

Expected: build completes without error; grep prints ≥ 1.

- [ ] **Step 4: log.md** — insert directly under `## 2026-08-04`:

```markdown
* **Update** — Closed out Proposal C: ROADMAP ticked, assembly review passed, site build verified with the Synthesis node in the graph.
```

- [ ] **Step 5: Run bundle verification.** Expected: only `verification done`.

- [ ] **Step 6: Commit**

```bash
git add docs/ROADMAP.md log.md
git commit -m "feat(philosophy): finalize the synthesis arc

ROADMAP Proposal C marked shipped, assembly review confirmed the
socket stays empty and no backlinks were introduced, and the static
site build carries the Synthesis node into the graph."
```
