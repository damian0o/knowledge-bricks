# Design: Cross-Cultural Breadth (ROADMAP item)

**Date:** 2026-08-13
**Status:** Approved (brainstormed 2026-08-13)
**Format:** Five new OKF concepts + tension wiring + integration edits, per AGENTS.md

## What is being built

Five new bricks in `philosophy/cross-cultural/`, expanding the cluster from 5 to 10 concepts
(bundle 82→87): Ibn ʿArabī, Ubuntu, Dōgen, Zhu Xi, and Confucius. Four take positions on
existing tension axes with the convention-mandated bidirectional links; Confucius is a
reference node rooting the Neo-Confucian line.

## Decisions (settled during brainstorming)

1. **Roster:** Ibn ʿArabī, Ubuntu, Dōgen, Zhu Xi, **plus Confucius** as the tradition-root
   reference for Neo-Confucianism (user decision — Confucius included despite his conception
   of reality being implicit; the brick says so explicitly and takes no tension position).
1. **Approach A — full wiring:** tension positions with bidirectional links (not light-touch,
   not new axes). No new tension axes; no grounding edges; no eos/ edits.
1. **Born verified:** every doctrinal claim, dating, and influence edge is checked against
   SEP/IEP (or equivalent scholarly source) during authoring; source URLs go in the
   implementation reports, not the bricks (matching existing style).

## The bricks

All: `type: Philosophical Model of Reality`, sections `## The model of reality`,
`## Key concept`, `## Relations`; frontmatter order type/title/description/tags/timestamp;
tags include `non-western`.

### `ibn-arabi.md` — Ibn ʿArabī, waḥdat al-wujūd
- Model: all existence is one Being (wujūd) self-disclosing in infinite forms; the divine
  names as the modalities of disclosure; creation as perpetual theophany (tajallī); the
  "renewal of creation at every instant"; the perfect human (al-insān al-kāmil) as the
  complete locus of disclosure. Note: the label "waḥdat al-wujūd" was systematized by his
  school (al-Qūnawī and successors) more than by Ibn ʿArabī's own text — say "associated
  with" rather than "coined by."
- Relations: heir to the Sufi turn legitimized by [al-Ghazali]; engages the Avicennan
  wujūd/necessary-existence vocabulary ([Avicenna]); **parallels** (not influence) with
  [Plotinus]'s emanation and [Spinoza]'s one substance; contrast with [Advaita Vedānta]
  (both monist, but Brahman is impersonal and world-appearance māyā, while wujūd
  self-discloses as real forms).
- Tension: **takes-position** on the One pole of One↔Many.

### `ubuntu.md` — Ubuntu, relational personhood
- Doctrine brick (like Dependent Origination — a tradition, not a person). Model: "a person
  is a person through other persons" (umuntu ngumuntu ngabantu); personhood as acquired in
  and through community rather than given at birth; being as participation; the normative
  and the ontological interwoven. Attribute the philosophical articulation to the modern
  academic tradition (e.g. Mbiti's "I am because we are," Menkiti vs Gyekye debate on
  radical vs moderate communitarianism) — not to a single ancient text.
- Relations: **resonates** with [dependent origination]'s web of conditions and the
  relational pictures of [Quine] and [Latour] — kinship, not lineage.
- Tension: **anchors** the Relational pole of Absolute↔Relational for personhood.

### `dogen.md` — Dōgen, uji (being-time)
- Model: time is not a container beings pass through; "being-time" — existence and time are
  identical, each moment (nikon, the absolute now) is the total exertion (gūjin) of all
  reality; practice and realization are one (shushō-ittō); impermanence itself is
  Buddha-nature.
- Relations: inherits the Madhyamaka emptiness line from [Nāgārjuna] through Zen; kin to
  [Zhuangzi]'s ceaseless transformation; **parallels** with [Heraclitus] and [Whitehead]'s
  process metaphysics (parallel, not influence).
