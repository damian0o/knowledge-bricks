# EOS Substrate and O6_ANCHORING Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make EOS aware of the substrate it runs on (an LLM). It gets a self-model node, for
agents and for people, and a new operator, O6_ANCHORING, that anchors world-claims in evidence
outside text.

**Architecture:** Two new OKF concepts in `eos/` (`substrate.md`, `operators/o6-anchoring.md`),
an O1 revision, grounding edges from Harnad and Peirce, and the chain changed to
`O1 ∘ O6 ∘ O4 ∘ O2 ∘ O5 ∘ O3` everywhere it is written. It is a markdown bundle, so the "tests"
are AGENTS.md's verification commands, targeted greps and the site build.

**Tech Stack:** OKF v0.1 markdown; `tools/okf-to-astro` (Astro, Node 22) for the build check.

**Spec:** `docs/superpowers/specs/2026-12-15-eos-substrate-anchoring-design.md` (read it first,
especially "Decisions from the builder check").

## Global Constraints

- New concept timestamps: `2026-12-15`. Frontmatter order: `type`, `title`, `description`, `tags`, `timestamp`.
- O6 is labelled everywhere as **a bundle extension, not part of ACA v5**, generated as a new operator class by O_META.
- O6 is a working discipline. It must NOT be presented as answering whether some ground is needed. That question stays open.
- Anchoring ≠ fixed ground: an anchor is local, revisable evidence produced outside the model's text. Re-reading one's own output or another model's agreement is not an anchor.
- New default chain, verbatim: `O1 ∘ O6 ∘ O4 ∘ O2 ∘ O5 ∘ O3`.
- New invariant, verbatim: **no claim about the state of the world without an anchor**. Unanchorable claims are marked as unanchored.
- Grounding thinkers 7 → 9 (Harnad, Peirce → O6). Operators 6 → 7. Concepts 100 → 102.
- Popper is cited by O6 but gets no back-link and no `## Grounds`.
- Do not touch the empty "next step for philosophy" socket. Do not push without the owner's go-ahead.

## Review Focus

- **A stale chain string left anywhere** (an old `O1 ∘ O4 ∘ O2 ∘ O5 ∘ O3`). Readers would see two
  defaults. Pinned by the grep in Task 1, Step 4.
- **O1 still claimed as the observation/perception operator** in the Testimony ↔ Observation or
  Embodied ↔ Symbolic mappings, which would make the bundle contradict itself. Pinned by the
  grep in Task 2, Step 3.
- **A grounding edge in one direction only** (Harnad/Peirce → O6 without O6 → them, or missing
  from either spine table). Pinned by the grep in Task 3, Step 3.
- **Text that reads as resolving the open grounding question.** The open question must stay
  explicit. Pinned by the grep in Task 4, Step 3.
- **Stale counts.** README still says "81 concepts"; root says 100. Pinned by the grep in
  Task 5, Step 2.

---

### Task 1: O6_ANCHORING operator and the new chain

**Files:**
- Create: `eos/operators/o6-anchoring.md` (type `EOS Operator`; sections `## Transformation`, `## Engineering mapping`, `## Philosophical grounding`, `## Composition rules`, `## Relations`)
- Modify: `eos/index.md` (operator list and the Configuration line), `eos/operators/index.md`, `eos/types/operator.md` ("five active operators" → six, list O6), `eos/types/configuration.md` (chain, gloss "Stabilize → anchor → map relations → …", invariant), `eos/operators/o2-internalization.md:27`, `o3-linguistic-shift.md:27`, `o4-relationalization.md:27`, `o-meta.md` (chain at :32, new pruning trigger "world-claims asserted without an anchor in the last 3 interactions", guardian of both invariants, may merge/split O6), `o5-de-referentialization.md` (`## Relations`: do not destabilize what has not been anchored), root `index.md` operator-chain path (insert `[O6](/eos/operators/o6-anchoring.md) →` after O1)

**Interfaces:**
- Produces: concept ID `eos/operators/o6-anchoring`; transformation line `O6_ANCHORING : C → C + evidence_anchor`; anchor kinds: execution output, test result, read of actual file or system state, measurement, human confirmation. Engineering mapping credits the World State / Kernel Truth idea to `docs/superpowers/specs/2026-07-26-reality-observation-kernel-truth-v4.2.md` (plain prose; `docs/` is outside the bundle, so no bundle link).
- Grounding section links Harnad (`/philosophy/mind-and-machine/harnad.md`) and Peirce (`/philosophy/nineteenth-twentieth/peirce.md`), and cites Popper (`/philosophy/nineteenth-twentieth/popper.md`) for "state what observation would refute the claim, then look".

- [ ] **Step 1:** Write `o6-anchoring.md` per the spec §2 and the Global Constraints, including a one-line "Bundle extension" note under Transformation.
- [ ] **Step 2:** Apply the chain and listing edits in the files above.
- [ ] **Step 3:** Run the two AGENTS.md verification loops. Expected: no output.
- [ ] **Step 4:** `grep -rn "O1 ∘ O4 ∘ O2" eos philosophy index.md README.md` → expected: no matches. `grep -rln "o6-anchoring" eos | wc -l` → expected ≥ 7.

### Task 2: Revise O1 and move the observation/perception mappings to O6

