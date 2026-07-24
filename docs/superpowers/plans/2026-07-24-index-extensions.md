# Bundle-Root `index.md` Extensions Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Extend the bundle-root `index.md` with all 7 proposed additions — stats line, axioms in "Why", grounding-spine table, "Start here" reading paths, live-graph link, log/AGENTS pointer, and an "Open question" section — one reviewable commit each.

**Architecture:** `index.md` is the OKF v0.1 bundle root of a markdown knowledge base (no code, no test framework). Each task edits one distinct region of `index.md` in document order (top → bottom) so tasks never touch the same lines, appends a `log.md` bullet, and is verified by the bundle's two shell checks (frontmatter `type` check + link resolution check). "Tests" in this plan = those verification commands plus targeted `grep` assertions with exact expected output.

**Tech Stack:** Markdown, OKF v0.1 conventions (see `AGENTS.md`), zsh/awk/grep for verification, git with Conventional Commits.

## Global Constraints

- `index.md` frontmatter must remain exactly `okf_version: "0.1"` and nothing else (OKF rule).
- Bundle-relative links only to files that exist; format `[text](/path/file.md)` with leading slash and `.md` suffix.
- `AGENTS.md` is NOT a bundle concept — mention it in plain prose, never as a markdown link.
- The "next step for philosophy to resolve" node must NOT be created as a file. Task 7 only names the empty socket in prose on the home page.
- Commit messages: Conventional Commits `<type>(<scope>): <summary ≤72 chars>` + body explaining why. **No AI-tool annotations of any kind** (no `Co-authored-by: Claude`, no "Generated with" lines) — this project rule overrides any default commit footer.
- Every content commit includes its `log.md` bullet, added directly under the `## 2026-07-24` heading (newest-first within the date).
- After every task: run both verification commands (Task 1, Step 3 shows them); expected output is `verification done` with no `MISSING`/`BROKEN` lines.
- Work on `main` (no remote push required by this plan).

## Reference: region map of `index.md` after all tasks

```
--- frontmatter (unchanged) ---
# knowledge-bricks — the EOS Knowledge Base
<stats line>                     ← Task 2
<problem lead paragraph>          (unchanged)
## Why                            + axioms list (Task 3)
## What                           spine paragraph → spine table (Task 4)
## Start here — four ways in      ← Task 5 (new section)
## How                            + live-graph bullet (Task 6) + log/AGENTS bullet (Task 6)
## The open question              ← Task 7 (new section)
```

---

### Task 1: Commit the pending home-page rewrite (baseline)

The working tree already contains an uncommitted rewrite of `index.md` (problem-first, Why/What/How) and its `log.md` entry. Everything below builds on it, so it must land first as its own commit.

**Files:**
- Modify (already modified, just commit): `index.md`, `log.md`

**Interfaces:**
- Produces: the baseline `index.md` whose exact section texts Tasks 2–7 use as `old_string` anchors, and the `## 2026-07-24` heading in `log.md` that all later tasks append bullets under.

- [ ] **Step 1: Confirm the expected files are the only changes**

Run: `git -C /Users/damianospara/playground/knowledge-bricks status --porcelain`
Expected output (exactly these two tracked modifications; an untracked `docs/superpowers/plans/` line may also appear and is fine):
```
 M index.md
 M log.md
?? docs/superpowers/plans/
```

- [ ] **Step 2: Run bundle verification**

Run (from the repo root):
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

- [ ] **Step 3: Commit**

```bash
git add index.md log.md
git commit -m "feat(index): lead home with the problem, restructure as Why/What/How

The bundle root previously led with the EOS system and demoted philosophy
to a foundations footnote. Invert it: open with the question the graph
works on (what reality is; reasoning without fixed grounding), then Why,
What (philosophy first), How. Sets up the home page for the planned
reading-path / spine-table / open-question extensions."
```

---

### Task 2: Stats line under the title + staleness guard in AGENTS.md

**Files:**
- Modify: `index.md` (line directly after the `# knowledge-bricks — the EOS Knowledge Base` heading)
- Modify: `AGENTS.md` (§ "Adding or editing a brick — checklist")
- Modify: `log.md`

**Interfaces:**
- Consumes: baseline `index.md` from Task 1.
- Produces: a one-line stats element later tasks must not disturb; a checklist rule keeping it current.

