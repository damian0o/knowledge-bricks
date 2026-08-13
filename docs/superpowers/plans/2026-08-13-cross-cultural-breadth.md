# Cross-Cultural Breadth Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship the ROADMAP "cross-cultural breadth" item — five new bricks (Ibn ʿArabī, Ubuntu, Dōgen, Zhu Xi, Confucius) in `philosophy/cross-cultural/`, four wired bidirectionally into existing tension axes, all born verified against SEP/IEP-class sources.

**Architecture:** One task per standalone brick (Tasks 1–3), one task for the coupled Confucius+Zhu Xi pair (Task 4, mutual links), then finalization (Task 5: name-lists, stats 82→87, ROADMAP tick, assembly review, site build). Each brick task includes a mandatory source-verification step (the repo's "born verified" standard) and ends in one commit with its `log.md` bullet.

**Tech Stack:** Markdown, OKF v0.1 conventions (AGENTS.md), WebFetch/WebSearch for source verification, zsh/awk/grep bundle checks, git Conventional Commits.

## Global Constraints

- Work on `main`. Commit messages: Conventional Commits, **no AI-tool annotations of any kind**.
- New brick frontmatter order: `type: Philosophical Model of Reality`, `title`, `description`, `tags` (include `non-western`), `timestamp: 2026-08-13`.
- Links bundle-relative `[text](/path/file.md)`, leading slash, `.md` suffix, only to existing files.
- **Born verified:** each brick task's verification step is mandatory — check the listed claims against the named sources with WebFetch/WebSearch; if a source contradicts the draft, fix the brick minimally and record the deviation in your report. Source URLs go in the report, never in the brick.
- Tension edits are **bidirectional**: the axis brick gains a Positions entry AND the new brick's `## Relations` ends with the matching back-link sentence. Keep both in sync.
- **Do not modify:** anything under `eos/`, `philosophy/arc.md`, any existing thinker brick, or the empty-socket convention. No new tension axes. No `## Grounds` sections.
- Do not conflate the two Chinese *li*: ritual 禮 (Confucius) vs pattern-principle 理 (Zhu Xi).
- Each task inserts its `log.md` bullet directly under a `## 2026-08-13` heading (Task 1 creates it above the current top heading), newest-first.
- After every task, run the bundle verification (Task 1 Step 4 shows it); expected output: only `verification done`.

---

### Task 1: Ibn ʿArabī

**Files:**
- Create: `philosophy/cross-cultural/ibn-arabi.md`
- Modify: `philosophy/tensions/one-many.md`, `philosophy/cross-cultural/index.md`, `log.md`

**Interfaces:**
- Produces: `/philosophy/cross-cultural/ibn-arabi.md`; the `## Sufi` index subsection; the `## 2026-08-13` log heading later tasks insert under.

- [ ] **Step 1: Create the brick** with exactly this content:

```markdown
---
type: Philosophical Model of Reality
title: Ibn ʿArabī — Waḥdat al-Wujūd (Unity of Being)
description: All existence is one Being (wujūd) self-disclosing in infinite forms; creation is God's perpetual theophany, renewed at every instant.
tags: [sufi, islamic, monism, theophany, ontology, non-western]
timestamp: 2026-08-13
---

## The model of reality

Ibn ʿArabī (1165–1240), the Andalusian Sufi called al-Shaykh al-Akbar ("the Greatest
Master"), holds that existence (wujūd) is one: only the Real (al-Ḥaqq) truly is, and the
cosmos is its self-disclosure (tajallī) in inexhaustible forms. The divine names — each a
distinct mode of the Real's manifestation — structure the disclosure; every existent is a
locus in which some name shows itself. Creation is not a past event but perpetual: the world
is re-created at every instant, so no self-disclosure ever repeats. The perfect human
(al-insān al-kāmil) is the complete locus, mirroring all the names at once. The label
"waḥdat al-wujūd" is associated with his school — systematized by followers such as
al-Qūnawī — more than with his own text.

## Key concept

Waḥdat al-wujūd (unity of being) · tajallī (self-disclosure) · the divine names · perpetual
re-creation · al-insān al-kāmil (the perfect human).

## Relations

He inherits the Sufi path that [al-Ghazali](/philosophy/medieval-rationalist/al-ghazali.md)
legitimized within Islamic thought, and works with the wujūd (existence) vocabulary that
[Avicenna](/philosophy/medieval-rationalist/avicenna.md) made central. His one Being
disclosing itself in many forms **parallels** the emanation of
[Plotinus](/philosophy/ancient/plotinus.md) and, centuries ahead,
[Spinoza](/philosophy/medieval-rationalist/spinoza.md)'s one substance with many modes —
parallels, not documented influence. It contrasts with
[Advaita Vedānta](/philosophy/cross-cultural/advaita-vedanta.md): both are monisms, but
where Advaita renders the plural world appearance (māyā), here the forms are real
self-disclosures of the Real.

He **takes-position** on the One pole of the
[One ↔ Many tension](/philosophy/tensions/one-many.md): all things are self-disclosures of
one wujūd.
```

- [ ] **Step 2: Verify (born-verified standard).** Check these claims against
https://plato.stanford.edu/entries/ibn-arabi/ (WebSearch "Ibn Arabi SEP" if the URL 404s;
IEP acceptable fallback): dates 1165–1240 and Andalusian origin; "al-Shaykh al-Akbar" title;
tajallī/self-disclosure and divine-names structure; perpetual renewal of creation;
al-insān al-kāmil; the claim that "waḥdat al-wujūd" as a label owes more to his school
(al-Qūnawī line) than his own text; the al-Ghazali and Avicenna connections. Fix the brick
minimally if contradicted; record what you checked and any deviations in your report.