- Tension: **takes-position** on the Becoming pole of Being↔Becoming.

### `zhu-xi.md` — Zhu Xi, li/qi Neo-Confucianism
- Model: every thing is constituted by pattern-principle (li) inhering in vital stuff (qi);
  li is one, its manifestations many ("li yi fen shu" — one principle, many
  differentiations); taiji (the Great Ultimate) as the totality of li; investigation of
  things (gewu) as the way to grasp li.
- Relations: **synthesizes** the Confucian tradition of [Confucius] into a systematic
  metaphysics (responding to Buddhist and Daoist challenges); classical **parallel** to
  [Aristotle]'s immanent form-in-matter, flagged as parallel not influence.
- Tension: **mediates** One↔Many (one li, many manifestations).

### `confucius.md` — Confucius, reference node
- Model: an *implicit* conception of reality — the brick states this explicitly: tian
  (Heaven) as a normative order backing the human dao; the dao as the social-cosmic way
  transmitted through ritual (li 禮 — note: different character/word from Zhu Xi's
  pattern-li 理, do not conflate); rectification of names (zhengming) — order maintained by
  keeping language true to roles. No claim that Confucius argued a metaphysics.
- Relations: **influenced** [Zhu Xi], who built the tradition's metaphysics; traditional
  contrast with [Laozi] (cultivated social order vs spontaneous non-forcing). No tension
  position.

## Tension wiring (bidirectional, per AGENTS.md)

| Axis brick | New Positions entry | Back-link in |
|---|---|---|
| `one-many.md` | Ibn ʿArabī takes-position, One pole (all things as self-disclosures of one wujūd) | `ibn-arabi.md` |
| `one-many.md` | Zhu Xi mediates (one li, many manifestations) | `zhu-xi.md` |
| `absolute-relational.md` | Ubuntu anchors the Relational pole for personhood | `ubuntu.md` |
| `being-becoming.md` | Dōgen takes-position, Becoming pole (being-time) | `dogen.md` |

Back-link sentences go at the end of each new brick's `## Relations` (no `## Grounds`
sections exist in these bricks). Confucius gets no tension edit.

## Integration edits

1. **`philosophy/cross-cultural/index.md`**: Dōgen bullet added under `## Buddhist`; new
   subsections `## Sufi` (Ibn ʿArabī), `## Confucian` (Confucius, then Zhu Xi), `## African`
   (Ubuntu) — placed after the existing `## Daoist` section.
1. **`philosophy/index.md`**: the Cross-Cultural bullet's name list extended to include the
   five newcomers (keep the existing grounding parentheticals).
1. **`AGENTS.md`**: the layout-tree `cross-cultural/` line becomes
   `cross-cultural/           Dependent Origination → Ubuntu (10 non-Western bricks)`
   — the full name list no longer fits a tree gloss.
1. **Root `index.md`**: stats line 82→87 concepts (verify with the find|wc count first);
   cluster count stays 8.
1. **`log.md`**: Creation entries per task under the ship date.
1. **`docs/ROADMAP.md`**: tick "More cross-cultural breadth" with ship date and roster.
1. **Site build check** at the end (build passes; new pages present).

## Hard constraints

- No eos/ edits; no new grounding edges; no new tension axes.
- The empty socket and `philosophy/arc.md` are untouched (the arc's anchor set is fixed).
- Tension back-links must be kept in sync both directions (checklist item 6 analog).
- Chinese "li": ritual 禮 (Confucius) vs pattern-principle 理 (Zhu Xi) must not be conflated.
- Every historical claim verified against SEP/IEP-class sources during authoring.

## Verification

Bundle type+link checks after every task (expected: only `verification done`); final task
runs the site build and confirms the five new pages and 87-concept stats.

## Out of scope

- No new tension axes (e.g. Immanence↔Transcendence) — rejected as scope creep.
- No arc.md changes; no reading-path changes in root index.md.
- No graph styling changes.