Counts verified against the tree on 2026-07-24: 75 concept files (62 philosophy + 13 EOS), 7 grounding thinkers, 6 operators, 3 axioms, 7 philosophy clusters.

- [ ] **Step 1: Insert the stats line in `index.md`**

Edit — old string:
```markdown
# knowledge-bricks — the EOS Knowledge Base

**The problem this bundle works on is philosophical:
```
New string:
```markdown
# knowledge-bricks — the EOS Knowledge Base

*75 concepts · 7 grounding thinkers · 6 operators · 3 axioms · 7 philosophy clusters*

**The problem this bundle works on is philosophical:
```

- [ ] **Step 2: Add the staleness guard to the AGENTS.md checklist**

Edit `AGENTS.md` — old string:
```markdown
8. Run the verification commands below.
```
New string:
```markdown
8. If you added or removed a concept file, update the stats line at the top of the bundle-root
   `index.md` (concept count, and cluster/operator/axiom counts if those changed).
9. Run the verification commands below.
```

- [ ] **Step 3: Verify the count claim is true**

Run: `find eos philosophy -name '*.md' ! -name 'index.md' | wc -l | tr -d ' '`
Expected: `75` (if not, fix the stats line to the actual number before committing).

- [ ] **Step 4: Add the log entry**

Edit `log.md` — insert directly under the `## 2026-07-24` heading:
```markdown
* **Update** — Added an orientation stats line to the bundle-root `index.md` and a checklist rule in AGENTS.md to keep it current.
```

- [ ] **Step 5: Run bundle verification** (commands in Task 1 Step 2). Expected: only `verification done`.

- [ ] **Step 6: Commit**

```bash
git add index.md AGENTS.md log.md
git commit -m "feat(index): add orientation stats line with staleness guard

One line under the title (75 concepts, 7 grounding thinkers, 6 operators,
3 axioms, 7 clusters) so a reader sizes the bundle at a glance. Paired
with a new AGENTS.md checklist step so the numbers cannot silently rot."
```

---

### Task 3: Surface the three axioms in "Why"

**Files:**
- Modify: `index.md` (end of the `## Why` section)
- Modify: `log.md`

**Interfaces:**
- Consumes: baseline `## Why` text from Task 1.
- Produces: the axioms list; Task 7's "Open question" prose refers back to "its axioms" and relies on them being introduced here.

- [ ] **Step 1: Append the axioms list to the Why section**

Edit `index.md` — old string:
```markdown
positions explicit: every reasoning operator is grounded in the philosophical tradition that
thought it through first.
```
New string:
```markdown
positions explicit: every reasoning operator is grounded in the philosophical tradition that
thought it through first.

The system's distilled position so far is its three axioms:

* [Concepts have no fixed grounding](/eos/axioms/no-fixed-grounding.md) - no ultimate referent
  anchors a concept's meaning.
* [Meaning emerges from transformations](/eos/axioms/meaning-from-transformation.md) - what a
  concept means is what the operators can do with it.
* [No privileged reference system exists](/eos/axioms/no-privileged-reference.md) - every
  stabilization is local and revisable.
```

- [ ] **Step 2: Check the glosses against the axiom bricks**

Read `eos/axioms/no-fixed-grounding.md`, `eos/axioms/meaning-from-transformation.md`,
`eos/axioms/no-privileged-reference.md` and confirm each one-line gloss above matches the brick's
own `description`/body. If a gloss misstates a brick, rewrite the gloss (never the brick) before
committing.

- [ ] **Step 3: Add the log entry**

Edit `log.md` — insert directly under the `## 2026-07-24` heading:
```markdown
* **Update** — Surfaced the three EOS axioms in the bundle-root `index.md` "Why" section as the system's distilled answer-so-far.
```

- [ ] **Step 4: Run bundle verification** (Task 1 Step 2). Expected: only `verification done`.

- [ ] **Step 5: Commit**

```bash
git add index.md log.md
git commit -m "feat(index): surface the three axioms in the Why section

The home page now opens with the question; the axioms are the system's
distilled position on it, so they belong on the same page — closing the
loop between the problem statement and where EOS currently stands."
```

---

### Task 4: Grounding spine table in "What"

**Files:**
- Modify: `index.md` (the spine paragraph at the end of `## What`)
- Modify: `log.md`

**Interfaces:**
- Consumes: baseline `## What` text from Task 1.
- Produces: the spine table. Task 5's reading paths deliberately do NOT repeat the thinker→operator spine because this table covers it.