- [ ] **Step 3: Wire the tension + index.** In `philosophy/tensions/one-many.md`, `## Positions`, append after the Deleuze entry:

```markdown
- [Ibn ʿArabī](/philosophy/cross-cultural/ibn-arabi.md) takes-position on the One pole from
  the Sufi line: all things are self-disclosures of one Being (wujūd).
```

In `philosophy/cross-cultural/index.md`, after the `## Daoist` section, add:

```markdown

## Sufi
* [Ibn ʿArabī — Waḥdat al-Wujūd](/philosophy/cross-cultural/ibn-arabi.md) - all existence is one Being self-disclosing in infinite forms
```

In `log.md`, create the heading above the current top date heading:

```markdown
## 2026-08-13

* **Creation** — Added Ibn ʿArabī (waḥdat al-wujūd) to the cross-cultural cluster with a One-pole position on the One ↔ Many axis; opens the Sufi subsection.

```

- [ ] **Step 4: Run bundle verification** (from repo root):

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

- [ ] **Step 5: Commit**

```bash
git add philosophy/cross-cultural/ibn-arabi.md philosophy/tensions/one-many.md philosophy/cross-cultural/index.md log.md
git commit -m "feat(cross-cultural): add Ibn Arabi (wahdat al-wujud)

One Being self-disclosing in infinite forms - the Sufi monism that
takes the One pole of the One <-> Many axis; wired to al-Ghazali and
Avicenna as lineage, Plotinus and Spinoza as parallels, and Advaita
as the contrasting monism. Verified against SEP during authoring."
```

---

### Task 2: Ubuntu

**Files:**
- Create: `philosophy/cross-cultural/ubuntu.md`
- Modify: `philosophy/tensions/absolute-relational.md`, `philosophy/cross-cultural/index.md`, `log.md`

**Interfaces:**
- Consumes: Task 1's `## 2026-08-13` log heading and `## Sufi` index section (Ubuntu's `## African` section goes after it).

- [ ] **Step 1: Create the brick** with exactly this content:

```markdown
---
type: Philosophical Model of Reality
title: Ubuntu — Relational Personhood
description: A person is a person through other persons; being is participation in community, and personhood is achieved in relation rather than given.
tags: [african, relational, personhood, communitarian, ontology, non-western]
timestamp: 2026-08-13
---

## The model of reality

Ubuntu — from the Nguni maxim *umuntu ngumuntu ngabantu*, "a person is a person through
other persons" — is the southern African tradition on which to be is to stand in relation.
The self is not a pre-given atom that subsequently enters community; personhood is acquired
through participation, and deepens or diminishes with the quality of one's relations. The
ontological and the normative are interwoven: to exist fully is to live in reciprocity. In
the modern academic articulation — John Mbiti's "I am because we are, and since we are,
therefore I am," and the debate between Ifeanyi Menkiti's radical communitarianism (the
community constitutes the person) and Kwame Gyekye's moderate version (the person is
communal *and* autonomous) — Ubuntu became an explicit philosophical thesis about the
priority of relation over substance.

## Key concept

Umuntu ngumuntu ngabantu · personhood as achieved-in-relation · "I am because we are" · the
Menkiti–Gyekye debate.

## Relations

As a thoroughly relational ontology of persons it **resonates** with
[dependent origination](/philosophy/cross-cultural/dependent-origination.md)'s web of
conditions and with the relational pictures of
[Quine](/philosophy/nineteenth-twentieth/quine.md) and
[Latour](/philosophy/poststructuralist/latour.md) — a kinship of structure, not a lineage.

It **anchors** the Relational pole of the
[Absolute ↔ Relational tension](/philosophy/tensions/absolute-relational.md) for
personhood: strip away the relations and no person remains.
```

