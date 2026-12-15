# knowledge-bricks — Roadmap / Future Plans

_Last updated: 2026-12-15_

A running list of where this project could go next. Not a commitment — a menu of
the highest-value moves, grouped by theme. Tick items as they ship; add new ideas freely.

## Current state (done)
- OKF v0.1 bundle: **102 concepts**. EOS (7 operators incl. the O6_ANCHORING bundle extension,
  3 axioms, types, dynamics, substrate) + a philosophy graph of conceptions of reality across 10
  clusters (ancient → quantum, cross-cultural, mind-and-machine, information) and a tensions layer.
- 9 operator-grounding thinkers + cross-cultural antecedents (Nāgārjuna → no-fixed-grounding,
  dependent origination → O4) wired as a bidirectional grounding spine.
- `tools/okf-to-astro/` builder → static site with a typed interactive knowledge graph.
- Live on GitHub Pages: **https://damian0o.github.io/knowledge-bricks/** ; CI auto-deploys
  `main` → `gh-pages` on every push (Astro build, Node 22, checkout/setup-node v5).

## Polish (quick wins)
- [x] **README.md** at repo root — what an OKF bundle is, the EOS↔philosophy idea, the live
  link, how to run the builder. (The GitHub landing page is currently bare. Highest priority.)
  (Shipped 2026-07-27.)
- [x] Repo description + topics on GitHub for discoverability. (Set 2026-07-27.)
- [ ] Graph UX: mobile layout, label-collision handling, maybe a minimap.
- [ ] Concept pages render their H1 twice (frontmatter title + body H1) for tension/arc bricks — fix once, bundle-wide (drop body H1s or strip in the builder).

## Content (deepen the philosophy)
- [x] **Proposal B — "conceptual tensions" layer.** New node type `Philosophical Tension` for
  recurring dialectics (Being↔Becoming, Absolute↔Relational, Realism↔Anti-realism,
  Mind-dependent↔Mind-independent, One↔Many). Thinkers link to the axes they take a position on;
  maps onto operators (O5 destabilizes Absolute→Relational, etc.). Top content pick. (Shipped 2026-07-25: philosophy/tensions/ with 6 axes, including the new Testimony↔Observation axis from engineering practice.)
- [x] **Accuracy pass.** Re-verify the philosophy influence edges against real sources (SEP/IEP)
  with web access — the original authoring agents had none. Standard scholarship, but unverified.
  (Completed 2026-07-31: ~430 claims across all 8 clusters checked against SEP/IEP; 3 outright
  errors and ~25 overclaimed edges/glosses corrected.)
- [x] **Proposal C — synthesis "arc" brick.** One node reading the whole graph as the
  stability→destabilization story and naming EOS's axioms as its inheritance — WITHOUT filling
  the deliberately-empty "next step for philosophy" socket. (Shipped 2026-08-04: philosophy/arc.md,
  type Synthesis, 20 one-way anchors, socket untouched.)
- [x] More cross-cultural breadth (e.g. Confucius, Ibn ʿArabī, Ubuntu/relational ontologies). (Shipped 2026-08-13: Ibn ʿArabī, Ubuntu, Dōgen, Zhu Xi, Confucius — cluster now 10 bricks, four new tension positions.)
- [x] **Embodied ↔ Symbolic axis + mind-and-machine cluster** (Turing, Searle, Dreyfus, Harnad,
  plus Merleau-Ponty). The axis came from a December 2026 X debate on text-only LLMs. (Shipped
  2026-12-15.)
- [ ] Read the rest of that X thread (needs a logged-in browser; only 3 of ~49 replies were read)
  and add any new positions — see `docs/sources/2026-12-15-x-llm-grounding-debate.md`.
- [ ] Decide how/whether to frame the empty "next step for philosophy to resolve" node as an
  explicit open-question node (currently intentionally absent).

## AI direction (architectures as models of reality)
Grow `mind-and-machine/` from "can machines understand?" into a layer that reads AI architectures
the way the graph reads philosophers: what each takes reality to be, given what it predicts.
- [x] LLMs vs JEPA/world models: the first pair, on the Embodied ↔ Symbolic axis. (Shipped 2026-12-15.)
- [ ] Embodied robotics: Brooks (1991) argued for using the world as its own model (the phrase "the world is its own best model" comes from his "Intelligence Without Reason"): the body-first pole as
  engineering, which completes the axis from the Embodied side.
- [ ] Predictive processing (the brain as a prediction machine): links JEPA back to Hume and to
  the measurement/observation axes.
- [ ] Meaning without reference vs form without meaning (Piantadosi & Hill vs Bender & Koller):
  candidates for bricks or for a sub-axis of their own.
- [ ] Reinforcement learning: reality as what rewards. Does it need its own axis (value ↔ fact)?
- [x] Information layer: Shannon, Kolmogorov, Borges, Popper, plus the Compression ↔ Fidelity
  axis, prompted by Gurwinder's essay on AI text. (Shipped 2026-12-15.)
- [ ] Lossy compression and homogenization: Ted Chiang's "ChatGPT is a blurry JPEG of the web"
  (2023), model collapse, and cultural homogenization as the Compression pole's failure mode.
  Candidate brick or a section of the LLM brick.
- [ ] Meaning as authored intent vs meaning made by the reader (Pierre Menard, Derrida,
  Bender & Koller). Possibly its own axis (Author ↔ Reader).
- [x] Decide how this layer connects to EOS itself. (Shipped 2026-12-15: `eos/substrate.md` + O6_ANCHORING as a bundle extension; see the 2026-12-15 spec in `docs/superpowers/specs/`.) EOS is a reasoning layer for an LLM agent, so
  the LLM brick is in a sense describing the system that runs the operators. Open question,
  no node yet.

## Product (the okf-to-astro tool)
- [ ] **Extract `okf-to-astro` into its own repo / npm package / GitHub Action** — the stated
  future direction: "point it at any OKF repo → instant Pages site." Biggest piece; turns the
  builder into reusable machinery beyond this bundle. (Monorepo now is the deliberate first step.)
- [ ] Site features: full-text search (Pagefind), per-page "local graph", polished
  backlinks/grounding panels, breadcrumbs, dark/light toggle.
- [ ] Make the builder fully bundle-path-parameterized + a small config schema, ready for reuse.

## Loose ends / operational
- [ ] `gh` active account is currently `damian0o` (switched for deploy). Decide: leave, or switch
  back to `damianhico`. See memory: use `damian0o` for this project's repos/pushes.

## Standing decisions (do not re-litigate without reason)
- **OKF v0.1 only** as the source format; the bundle stays the source of truth.
- **No Astro project or build output committed to `main`** — only the builder + template; the
  built site lives on the `gh-pages` branch.
- **Conventional Commits, and no AI-tool annotations** in commit messages (per ACA §4.7.2).
- Use the **`damian0o`** GitHub account for this project.