**Files:**
- Modify: `eos/operators/o1-foundation.md` (Transformation prose: O1 *constructs* a provisional frame; Engineering mapping: best practices enter as a starting point to be checked, not as truth; Composition rules: O6 follows O1 and checks the frame; Relations: "Followed by O6_ANCHORING, which tests the frame")
- Modify: `philosophy/tensions/testimony-observation.md` `## Operator mapping` (replace the O1 bullet with an O6 bullet mapping the Observation pole; O3 and O5 bullets unchanged)
- Modify: `philosophy/tensions/embodied-symbolic.md` `## Operator mapping` (replace the O1/Kant bullet with an O6 bullet: anchoring adds indices to symbols, without answering whether that is grounding)

- [ ] **Step 1:** Edit O1.
- [ ] **Step 2:** Edit the two tension mappings.
- [ ] **Step 3:** `grep -n "o1-foundation" philosophy/tensions/testimony-observation.md philosophy/tensions/embodied-symbolic.md` → expected: no matches. Both files must contain `o6-anchoring`. Other tensions' O1 mappings (being-becoming, one-many, mind-independence, compression-fidelity) stay as they are.
- [ ] **Step 4:** Run the AGENTS.md verification loops → no output.

### Task 3: Grounding spine (Harnad, Peirce → O6)

**Files:**
- Modify: `philosophy/mind-and-machine/harnad.md`, `philosophy/nineteenth-twentieth/peirce.md` (append `## Grounds` after `## Relations`, linking forward to O6, in the style of `wittgenstein.md`)
- Modify: `AGENTS.md` grounding table (+2 rows) and its type/layout notes if O6 needs mentioning; root `index.md` spine table (+2 rows) and the stats line → `*102 concepts · 9 grounding thinkers · 7 operators · 3 axioms · 10 philosophy clusters*`; `philosophy/index.md` and `philosophy/mind-and-machine/index.md` / `nineteenth-twentieth/index.md` bullets: add "*(grounds O6)*"

- [ ] **Step 1:** Add the `## Grounds` sections.
- [ ] **Step 2:** Update the tables and annotations.
- [ ] **Step 3:** `grep -c "o6-anchoring" philosophy/mind-and-machine/harnad.md philosophy/nineteenth-twentieth/peirce.md AGENTS.md index.md` → each ≥ 1. O6 must link to both thinkers (from Task 1).

### Task 4: Substrate node and the axiom line

**Files:**
- Create: `eos/substrate.md` (type `EOS Concept`; title "EOS Substrate — What the Operators Run On"; sections `## What EOS runs on`, `## Limits and counterweights` (the spec's table, with each "Named by" cell linking the axis or thinker brick and each "Countered by" cell linking the operator), `## Why the philosophy`, `## What it does NOT mean`, `## Relations`)
- Modify: `eos/axioms/no-fixed-grounding.md` `## What it does NOT mean` (+1 sentence: an anchor from O6 is constructed, local, revisable evidence, not a fixed ground; whether some ground is needed anyway stays open, see the Embodied ↔ Symbolic axis)
- Modify: `eos/index.md` (`## System` → add the substrate line)

- [ ] **Step 1:** Write `substrate.md`. Keep the "What it does NOT mean" section to: no claim that LLMs cannot reason, no claim that anchoring restores a fixed ground, no claims about inner experience, and the open question left open.
- [ ] **Step 2:** Edit the axiom and the EOS index.
- [ ] **Step 3:** `grep -n "open" eos/substrate.md eos/axioms/no-fixed-grounding.md` shows the open-question sentence in both. `grep -rn -i "resolves\|answers whether" eos/substrate.md eos/operators/o6-anchoring.md` → no matches.
- [ ] **Step 4:** Run the AGENTS.md verification loops → no output.

### Task 5: Human entry point, housekeeping, build, commit

**Files:**
- Modify: root `index.md` ("Start here — four ways in" → "five ways in"; new bullet **"If you work with AI agents."** → substrate → O6 → Embodied ↔ Symbolic → Compression ↔ Fidelity, with one line on why: each operator answers a limit of the model that runs it)
- Modify: `README.md` (fix the stale stats line to match root; add one line pointing to `eos/substrate.md` for people working with AI agents)
- Modify: `AGENTS.md` (EOS layout: `operators/  O1_FOUNDATION … O5, O6_ANCHORING (bundle extension), O_META`; `substrate.md` line; EOS Concept row → `eos/dynamics.md`, `eos/substrate.md`)
- Modify: `log.md` (2026-12-15 entries: O6 creation, substrate creation, O1 revision + mapping moves, spine/stats update), `docs/ROADMAP.md` (tick "Decide how this layer connects to EOS itself")

- [ ] **Step 1:** Make the edits.
- [ ] **Step 2:** `grep -n "concepts ·" index.md README.md` → both lines identical, `102 concepts · 9 grounding thinkers · 7 operators`. `find eos philosophy -name '*.md' ! -name index.md | wc -l` → `102`.
- [ ] **Step 3:** Run the AGENTS.md verification loops → no output. `cd tools/okf-to-astro && npm run build` → "Complete!", and `src/data/graph.json` contains nodes `eos/substrate` and `eos/operators/o6-anchoring`.
- [ ] **Step 4:** Commit on `main`. Message: `feat(eos): add substrate self-model and O6_ANCHORING operator`, with a why-body and no AI annotations. Do not push until the owner says so.
