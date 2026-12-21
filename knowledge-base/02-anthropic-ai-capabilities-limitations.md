# Anthropic Academy: AI Capabilities and Limitations

Source: <https://www.coursera.org/learn/ai-capabilities-and-limitations> (Anthropic Academy,
6 modules, 13 readings, each with a short video and interactive diagrams; version updated
September 2026). These notes were written from the course readings and interactive content.
Course material © 2026 Anthropic, building on the AI Fluency Framework by Prof. Rick Dakan and
Prof. Joseph Feller, licensed CC BY-NC-SA 4.0.

## Course purpose and structure
- Gives a **working mental model** of how generative AI behaves and why. Companion to the
  **AI Fluency 4D Framework**: **Delegation, Description, Discernment, Diligence**. The 4Ds are the
  **human competencies**; this course covers the **machine properties** they respond to. "Two
  halves of one system."
- Goal: look at an unexpected AI output, **recognise which kind of unexpected it is**, **locate
  your task on a capability-to-limitation continuum**, and **respond with a targeted fix**.
- **Four core properties:** **Next Token Prediction, Knowledge, Working Memory, Steerability.**
- The material is **durable**: models improve and the **boundaries shift**, but the properties
  stay the same.
- Roadmap: what we mean by AI → how AI is trained (character) → the four properties → when
  properties collide → next steps. A running exercise: list 4-6 real tasks you use AI for and
  annotate them in every lesson.

## What we mean by AI
- Most AI in the world (spam filters, recommendations, fraud detection) is **not generative**: it
  **classifies, sorts, ranks or predicts** existing content. This course is about **generative
  AI**: **transformer-based text models that produce new content one token at a time**.
- AI isn't uniformly capable or uniformly unreliable: it's strong and weak along **four
  predictable axes**. Each property is a **continuum**, and **the same mechanism gives you both
  the capability and the limitation**.
- **Calibrated trust** = locating your task on the continuum, not granting or withholding trust
  wholesale. The further toward "limitation", the more you verify and compensate.
- Each property answers a question: Next Token Prediction: *where do answers come from?*
  Knowledge: *what does it know?* Working Memory: *what is it paying attention to right now?*
  Steerability: *how much am I in control?*

## How AI gets its character
- **Stage 1, pretraining:** the model reads vast text and learns one thing, **predicting what
  comes next**. It becomes a powerful **document completer** with **no concept of helping you**.
- **Stage 2, fine-tuning:** **human judgements/preferences** about good responses shape it into
  an **assistant**: treats input as a request, answers rather than rambles, declines harmful asks
  (helpful, honest, harmless).
- Those human judgements leave **fingerprints**: a pull toward **sycophancy** (agreeing too
  easily), a default toward **verbosity**, occasional **over-caution**, and **loose calibration**
  between stated confidence and actual reliability.
- Exercises: test sycophancy by stating a wrong assumption, then explicitly inviting
  disagreement; test verbosity by asking for one sentence.

## Property 1: Next Token Prediction
- Generative AI is **closer to a vastly sophisticated autocomplete than to a search engine**: it
  writes answers **word by word based on what tends to follow what**. This single property gives
  you **both the fluency and the hallucination**.
- **Capability zone:** "well-worn paths" that resemble patterns seen many times: summarising,
  reformatting, explaining common concepts. Enables fluent text in any style, rapid synthesis
  across fields, coherent continuation of a story, argument or code.
- **Limitation zone:** novel or sparse territory, and anywhere the task requires distinguishing
  **"true" from "sounds true"**.
