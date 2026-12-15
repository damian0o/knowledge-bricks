# Source: X thread on whether text-only LLMs understand the physical world

- **Post:** Remek Kinas (@KinasRemek), 2026-12-14 —
  https://x.com/KinasRemek/status/2132596708789870986
- **Status:** partially read. Only 3 of ~49 replies were visible without an X login.
  **TODO:** read the remaining replies (needs a logged-in browser) and add any new positions to
  the [Embodied ↔ Symbolic tension](/philosophy/tensions/embodied-symbolic.md).

## Upstream trigger

- **Post:** Junhan Sun (@DavidSunok47), 2026-12-13 —
  https://x.com/DavidSunok47/status/2132123317746499813 (~7.7M views)
- A three-line announcement: he says he has "completely solved" JEPA, that a multimodal era is
  coming, and that he will open-source it. No paper, code or results attached at the time of
  reading.
- **JEPA** (Joint Embedding Predictive Architecture) is Yann LeCun's proposed route to world
  models. Instead of predicting the next token or pixel, it predicts an abstract representation
  of a missing or future part of the input (video, images). It is the engineering form of
  the bet that understanding comes from perceiving the world, not from text.
- Visible replies: LeCun answered with just 👀. The other top replies were skeptical or mocking:
  a vulgar pun announcing a rival "JIBA", and a comparison to LK-99, the 2023 room-temperature
  superconductor claim that did not hold up.
- Kinas's post (below) is the Polish-language reflection that followed this wave. As far as was
  visible, it does not quote this post directly.

## The claim (paraphrased)

A four-year-old takes in more information about the physical world through the senses than all
the text a current LLM has read. Children grasp gravity intuitively before they can speak; LLMs
trained only on text live in a closed "symbolic cage" — fluent at the statistics between concepts,
with no feel for the continuous, constrained physical world behind the symbols. Feed one every
mechanics textbook and cycling manual and it still won't know what losing your balance means.
(The framing follows Yann LeCun's well-known argument for world models.)

## Replies read so far (paraphrased)

- **Andrzej Dragan** (https://x.com/andrzejdragan/status/2132604885279363199): people do *not*
  understand gravity intuitively; everyday intuitions are badly misleading, as relativity and
  quantum theory showed. Consciousness gives the illusion of understanding. What the child has is
  prediction ("the apple will fall"), not understanding — that comes from reading general
  relativity, and its lesson is how naive one was before. In a follow-up: the estimate of a
  child's sensory information is wildly off, because the sensory stream is overwhelmingly
  redundant; its real information content is far smaller.
- **Gan (@John29355986829):** what does it matter how LLMs "understand" the world if they do the
  job? Planes fly differently from birds.
- **Leszek Bukowski** (https://x.com/LeszBuk/status/2132626368592515390): what is "intuitive
  understanding of gravity" — would a child raised in zero-g be surprised a dropped toy doesn't
  fall? Hume already took apart such "intuitive physics": habit/custom is one candidate
  explanation (his dog learned that a certain "bye" to the computer means petting time — does the
  dog understand video calls?). Second, he holds a picture theory of language: if language can
  describe the world, the two share something, so information about the world is encoded in
  language. LLMs learn human language, not a "cage".
- Sub-replies under Dragan: one says he missed the point (LLMs describe everything in words, feel
  no gravity, can't instantly separate noise from context); the rest is name-calling.

## Where it went in the bundle

- New tension axis: `philosophy/tensions/embodied-symbolic.md`.
- New bricks: Merleau-Ponty (19th–20th c.) and a new `philosophy/mind-and-machine/` cluster
  (Turing, Searle, Dreyfus, Harnad).
