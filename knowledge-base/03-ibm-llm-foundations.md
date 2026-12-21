# IBM Technology: LLM foundations

Study notes for six IBM Technology videos, written from the videos' transcripts (full text in
[`transcripts-raw/`](transcripts-raw/)). Each section ends with the **key points** an
interviewer should expect in a good answer.

---

## How LLMs work
Video: [How Large Language Models Work](https://www.youtube.com/watch?v=5sLYAQS9sWQ) · transcript `01`

- GPT = **Generative Pre-trained Transformer**, an LLM that generates human-like text.
- An LLM is an instance of a **foundation model**: pre-trained on large amounts of unlabelled,
  self-supervised data, so it learns patterns that generalise. LLMs apply this to text and
  text-like things such as code.
- Scale: models can be tens of GB in size and trained on potentially **petabytes** of text
  (1 GB ≈ 178 million words). A **parameter** is a value the model can change as it learns; more
  parameters = more complex model. **GPT-3: 45 TB of data, 175 billion parameters.**
- **LLM = data + architecture + training.** Architecture: a neural network, the
  **transformer**, which understands each word in relation to every other word in the sentence.
- Training: the model learns to **predict the next word** ("the sky is…"): it starts with
  random guesses ("bug") and adjusts its parameters each iteration to reduce the difference
  between prediction and actual outcome until it reliably says "blue".
- **Fine-tuning** on a smaller, specific dataset turns a general model into an expert at a task.
- Business applications: **customer-service chatbots** (freeing human agents for complex
  issues), **content creation** (articles, emails, social posts, scripts), **software
  development** (generating and reviewing code).
- **Key points:** foundation model · data/architecture/training · next-word prediction with
  parameter adjustment · fine-tuning · three business uses.

## AI, machine learning, deep learning and generative AI
Video: [AI, Machine Learning, Deep Learning and Generative AI Explained](https://www.youtube.com/watch?v=qYNweeDHiyU) · transcript `02`

- Nested circles (Venn diagram): **AI ⊃ machine learning ⊃ deep learning ⊃ generative AI.**
- **AI:** simulating with a computer something that matches or exceeds human intelligence
  (ability to learn, infer, reason). Early AI: research, Lisp/Prolog, **expert systems** (1980s-90s).
- **Machine learning:** the machine learns from lots of data instead of being explicitly
  programmed; it discovers **patterns**. Good at **predictions** and spotting **outliers/anomalies**
  (useful in cybersecurity). More training data = more confident predictions. Popular in the 2010s.
- **Deep learning:** uses **neural networks** with **multiple layers** that mimic the brain.
  Can be unpredictable and hard to explain why a result was produced.
- **Generative AI:** built on **foundation models** (e.g. **large language models**). Like
  autocomplete, but predicting the next sentence, paragraph or whole document. Generates **new
  content** (text, audio, video, **deepfakes**, chatbots), and can summarise. Music analogy: all
  notes exist, yet new songs are still created from recombination.
- Foundation models changed the adoption curve: AI went from "5-10 years away" to everywhere.
- **Key points:** correct nesting and a definition of each layer · ML learns patterns from data ·
  deep learning = layered neural networks, less explainable · gen AI creates new content via
  foundation models.

## Transformers
Video: [What are Transformers?](https://www.youtube.com/watch?v=ZXiruGOCn9s) · transcript `03`

- Example: GPT-3 (third-generation generative pre-trained transformer), an **auto-regressive**
  language model; it wrote a (bad) banana joke that still follows a joke's pattern.
- A transformer **transforms one sequence into another**, e.g. translating English to French.
- Two parts: an **encoder** (works on the input sequence; layers produce encodings of which parts
  of the input are relevant to each other) and a **decoder** (uses those encodings to generate the
  output sequence). This is **sequence-to-sequence learning**: predict the next word of the output.
- **Semi-supervised learning:** pre-trained unsupervised on a large unlabelled dataset, then
  fine-tuned with supervised training.
- Unlike **recurrent neural networks (RNNs)**, transformers don't have to process data in order.
  The **attention mechanism** provides context for each item in the sequence, and transformers
  can run in **parallel**, which vastly speeds up training.
- Uses: translation, document summaries, generating new documents (blog posts), playing chess,
  image processing rivalling CNNs.
- **Key points:** sequence-to-sequence · encoder/decoder · attention gives context · parallel
  processing (vs RNNs) · basis of GPT/LLMs.

## Context windows
Video: [What is a Context Window? Unlocking LLM Secrets](https://www.youtube.com/watch?v=-QVoIxEpFkM) · transcript `04`

- The context window is the LLM's **working memory**: it sets how long a conversation can be
  before the model forgets earlier details. When a conversation exceeds it, earlier messages are
  no longer available; the model guesses what came before, which can cause **hallucinations**.
- Measured in **tokens**. A token can be a character, part of a word, a whole word or a short
  phrase ("a" in "a car" is a token; "amoral" = "a" + "moral"; the "a" in "cat" is not). The tool is
  a **tokenizer**; rule of thumb: **1 English word ≈ 1.5 tokens** (100 words ≈ 150 tokens).
- Transformers use **self-attention**, computing how relevant each token is to every other token;
  the window is the maximum number of tokens the model can attend to at once.
- Sizes grew from about **2,000 tokens** in early LLMs to **128,000** (IBM Granite 3) and more.
- What fills it: user prompts, model responses, the hidden **system prompt**, attached
  **documents** and source code, and **RAG** content retrieved from external sources.
- Challenges of long windows: (1) **compute scales quadratically**: double the tokens →
  four times the processing; (2) **performance**: models do best when relevant information is at
  the **beginning or end** and worse when it's in the **middle** (2023 paper); (3) **safety**: a
  bigger attack surface for adversarial prompts and **jailbreaks** hidden deep in the input.
- **Key points:** working memory measured in tokens · what fills it · overflow = forgetting ·
  trade-offs: compute, lost-in-the-middle, safety.

## Hallucinations
Video: [Why Large Language Models Hallucinate](https://www.youtube.com/watch?v=cfqtFvWOfg0) · transcript `05`

- Examples in the video: Earth-Moon distance stated as 54 million km (that's Mars); Bard's false
  claim that the James Webb telescope took the first exoplanet picture (first was 2004).
- Definition: outputs that **deviate from facts or contextual logic**, from minor inconsistencies
  to completely fabricated or contradictory statements: "plausible-sounding nonsense".
- Four types (by granularity): **sentence contradiction** (contradicts an earlier sentence),
  **prompt contradiction** (contradicts the prompt, e.g. a negative review when asked for a
  positive one), **factual contradiction** (wrong facts), **nonsensical/irrelevant** information.
- Causes (the model is something of a black box): (1) **data quality**: training data contains
  noise, errors, biases, inconsistencies (e.g. scraped Reddit), and may not cover the topic;
  (2) **generation method**: decoding techniques have biases/trade-offs (fluency vs diversity,
  coherence vs creativity, accuracy vs novelty; e.g. beam search favours generic high-probability
  words); (3) **input context**: unclear, inconsistent or contradictory prompts (the Garfield
  "can cats speak English?" example).
- Reducing them: (1) **clear, specific prompts**; (2) **active mitigation** with generation
  settings, e.g. **lower temperature** = more focused output, higher = more creative but more
  hallucination risk; (3) **multi-shot prompting**: give several examples of the desired output.
- **Key points:** definition and types · three causes · three mitigation strategies.

## Reasoning models
Video: [What Are Large Reasoning Models?](https://www.youtube.com/watch?v=enLbj0igyx4) · transcript `17`

- LLMs predict the next token by statistical pattern matching. **Large reasoning models (LRMs)**
  **think before they talk**: they sketch a plan, weigh options and double-check calculations
  before producing the answer, using an internal **chain of thought** to test hypotheses and
  discard dead ends.
- Fine for an LLM: a fun social-media post. Needs an LRM: debugging a gnarly stack trace, tracing
  cash flow through shell companies.
- How they're built: start with a **pre-trained LLM** → **reasoning-focused fine-tuning** on
  curated logic puzzles, multi-step maths and coding tasks with full chain-of-thought answer keys
  → **reinforcement learning**, rewarded by humans (**RLHF**) or by **process reward models**
  that judge each reasoning step → optionally **distillation** (a larger teacher model's
  reasoning traces train a smaller model).
- **Inference-time / test-time compute:** harder questions get more thinking time; the model may
  run several chains of thought and vote, backtrack with tree search, or call tools (calculator,
  database, code sandbox).
- Pros: complex multi-step reasoning, better decisions, **less prompt engineering** (no need
  for "let's think step by step"). Cons: **higher compute cost** (VRAM, energy, cloud bill) and
  **higher latency**. Today's top benchmark scorers tend to be reasoning models.
- **Key points:** plan/verify before answering · built with fine-tuning + RL · test-time compute ·
  accuracy vs cost/latency trade-off, so pick them for complex tasks only.