- [ ] **Step 1: Replace the spine prose with the table**

Edit `index.md` — old string:
```markdown
The spine between them: the 7 operator-grounding thinkers — Kant, Quine, Wittgenstein, Deleuze,
Foucault, Derrida, Latour — link forward to the EOS operator they ground, and each operator links
back.
```
New string:
```markdown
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

[O2_INTERNALIZATION](/eos/operators/o2-internalization.md) is grounded in the user model (ACA §8),
not a philosopher — by design. Cross-cultural antecedents:
[Dependent Origination](/philosophy/cross-cultural/dependent-origination.md) also grounds
O4_RELATIONALIZATION, and [Nāgārjuna](/philosophy/cross-cultural/nagarjuna.md) grounds the
[no-fixed-grounding axiom](/eos/axioms/no-fixed-grounding.md).
```

- [ ] **Step 2: Run bundle verification** (Task 1 Step 2). Expected: only `verification done` — this is the task most likely to produce `BROKEN ->` lines from a typoed path; fix any before proceeding.

- [ ] **Step 3: Add the log entry**

Edit `log.md` — insert directly under the `## 2026-07-24` heading:
```markdown
* **Update** — Replaced the spine prose in the bundle-root `index.md` with a full grounding table (7 thinkers + O2 exception + cross-cultural antecedents), previously visible only in AGENTS.md.
```

- [ ] **Step 4: Commit**

```bash
git add index.md log.md
git commit -m "feat(index): make the grounding spine a visible table on home

The thinker-to-operator map existed only in AGENTS.md, which bundle
readers never see. The table puts the philosophy-EOS bridge on the home
page, including the deliberate O2 exception and the cross-cultural
antecedent edges."
```

---

### Task 5: "Start here — four ways in" reading paths

**Files:**
- Modify: `index.md` (new section between `## What` and `## How`)
- Modify: `log.md`

**Interfaces:**
- Consumes: the spine table from Task 4 (paths avoid duplicating it).
- Produces: the `## Start here — four ways in` section; Task 6 inserts `## How` content *below* this section, and Task 7 appends after `## How`.

All 18 link targets below were verified to exist on 2026-07-24.

- [ ] **Step 1: Insert the new section before `## How`**

Edit `index.md` — old string:
```markdown
## How

How to read this bundle:
```
New string:
```markdown
## Start here — four ways in

* **The long arc — grounds sought and dissolved.**
  [Parmenides](/philosophy/ancient/parmenides.md) →
  [Plato](/philosophy/ancient/plato.md) →
  [Descartes](/philosophy/medieval-rationalist/descartes.md) →
  [Kant](/philosophy/empiricism-kant/kant.md) →
  [Nietzsche](/philosophy/nineteenth-twentieth/nietzsche.md) →
  [Derrida](/philosophy/poststructuralist/derrida.md) — the stability→destabilization story the
  whole graph tells.
* **The operator chain.** Read the operators in their default composition order
  [O1](/eos/operators/o1-foundation.md) →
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

## How

How to read this bundle:
```

- [ ] **Step 2: Run bundle verification** (Task 1 Step 2). Expected: only `verification done`.

- [ ] **Step 3: Add the log entry**

Edit `log.md` — insert directly under the `## 2026-07-24` heading:
```markdown
* **Update** — Added a "Start here — four ways in" section to the bundle-root `index.md`: the stability→destabilization arc, the default operator chain, the physics track, and the non-Western entry.
```

- [ ] **Step 4: Commit**

```bash
git add index.md log.md
git commit -m "feat(index): add four curated reading paths to home

The home page said what the graph is but not where to enter it. Four
trails through existing bricks (long arc, operator chain, physics track,
non-Western entry) give newcomers an on-ramp without adding any new
concepts."
```

---

### Task 6: Live-graph link + log/AGENTS pointer in "How"

**Files:**
- Modify: `index.md` (end of the `## How` bullet list)
- Modify: `log.md`