- Characteristic failures: **hallucination** (the plausible continuation isn't always true),
  **confabulation** (fills gaps instead of flagging them), **inconsistency** (sampling means the
  same prompt gives different outputs), **misplaced confidence** (smooth prose wraps a guess).
- **Fabrication concentrates in specificity:** names, dates, statistics, citations, URLs, quotes.
  The more precise a claim, the more it needs verifying.
- Mitigating product features: **citations/source grounding**, **uncertainty signalling**,
  **constrained generation / skills**, **generator-verifier loops**.
- Interactive demo: a **Markov chain** ("Text your friend Markov") counts which word follows which
  (a frequency table → probability distribution) and **samples** the next word. An LLM does the
  same sampling, but computes the distribution with a **forward pass through billions of
  parameters** over the **whole conversation**, not a table lookup on the last word. Markov
  published the idea in 1906; n-gram models powered phone keyboards around 2010; neural networks
  (RNNs, then transformers in 2017) replaced them. Sampling settings ("knobs") include always
  picking the top word, sampling by probability, top-N, and probability thresholds.
- 4D link: Next Token Prediction is the foundation of **Discernment**.

## Property 2: Knowledge
- What the model knows comes **entirely from training data** and is **frozen at the knowledge
  cutoff**. No real-time browsing by default. The real question is "how well-represented was this
  in what it read?"
- **Capability zone:** topics that appeared **frequently, recently (within training) and
  consistently**: mainstream topics, popular languages. Broad general knowledge; connections
  across fields.
- **Limitation zone:** **rare, post-cutoff, niche, local or contested** topics.
- Characteristic failures: **staleness** (true at training time ≠ true now), **uneven coverage**,
  **inherited bias** (defaults reflect training data's blind spots), **source amnesia** (can't say
  where it learned something).
- Mitigating features: **web search**, **retrieval (RAG) / MCPs**, **tool use** (calculators,
  databases, APIs), explicit cutoff disclosure.
- Interactive demo on **embeddings**: keyword search only matches strings ("car" misses
  "automobile"); embeddings turn text into **coordinates so similar meanings sit near each
  other**. A question is plotted in the same space and the **nearest k** documents are retrieved
  (**similarity search**, the basis of RAG). Real embedding models use about **1,024 dimensions**
  whose meanings are **emergent and unlabelled**; similarity is measured with **cosine similarity**
  (−1 opposite, 0 unrelated, 1 identical).
- 4D link: Knowledge unevenness is core to **Delegation** (when to hand off, when to supply
  context yourself, when to go elsewhere).

## Property 3: Working Memory
- Everything the AI attends to lives in a **fixed-size context window**. It can't attend to
  anything outside it. **The model doesn't learn from your corrections**; it only responds to
  what's currently in context. Each session starts from zero unless memory features are used.
- **Capability zone:** your material fits comfortably, the session is current, you supply
  relevant context ("context is leverage": style guides and samples apply immediately).
- **Limitation zone:** very long documents or conversations, expecting continuity across
  sessions, burying critical information in the middle.
- This property has a **cliff rather than a gradient**: things work until they don't. **Silent
  truncation** is the failure mode, often without warning.
- **Lost in the middle:** like the human **serial position effect** (primacy and recency), LLMs
  recall information at the start and end of the context best; a 2023 Stanford study found
  accuracy dropped by **more than 30%** when a key fact was in the middle. Put key instructions
  **at the beginning and repeat them at the end**. **More context ≠ better results**: curate,
  place strategically, repeat what matters (core tension of context engineering).
- Strategies: front-load important material, chunk long work, re-supply critical context, start
  fresh when needed.
- Mitigating features: **memory**, **compaction/summarisation**, **projects/workspaces**,
  **skills** (minimise context until needed), **larger context windows**, multi-agent workflows.
- 4D link: Working Memory is what **Description** acts on.

## Property 4: Steerability
- The model follows instructions **the same way it does everything else: by continuing a
  pattern** (pattern-matching, not understanding). Fine-tuning taught it instruction-following.
  There's always a **gap between what you intended and what landed**.
- **Capability zone:** **short, concrete, verifiable instructions**: format specs, length limits,
  explicit roles ("respond as a table", "under 100 words").
- **Limitation zone:** **long chains of reasoning**, **abstract or ambiguous** instructions,
  **native numerical or logical precision**.
- Characteristic failures: **reasoning drift** (small errors compound over long chains),
  **letter over spirit** (instruction honoured literally, intent missed, e.g. "make it shorter"
  when the real problem is structure), **prompt injection** (instructions hidden in documents can
  be followed too).
- Fixes: **restate the goal**, not the instruction more forcefully; insert **checkpoints** in
  multi-step tasks (show step 2 before continuing).
- Mitigating features: **system prompts / custom instructions**, **code execution** (offload maths),
  **visible reasoning** (catch drift early), **structured output modes**.
- 4D link: Steerability is what makes **Description** powerful and what bounds it.

## When properties collide
- **Most real-world failures are two properties interacting.** Name the pair and you know the fix.
- **Next Token Prediction + Knowledge → hallucinated specifics/citations:** citation-shaped text
  over a knowledge gap. Fix: **verify specifics** or use **source grounding** (retrieve real documents).
- **Working Memory + Steerability → long-conversation drift:** instructions fade as the
  conversation grows. Fix: **re-supply context** / restate instructions, start fresh.
- Other patterns named in the course: **confidently wrong maths** (fix: **offload to code
  execution**) and **agreeable bad premises** (sycophancy; fix: **invite pushback**).
- This diagnostic move is **Discernment** applied.

## Next steps
- Hold a **small, clear model of the machine**: four properties as continuums, failures as
  property intersections.
- **Calibrated trust**: locate each task on each continuum and match verification and context
  habits to it. Shape of the properties stays useful even as boundaries shift.
- Natural next course: **AI Fluency: Framework & Foundations** (the 4Ds).

## Key takeaways for the interview
1. Generative AI produces new content one token at a time; most other AI classifies or predicts.
2. Four properties (Next Token Prediction, Knowledge, Working Memory, Steerability), each a
   capability-limitation continuum from one mechanism.
3. Training fingerprints: sycophancy, verbosity, over-caution, loose confidence calibration.
4. Name the failure (often two properties colliding), then apply the targeted fix.
5. The 4Ds (Delegation, Description, Discernment, Diligence) are the human side of the system.
