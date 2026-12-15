# Design: EOS knows its substrate — the Substrate node and O6_ANCHORING

**Date:** 2026-12-15
**Status:** Approved 2026-12-15 (owner accepted the design and the three builder-check decisions)
**Format:** Two new OKF concepts in `eos/` plus integration edits, per AGENTS.md conventions

## Intent and the why

EOS is the reasoning discipline of an AI agent, and that agent is a large language model. Until
now the bundle never said so. The new AI layer (`mind-and-machine/`, `information/`, the
Embodied ↔ Symbolic and Compression ↔ Fidelity axes) describes exactly the substrate EOS runs
on, but EOS itself does not link to it.

The owner's intent, in their words, paraphrased:

- **For agents:** an agent running EOS should be able to connect EOS to the basis of its own
  operation. It should not operate on words alone. It should be able to *anchor* its reasoning,
  and through that, recognize its own limits.
- **For people:** EOS is also for humans. From the fact that the agent is an LLM, a person
  should be able to work out *why* EOS needs these concepts and this philosophy at all.

Both readings rest on one idea: each part of EOS is a counterweight to a specific weakness of
the substrate. The philosophy explains the weakness, and the operator is the discipline that
answers it.

## Goals

1. A single EOS node that states what EOS runs on, lists the substrate's limits, and for each
   limit names (a) the tension axis that explains it and (b) the operator that counters it.
   Readable by an agent as a self-model, and by a person as the answer to "why all this
   philosophy?"
2. A new operator that turns limit-awareness into behaviour: anchoring claims about the world
   in evidence that is not more text.
3. A clear entry point for humans from the bundle root.

## Non-goals

- No change to the three axioms' statements.
- No filling of the empty "next step for philosophy to resolve" socket.
- No claims about LLM inner experience or consciousness. The node describes the training
  objective, the inputs and the documented failure modes, nothing more.
- No change to the philosophy layer beyond grounding back-links and operator mappings.

## Anti-goals (would be a failure even if it technically works)

- **Anchoring presented as a return to fixed grounding.** That would contradict the first
  axiom. An anchor is local, revisable evidence: constructed stability, which the axiom already
  allows.
- **The limits list as a disclaimer.** It must be operational: every limit points to something
  the agent does about it.
- **Text-only anchoring.** "I re-read my reasoning" or "another model agreed" does not count as
  an anchor. An anchor must reach outside the model's own text: execution, measurement,
  observation, or a human with access to the world.

## Approaches considered

- **A. Self-description only** (`eos/substrate.md`). Cheap, but it leaves awareness without
  action. The agent reads about its limits and nothing binds it to act.
- **B. Anchoring operator only** (O6). It changes behaviour, but without the self-description
  the rule looks arbitrary to agents and to people.
- **C. Both (chosen).** The self-description says what is missing and why; the operator is how
  the agent supplies it. The owner chose C, with the self-description written for both
  audiences.

## The design

### 1. `eos/substrate.md` — type `EOS Concept`

Precedent: `eos/dynamics.md`, the other single-file EOS Concept. Title:
**"EOS Substrate — What the Operators Run On"**. Sections:

- `## What EOS runs on` — the agent is a large language model: it was pretrained to predict the
  next token of human text, it learns the world as the distribution of discourse, and it has no
  sensorimotor contact with what it describes. Links:
  [large language models](/philosophy/mind-and-machine/large-language-models.md).
- `## Limits and counterweights` — a table, the core of the node:

  | Limit of the substrate | Named by | Countered by |
  |---|---|---|
  | Symbols tied only to other symbols | Embodied ↔ Symbolic (Harnad) | O6_ANCHORING |
  | Knows the world only through testimony | Testimony ↔ Observation | O6_ANCHORING, O1 |
  | Drifts toward the statistical mean; "best practice" is the most frequent pattern, not the truth | Compression ↔ Fidelity | O5 |
  | Fluent text can pass for understanding (compressible vs compressive) | Compression ↔ Fidelity (Popper) | O6 (risky prediction), O5 |
  | Text with no speaker; meaning borrowed from interpreters | Embodied ↔ Symbolic (Harnad, Menard via Borges) | O2 (the user supplies intent) |
  | Same word, different practice | Wittgenstein (language-games) | O3 |
  | Treats concepts as isolated tokens | Quine / Latour | O4 |
  | Vagueness before, rationalization after (postdiction) | Popper | O6 (commit to a checkable prediction first) |

  Wording is checked against the actual bricks when writing.
- `## Why the philosophy` — for human readers, short: each tradition the operators are grounded
  in diagnosed one of these limits long before LLMs existed. The philosophy is the diagnosis,
  not decoration.
- `## What it does NOT mean` — it does not say LLMs cannot reason, and it does not say anchoring
  restores a fixed ground. It is a self-model, revisable like everything else in EOS.