- [ ] **Step 2: Verify (born-verified standard).** Check against
https://iep.utm.edu/hunhu-ubuntu-southern-african-thought/ and
https://plato.stanford.edu/entries/akan-person/ (WebSearch "Ubuntu philosophy IEP" /
"Menkiti Gyekye personhood SEP" if URLs 404): the Nguni maxim and its translation; Mbiti's
formula and its attribution; the Menkiti–Gyekye debate characterization (radical vs
moderate communitarianism); the claim that the *philosophical* articulation is a modern
academic development. Fix minimally if contradicted; record checks and deviations in your
report.

- [ ] **Step 3: Wire the tension + index.** In `philosophy/tensions/absolute-relational.md`, `## Positions`, append after the Latour entry:

```markdown
- [Ubuntu](/philosophy/cross-cultural/ubuntu.md) anchors the Relational pole for personhood:
  a person is a person through other persons.
```

In `philosophy/cross-cultural/index.md`, after the `## Sufi` section, add:

```markdown

## African
* [Ubuntu — Relational Personhood](/philosophy/cross-cultural/ubuntu.md) - a person is a person through other persons; being as participation
```

In `log.md`, insert directly under `## 2026-08-13` (above Task 1's bullet):

```markdown
* **Creation** — Added Ubuntu (relational personhood) to the cross-cultural cluster, anchoring the Relational pole of the Absolute ↔ Relational axis; opens the African subsection.
```

- [ ] **Step 4: Run bundle verification** (Task 1 Step 4). Expected: only `verification done`.

- [ ] **Step 5: Commit**

```bash
git add philosophy/cross-cultural/ubuntu.md philosophy/tensions/absolute-relational.md philosophy/cross-cultural/index.md log.md
git commit -m "feat(cross-cultural): add Ubuntu (relational personhood)

A person is a person through other persons - the southern African
relational ontology as a doctrine brick, anchoring the Relational
pole of Absolute <-> Relational for personhood, with the Mbiti and
Menkiti-Gyekye articulations credited to the modern academic
tradition. Verified against IEP/SEP during authoring."
```

---

### Task 3: Dōgen

**Files:**
- Create: `philosophy/cross-cultural/dogen.md`
- Modify: `philosophy/tensions/being-becoming.md`, `philosophy/cross-cultural/index.md`, `log.md`

**Interfaces:**
- Consumes: Task 1's log heading. Dōgen's index bullet goes under the existing `## Buddhist` section.

- [ ] **Step 1: Create the brick** with exactly this content:

```markdown
---
type: Philosophical Model of Reality
title: Dōgen — Uji (Being-Time)
description: Being and time are identical; each moment is the total exertion of all reality, and impermanence itself is Buddha-nature.
tags: [zen, buddhist, japanese, process, time, non-western]
timestamp: 2026-08-13
---

## The model of reality

Dōgen (1200–1253), founder of the Sōtō school of Zen in Japan, teaches *uji* — "being-time":
time is not a container that beings pass through; being and time are the same. Each moment
(*nikon*, the absolute now) is the total exertion (*gūjin*) of all reality — not a slice of
a larger flow but the whole of it, complete. Things abide each in their own dharma-position
with their own before and after: firewood does not *turn into* ash — firewood is firewood,
ash is ash. Impermanence is not a defect to see through but Buddha-nature itself
(mujō-busshō). And practice and realization are one (*shushō-ittō*): zazen does not produce
awakening, it enacts it.

## Key concept

Uji (being-time) · nikon (the absolute now) · gūjin (total exertion) · impermanence as
Buddha-nature · practice-realization (shushō-ittō).

## Relations

He inherits, through Zen, the Madhyamaka emptiness line of
[Nāgārjuna](/philosophy/cross-cultural/nagarjuna.md) — no fixed essences, hence no fixed
time beneath things. His world of ceaseless becoming is kin to
[Zhuangzi](/philosophy/cross-cultural/zhuangzi.md)'s transformation of things, and
**parallels** the flux of [Heraclitus](/philosophy/ancient/heraclitus.md) and the momentary
actual occasions of [Whitehead](/philosophy/nineteenth-twentieth/whitehead.md) — parallels,
not influence.

He **takes-position** on the Becoming pole of the
[Being ↔ Becoming tension](/philosophy/tensions/being-becoming.md): being *is* time.
```

- [ ] **Step 2: Verify (born-verified standard).** Check against
https://plato.stanford.edu/entries/dogen/ (WebSearch "Dogen SEP" if 404; IEP fallback):
dates 1200–1253 and Sōtō founding; the uji/being-time reading ("time is not a container");
nikon and gūjin as his terms; the firewood-and-ash passage and its dharma-position point;
impermanence-as-Buddha-nature; shushō-ittō (oneness of practice and realization); the
Madhyamaka-through-Zen lineage claim. Fix minimally if contradicted; record checks and
deviations in your report.

- [ ] **Step 3: Wire the tension + index.** In `philosophy/tensions/being-becoming.md`, `## Positions`, append after the Zhuangzi entry:

```markdown
- [Dōgen](/philosophy/cross-cultural/dogen.md) takes-position on the Becoming pole from the
  Zen line: being and time are identical — each moment the whole of reality.
```

In `philosophy/cross-cultural/index.md`, append to the `## Buddhist` section after the Nāgārjuna bullet:

```markdown
* [Dōgen — Uji (Being-Time)](/philosophy/cross-cultural/dogen.md) - being and time are identical; each moment is the total exertion of reality
```

In `log.md`, insert directly under `## 2026-08-13` (above the previous bullets):

```markdown
* **Creation** — Added Dōgen (uji, being-time) to the cross-cultural cluster's Buddhist line, taking the Becoming pole of the Being ↔ Becoming axis.
```

- [ ] **Step 4: Run bundle verification.** Expected: only `verification done`.

- [ ] **Step 5: Commit**

```bash
git add philosophy/cross-cultural/dogen.md philosophy/tensions/being-becoming.md philosophy/cross-cultural/index.md log.md
git commit -m "feat(cross-cultural): add Dogen (uji, being-time)

Being and time as identical - the Zen radicalization of impermanence
that takes the Becoming pole of Being <-> Becoming; inherits the
Nagarjuna line through Zen, kin to Zhuangzi, parallel to Heraclitus
and Whitehead. Verified against SEP during authoring."
```

---

### Task 4: Confucius + Zhu Xi

**Files:**
- Create: `philosophy/cross-cultural/confucius.md`, `philosophy/cross-cultural/zhu-xi.md`
- Modify: `philosophy/tensions/one-many.md`, `philosophy/cross-cultural/index.md`, `log.md`

**Interfaces:**
- Consumes: Task 1's log heading and index subsections (the `## Confucian` section goes between `## Sufi` and `## African`).
- Note: the two bricks link each other — create both before running verification.

- [ ] **Step 1: Create `philosophy/cross-cultural/confucius.md`** with exactly this content:

```markdown
---
type: Philosophical Model of Reality
title: Confucius — Tian and the Rectification of Names
description: An implicit conception of reality — Heaven (tian) as a normative order backing the human dao, sustained through ritual and language kept true to roles.
tags: [confucian, chinese, ethics, social-order, non-western]
timestamp: 2026-08-13
---

## The model of reality

Confucius (551–479 BCE) argued no metaphysics — the *Analects* is famously reticent about
Heaven and the spirits — but an implicit conception of reality does the work behind the
ethics. *Tian* (Heaven) is a normative order that backs the human *dao*: the way of ritual
propriety (*li* 禮), filiality, and role-fulfilment transmitted from the ancient kings.
Order is cultivated, not imposed: when ritual is honored and names are kept true to their
roles — the rectification of names (*zhengming*), a ruler ruling as "ruler" says — the
social-cosmic way holds. Reality, insofar as Confucius speaks of it, is a moral order to be
sustained rather than a structure to be theorized. This brick stands for that implicit
conception; the tradition's explicit metaphysics comes later.

## Key concept

Tian (Heaven) · the dao as social-cosmic way · ritual propriety (li 禮) · zhengming
(rectification of names).

## Relations

He **influenced** [Zhu Xi](/philosophy/cross-cultural/zhu-xi.md), who — some 1,600 years
later — built the tradition's systematic metaphysics on this ethics. Tradition sets him
against [Laozi](/philosophy/cross-cultural/laozi.md): cultivated social order against
spontaneous non-forcing (the famous meetings between the two are legend, not history).
```

- [ ] **Step 2: Create `philosophy/cross-cultural/zhu-xi.md`** with exactly this content:

```markdown
---
type: Philosophical Model of Reality
title: Zhu Xi — Li and Qi (Neo-Confucian Synthesis)
description: Every thing is pattern-principle (li) inhering in vital stuff (qi); principle is one, its manifestations many, with the Great Ultimate as the totality of li.
tags: [confucian, neo-confucian, chinese, metaphysics, non-western]
timestamp: 2026-08-13
---

## The model of reality

Zhu Xi (1130–1200), the great synthesizer of Neo-Confucianism, analyzes every existent into
two aspects: *li* 理 — pattern, principle, the normative structure that makes a thing what
it is — and *qi* 氣, the vital stuff in which li is realized. Neither occurs without the
other: li without qi has nowhere to inhere; qi without li is formless. Principle is one and
its manifestations many (*li yi fen shu*): the same li shows itself differently in each
configuration of qi, as one moon reflects in ten thousand rivers. The *taiji* (Great
Ultimate) is the totality of li. Knowledge advances by the investigation of things (*gewu*)
— examining particulars to apprehend the li in them.

## Key concept

Li 理 (pattern-principle) and qi 氣 (vital stuff) · li yi fen shu (one principle, many
manifestations) · taiji (the Great Ultimate) · gewu (investigation of things).

## Relations

He **synthesizes** the tradition of [Confucius](/philosophy/cross-cultural/confucius.md)
into a systematic metaphysics, responding to the Buddhist and Daoist cosmologies of his
day. His li-in-qi **parallels** [Aristotle](/philosophy/ancient/aristotle.md)'s form
immanent in matter — a classical comparison, not an influence. (His pattern-li 理 is a
different word from the ritual-li 禮 of Confucius's teaching.)

He **mediates** the [One ↔ Many tension](/philosophy/tensions/one-many.md): one principle,
many manifestations.
```

- [ ] **Step 3: Verify (born-verified standard).** Check against
https://plato.stanford.edu/entries/confucius/ and https://plato.stanford.edu/entries/zhu-xi/
(WebSearch if 404; IEP fallback): Confucius's dates 551–479 BCE; the *Analects*' reticence
on metaphysical topics; zhengming; the legendary (not historical) status of the
Confucius–Laozi meetings; Zhu Xi's dates 1130–1200; the li/qi analysis and their mutual
dependence; "li yi fen shu" and the moon-in-rivers image; taiji as totality of li; gewu.
Confirm the two-li distinction (禮 vs 理) is correctly deployed in both bricks. Fix
minimally if contradicted; record checks and deviations in your report.

- [ ] **Step 4: Wire the tension + index.** In `philosophy/tensions/one-many.md`, `## Positions`, append after the Ibn ʿArabī entry (added in Task 1):

```markdown
- [Zhu Xi](/philosophy/cross-cultural/zhu-xi.md) mediates the poles from the Confucian
  line: principle is one, its manifestations many.
```

In `philosophy/cross-cultural/index.md`, between the `## Sufi` and `## African` sections, add:

```markdown
## Confucian
* [Confucius — Tian and the Rectification of Names](/philosophy/cross-cultural/confucius.md) - the implicit moral-cosmic order behind the ethics
* [Zhu Xi — Li and Qi](/philosophy/cross-cultural/zhu-xi.md) - pattern-principle inhering in vital stuff; one li, many manifestations

```

In `log.md`, insert directly under `## 2026-08-13` (above the previous bullets):

```markdown
* **Creation** — Added Confucius (implicit tian/zhengming conception, reference node — no tension position) and Zhu Xi (li/qi synthesis, mediating One ↔ Many) to a new Confucian subsection.
```

- [ ] **Step 5: Run bundle verification.** Expected: only `verification done`.

- [ ] **Step 6: Commit**

```bash
git add philosophy/cross-cultural/confucius.md philosophy/cross-cultural/zhu-xi.md philosophy/tensions/one-many.md philosophy/cross-cultural/index.md log.md
git commit -m "feat(cross-cultural): add Confucius and Zhu Xi

The Confucian line enters the graph: Confucius as the tradition-root
reference node (implicit conception of reality, stated as such) and
Zhu Xi's li/qi metaphysics mediating One <-> Many with one principle,
many manifestations. The two Chinese li (ritual vs pattern) are kept
distinct. Verified against SEP during authoring."
```

---

### Task 5: Finalize — name-lists, stats, ROADMAP, assembly review, site build

**Files:**
- Modify: `philosophy/index.md`, `AGENTS.md`, `index.md` (stats), `docs/ROADMAP.md`, `log.md`
- Read: the whole `philosophy/cross-cultural/` cluster and the three touched tension bricks

- [ ] **Step 1: `philosophy/index.md`.** In the Cross-Cultural bullet, replace:

```markdown
Śaṅkara (Advaita Vedānta), Laozi, Zhuangzi
```

with:

```markdown
Śaṅkara (Advaita Vedānta), Laozi, Zhuangzi, Ibn ʿArabī, Dōgen, Zhu Xi, Confucius, Ubuntu
```

- [ ] **Step 2: AGENTS.md layout tree.** Replace the line:

```
  cross-cultural/           Dependent Origination, Nāgārjuna, Śaṅkara, Laozi, Zhuangzi
```

with:

```
  cross-cultural/           Dependent Origination → Ubuntu (10 non-Western bricks)
```

- [ ] **Step 3: Stats line.** Verify the count first: `find eos philosophy -name '*.md' ! -name 'index.md' | wc -l` must print `87`. Then in root `index.md` replace:

```markdown
*82 concepts · 7 grounding thinkers · 6 operators · 3 axioms · 8 philosophy clusters*
```

with:

```markdown
*87 concepts · 7 grounding thinkers · 6 operators · 3 axioms · 8 philosophy clusters*
```

- [ ] **Step 4: ROADMAP.** Change `- [ ] More cross-cultural breadth (e.g. Confucius, Ibn ʿArabī, Ubuntu/relational ontologies).` to `- [x] More cross-cultural breadth (e.g. Confucius, Ibn ʿArabī, Ubuntu/relational ontologies). (Shipped 2026-08-13: Ibn ʿArabī, Ubuntu, Dōgen, Zhu Xi, Confucius — cluster now 10 bricks, four new tension positions.)`

- [ ] **Step 5: Assembly review.** Read the five new bricks, the cluster index, and the three touched tension bricks fresh. Check: every brick has the three conventional sections in order and `non-western` in tags; every tension Positions entry has its matching back-link sentence in the named brick (all four pairs); Confucius has NO tension position and states its conception is implicit; the two-li distinction appears in both Confucius and Zhu Xi bricks; no eos/ file, no arc.md, and no pre-existing thinker brick was modified anywhere in the branch (`git diff --stat <base>..HEAD` shows only expected files). Fix only real violations.

- [ ] **Step 6: Site build.**

```sh
cd tools/okf-to-astro && npm run build && grep -c 'cross-cultural' dist/graph.json; cd ../..
```

Expected: build completes; grep prints a number ≥ 10.

- [ ] **Step 7: log.md** — insert directly under `## 2026-08-13`:

```markdown
* **Update** — Closed out cross-cultural breadth: stats 82→87 concepts, name-lists refreshed in philosophy/index.md and AGENTS.md, ROADMAP ticked, site build verified with the five new nodes.
```

- [ ] **Step 8: Run bundle verification.** Expected: only `verification done`.

- [ ] **Step 9: Commit**

```bash
git add philosophy/index.md AGENTS.md index.md docs/ROADMAP.md log.md
git commit -m "feat(cross-cultural): finalize the breadth expansion

Stats and name-lists updated for the five new bricks, ROADMAP item
ticked, assembly review confirmed bidirectional tension wiring and
the untouched eos/arc/socket constraints, site build carries the new
nodes."
```
