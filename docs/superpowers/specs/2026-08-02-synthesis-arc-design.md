# Design: The Synthesis "Arc" Brick (ROADMAP Proposal C)

**Date:** 2026-08-02
**Status:** Approved (brainstormed 2026-08-01/02)
**Format:** One new OKF concept + integration edits, per AGENTS.md conventions

## What is being built

One new concept node, `philosophy/arc.md` (ID `philosophy/arc`), that reads the whole
knowledge graph as a single story — grounds for reality proposed, relocated, and dissolved —
and names the three EOS axioms as that story's inheritance. It is the 82nd concept and the
sole member of a new node type, **`Synthesis`** (precedent: `EOS Concept` → the single file
`eos/dynamics.md`).

## Decisions (settled during brainstorming)

1. **Stance: self-aware reading.** The brick asserts the stability→destabilization arc AND
   explicitly applies the bundle's third axiom to itself: it names itself as one
   stabilization of the graph's meaning — local, revisable, not privileged. The
   self-reference is a feature: the brick demonstrates the system it summarizes.
1. **Home and type: `philosophy/arc.md`, `type: Synthesis`.** A single file at the top of
   the philosophy tree — not inside any era cluster, because it reads all of them. New
   one-member type-table row.
1. **Link policy: one-way, curated anchors.** The arc links outward only, to the ~15–20
   load-bearing nodes that carry the story. Documented as one-way by design (precedent:
   tension→operator links). No backlinks are added to mentioned bricks; the site's
   auto-generated backlinks panel covers discovery.
1. **Ending: at the socket.** The final section walks up to the deliberately-empty
   "next step for philosophy to resolve" socket and stops, noting that narrating an answer
   would be an unearned stabilization. It points at the socket; it does not touch it.
1. **Structure: movement-structured** (by what happens, not when). Chronological and
   operator-structured alternatives were considered and rejected (the first retells the
   cluster indexes; the second forces history into five boxes and duplicates the grounding
   table).

## The brick

### Frontmatter

```yaml
type: Synthesis
title: The Arc — Grounds Sought, Relocated, Dissolved
description: The graph read as one story — every proposed ground for reality was relocated and then dissolved, and the EOS axioms are what survived.
tags: [synthesis, arc, stability, destabilization, meta]
timestamp: <ship date, ISO>
```

### Section conventions for `Synthesis` (added to AGENTS.md)

- `## The reading` — what this node is: the graph read as one story, with the self-aware
  caveat stated up front (this reading is itself a local, revisable stabilization per
  the axioms it ends in).
- `## The movements` — the story, in three movements (below).
- `## The inheritance` — the three axioms as what survived the arc.
- `## The empty socket` — where the story stops; names the socket, never fills it.
- `## Relations` — how this node relates to the graph it reads (reads / synthesizes
  edges; note that arc links are one-way by design).

### The movements (content sketch)

- **Grounds proposed** — each era installs an unconditioned ground: Parmenides' Being,
  Plato's Forms, Augustine's God, Spinoza's substance. Anchors: parmenides, plato,
  augustine, spinoza.
- **Grounds relocated** — the ground survives by retreating: Kant moves it into the
  subject, Wittgenstein into language-games, Quine and Latour into webs and networks.
  Anchors: kant, wittgenstein, quine, latour.
- **Grounds dissolved** — Nietzsche, Foucault, and Derrida dissolve the last retreats;
  physics runs the same arc empirically (Newton's absolute stage → the measurement
  problem); Nāgārjuna and dependent origination reach the endpoint from outside the
  Western line, ~1,800 years early. The tensions cluster names the axes the whole
  movement ran along (link the tensions cluster index, not each axis). Anchors:
  nietzsche, foucault, derrida, newton, measurement-problem, nagarjuna,
  dependent-origination, tensions index.
- **Inheritance section anchors:** the three axiom bricks. **Socket section:** no links
  into an empty position (nothing exists to link); may reference log.md convention prose.

Total outbound anchors: ~18–20. Every link must resolve (no new targets are created).

## Integration edits (same commit series as the brick)

1. **AGENTS.md**: type-table row `| Synthesis | philosophy/arc.md |`; Synthesis section
   conventions after the tension conventions; a note in the linking model that arc edges
   are one-way by design (alongside the tension→operator note).
1. **philosophy/index.md**: a `## Synthesis` section with the arc's bullet, placed after
   `## Tensions` and before `## Cross-Cultural & Non-Western`.
1. **Root `index.md`**: the "long arc" entry in *Start here — four ways in* gets a pointer
   to `/philosophy/arc.md` as the written-out version of that path; stats line 81→82
   concepts (verify with the find|wc count first). Cluster count stays 8 (arc is a file,
   not a cluster).
1. **log.md**: Creation entry under the ship date.
1. **docs/ROADMAP.md**: tick Proposal C with ship date.
1. **Site build**: `npm run build` passes; `grep -c 'Synthesis' dist/graph.json` prints
   ≥ 1 (the node and its type reached the graph).

## Hard constraints (must never)

- **Never fill the socket**: no candidate answers, no "possible directions" menu, no
  content occupying the "next step for philosophy to resolve" position.
- **Never claim the privileged reading**: the self-aware framing is mandatory, not
  decorative.
- **No backlinks** added to mentioned bricks for this feature.
- **Accuracy discipline**: every historical characterization in the movements must be
  consistent with the corrected post-accuracy-pass bricks (e.g. no "Bell proves
  nonlocality", no Bacon→Hobbes lineage, Hume's maxim in conditional form).

## Verification

The bundle's two standard checks (type frontmatter + link resolution) after every commit;
the site build check at the end. Expected: only `verification done`, build success, the
Synthesis node present in `dist/graph.json`.

## Out of scope

- No changes to eos/ files (one-way rule).
- No new reading paths, no changes to the four existing ones beyond the single pointer.
- No graph-viewer styling for the new type (the builder accepts any type string; styling
  is a separate roadmap concern if wanted).