- `## Relations` — links to the axes and to O6. The axis→EOS links already exist one-way. The
  substrate node links to the axes; the axes do not need to link back (same policy as
  tension→operator).

### 2. `eos/operators/o6-anchoring.md` — type `EOS Operator`

Standard operator sections.

- `## Transformation` — `O6_ANCHORING : C → C + evidence_anchor`. It attaches to a concept or
  claim a piece of evidence produced outside the model's text: execution output, a test result,
  a read of the actual file or system state, a measurement, or a human confirmation.
- `## Engineering mapping` — run it, don't recite it: execute the test, read the file instead of
  recalling it, check the version, query the system (the World State / Kernel Truth idea).
  Before claiming a fix works, state what observation would show it doesn't, then look.
- `## Philosophical grounding` — grounded in
  [Harnad](/philosophy/mind-and-machine/harnad.md) (symbols must reach outside symbols) and
  [Peirce](/philosophy/nineteenth-twentieth/peirce.md) (an index signifies by a real connection,
  a symbol only by convention: anchoring adds indices). It also cites
  [Popper](/philosophy/nineteenth-twentieth/popper.md) for the composition rule (risky
  prediction before observation). Popper is a supporting reference, not a grounding thinker.
- `## Composition rules` — the new invariant: **no claim about the state of the world without an
  anchor.** Where anchoring is impossible, the claim must be marked as unanchored rather than
  silently asserted. The default chain becomes `O1 ∘ O6 ∘ O4 ∘ O2 ∘ O5 ∘ O3`. O1 names the
  stable frame, and O6 checks that frame against reality before anything is built on it. The
  chain has depth 6, so it does not trigger O_META's depth-over-6 optimization.
- `## Relations` — follows O1; guards O5 (do not destabilize what you have not checked); O_META
  becomes guardian of the new invariant as well.

### 3. Integration edits

- **Grounding spine:** Harnad and Peirce get `## Grounds` sections and forward links; O6 links
  back. The AGENTS.md grounding table, the root `index.md` spine table and the stats line all
  change: 7 → 9 grounding thinkers, 6 → 7 operators.
- **EOS hub and types:** list O6 in `eos/index.md`, `eos/operators/index.md` and
  `eos/types/operator.md`. Update the chain in `eos/types/configuration.md`, the root index
  "operator chain" path, and the chain mentions in O1, O2 and O_META.
- **O_META:** add a pruning trigger, "world-claims asserted without an anchor in the last 3
  interactions", mirroring the existing O5-without-O1 trigger.
- **First axiom:** add one line to `## What it does NOT mean`: anchoring is constructed, local
  evidence, not a fixed ground.
- **Operator mappings (one-way):** add O6 to the Embodied ↔ Symbolic and Testimony ↔
  Observation axes.
- **Human entry point:** add a fifth path to the root `index.md` section "Start here — four
  ways in" (renamed to five): *"If you work with AI agents"* → substrate → O6 → the two axes.
  The README gets one line.
- **Housekeeping:** AGENTS.md layout and type tables, `log.md`, ROADMAP (tick "connect the AI
  layer to EOS").

## Decisions from the builder check (owner-approved)

1. **O6 is a working discipline, not an answer.** The Embodied ↔ Symbolic axis keeps its open
   question: is some ground needed anyway? O6 says the agent anchors because without it it errs.
   Whether that is grounding in Harnad's sense or only better calibration stays open, like the
   empty socket. The axiom's new line, the substrate node's "What it does NOT mean" and O6's
   grounding section all keep this tone.
2. **O6 is a bundle extension, not part of ACA v5.** It is marked as such everywhere and framed as
   a new operator class generated by O_META ("generate new operator class when a stable emergent
   pattern is detected"): EOS extending itself by its own rule. The World State / Kernel Truth
   idea is credited to the July 2026 v4.2 spec in `docs/superpowers/specs/`, not to ACA.
3. **O1 is revised, not just supplemented.** The roles separate:
   - O1 *constructs* the frame. Best practices enter it as a starting point to be checked, not
     as truth.
   - O6 *checks* that frame against reality.

   The O1 mappings in the Testimony ↔ Observation axis (Observation pole) and the Embodied ↔
   Symbolic axis (perception supplies content) move to O6. O1 keeps a mapping only where it
   genuinely constructs a frame. This widens the non-goal on philosophy-layer edits to include
   these two mapping rewrites.

Builder's calls: update the chain mentions in O3 and O4 as well; Popper gets no back-link to O6
(he is a supporting reference, not a grounding thinker).

## Constraints

- OKF rules and the AGENTS.md checklist; verification commands must pass, and the site must
  build.
- New philosophy claims (Peirce's index, Harnad) were already verified on 2026-12-15 and are
  reused, not extended.
- Commit and push only on the owner's go-ahead.

## Left to the builder

- Exact prose of every section, within the limits above.
- The final wording of each table row, checked against the bricks it links.
- Whether `eos/operators/index.md` needs a short note on the new invariant.