**Interfaces:**
- Consumes: `## How` section (baseline from Task 1, positioned after Task 5's insert).
- Produces: the final two `## How` bullets; Task 7 appends its section after the last of them.

- [ ] **Step 1: Append two bullets to the How list**

Edit `index.md` — old string:
```markdown
* The "next step for philosophy to resolve" is deliberately left unwritten — do not fill it
  without an explicit decision.
```
New string:
```markdown
* The "next step for philosophy to resolve" is deliberately left unwritten — do not fill it
  without an explicit decision.
* Prefer a picture? The bundle renders as an interactive knowledge graph on the live site:
  <https://damian0o.github.io/knowledge-bricks/>.
* Change history lives in [the change log](/log.md); authoring conventions (frontmatter, link
  rules, verification) live in `AGENTS.md` at the repo root.
```

- [ ] **Step 2: Confirm the live site URL responds**

Run: `curl -s -o /dev/null -w '%{http_code}' https://damian0o.github.io/knowledge-bricks/`
Expected: `200`. (If not 200, keep the bullet but flag the outage to the user in the task report — the URL is confirmed by ROADMAP.md and CI config, not invented.)

- [ ] **Step 3: Add the log entry**

Edit `log.md` — insert directly under the `## 2026-07-24` heading:
```markdown
* **Update** — Linked the live interactive graph (GitHub Pages) and pointed to `log.md`/AGENTS.md from the bundle-root `index.md` "How" section.
```

- [ ] **Step 4: Run bundle verification** (Task 1 Step 2). Expected: only `verification done` (the `/log.md` link resolves; the external URL is not matched by the link checker).

- [ ] **Step 5: Commit**

```bash
git add index.md log.md
git commit -m "feat(index): link the live graph and the bundle's own meta-files

Home never mentioned the rendered site; one bullet fixes that. A second
bullet tells readers where history (log.md) and authoring rules
(AGENTS.md, plain-prose mention since it is not a bundle concept) live."
```

---

### Task 7: "The open question" closing section

Standing decision honored: this task names the empty socket in home-page prose only. It creates NO new concept file and must not characterize what the answer *is* — only what would count as one.

**Files:**
- Modify: `index.md` (new final section, after the last `## How` bullet from Task 6)
- Modify: `log.md`

**Interfaces:**
- Consumes: Task 3's axioms list (the prose refers to "its three axioms") and Task 6's final bullet as the insertion anchor.
- Produces: the final section of `index.md`; nothing depends on it.

- [ ] **Step 1: Append the section at the end of `index.md`**

Edit `index.md` — old string:
```markdown
* Change history lives in [the change log](/log.md); authoring conventions (frontmatter, link
  rules, verification) live in `AGENTS.md` at the repo root.
```
New string:
```markdown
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
```

- [ ] **Step 2: Confirm no socket file was created**

Run: `git status --porcelain -- philosophy eos`
Expected: empty output (only `index.md` and `log.md` change in this task).

- [ ] **Step 3: Add the log entry**

Edit `log.md` — insert directly under the `## 2026-07-24` heading:
```markdown
* **Update** — Added "The open question" closing section to the bundle-root `index.md`, naming the deliberately empty "next step for philosophy to resolve" socket without filling it (no new node created).
```

- [ ] **Step 4: Run bundle verification** (Task 1 Step 2). Expected: only `verification done`.

- [ ] **Step 5: Commit**

```bash
git add index.md log.md
git commit -m "feat(index): close home with the open-question section

Names the deliberately empty 'next step for philosophy to resolve'
socket as the graph's destination — what it is and what filling it would
require — without creating the node or characterizing its answer,
per the standing scope decision."
```

---

### Task 8: Final whole-page review

**Files:**
- Read: `index.md`, `log.md`
- Modify: possibly `index.md` (ordering/duplication fixes only)

**Interfaces:**
- Consumes: everything above.
- Produces: the finished home page.

- [ ] **Step 1: Read the full `index.md` top to bottom** and check: frontmatter is still exactly `okf_version: "0.1"`; section order matches the region map at the top of this plan; no fact stated twice (the spine table and the reading paths must not both enumerate thinker→operator pairs); stats line still says 75 (no concept files were added).

- [ ] **Step 2: Check `log.md`** — all six new bullets sit under `## 2026-07-24`, newest first, above the `## 2026-06-22` section.

- [ ] **Step 3: Run bundle verification one last time** (Task 1 Step 2). Expected: only `verification done`.

- [ ] **Step 4: Commit only if Step 1 required fixes**

```bash
git add index.md
git commit -m "fix(index): tidy section ordering after home-page extensions

Post-assembly pass over the extended home page; content unchanged."
```
(If no fixes were needed, skip the commit — do not create an empty one.)
