# Andrej Karpathy: Deep Dive into LLMs like ChatGPT

Source: <https://www.youtube.com/watch?v=7xTGNNLPyMI> (about 3.5 hours, 2025). Study notes
organised by the video's sections, checked against the full transcript
([`transcripts-raw/00-karpathy-deep-dive-into-llms-like-chatgpt.md`](transcripts-raw/00-karpathy-deep-dive-into-llms-like-chatgpt.md)).

## 1. Pretraining data
- Start by downloading and filtering a huge amount of public internet text (example: Hugging Face's
  **FineWeb** dataset, about 44 TB / ~15 trillion tokens).
- Filtering steps: URL filtering (block spam, malware, adult sites), text extraction from HTML,
  language filtering (e.g. keep pages that are mostly English), de-duplication, removal of
  personally identifiable information (PII).
- **Key points:** an LLM's knowledge comes from this data; quality and diversity of data matter.

## 2. Tokenization
- Neural networks need a finite set of symbols. Text is turned into **tokens** using **byte-pair
  encoding (BPE)**, which merges frequent byte pairs into new symbols.
- GPT-4 uses about **100,000 tokens** (vocabulary of 100,277). A token is often a word or part of
  a word; spaces and capitals change tokenization. Tool shown: Tiktokenizer.
- **Key points:** models see tokens, not letters. This explains weaknesses with spelling, counting
  letters ("how many r's in strawberry"), and some character-level tasks.

## 3. Neural network training
- The model reads a window of tokens (the **context**) and predicts **the next token** as a
  probability distribution over the vocabulary.
- Training adjusts billions of **parameters (weights)** so that predictions match the actual next
  token in the data. The internals are a **Transformer**: a big mathematical expression with
  attention and MLP blocks.
- **Inference** = generating new text: sample a token from the distribution, append it, repeat.
  Sampling is **stochastic**, so the same prompt can give different outputs.
- Example: reproducing **GPT-2** (2019, 1.6B parameters, 1,024-token context, trained on ~100B
  tokens). Training today costs far less because of better data, hardware (GPUs such as NVIDIA
  H100) and software.

## 4. Base models
- The result of pretraining is a **base model**: an "internet document simulator" that continues
  text. It is not yet an assistant. Example: Llama 3.1 405B base model.
- Its knowledge is a **lossy, compressed "vague recollection"** of the internet stored in the
  parameters. It may **regurgitate** frequently seen text (e.g. Wikipedia pages) word for word and
  **hallucinate** about things it has not seen.
- Base models can still be useful through **few-shot prompting** (in-context learning): give a few
  examples in the prompt and let it continue the pattern.

## 5. Post-training: supervised fine-tuning (SFT)
- To make an assistant, continue training on a much smaller dataset of **conversations** written
  by human labelers following labeling instructions (helpful, truthful, harmless), now often
  assisted by LLMs and synthetic data (e.g. the UltraChat dataset). Conversations use special tokens to mark turns.
- Pretraining takes months; SFT is much shorter.
- **Key point:** when you talk to ChatGPT you are talking to a **statistical simulation of a human
  labeler** following the company's instructions, not a magical intelligence.

## 6. LLM psychology
- **Hallucinations:** the model imitates the confident style of training answers even when it does
  not know. Mitigations: (1) train the model to say "I don't know" by probing what it doesn't know
  and adding refusal examples; (2) let it use **tools** such as **web search** to fetch facts.
- **Parameters = vague recollection; context window = working memory.** Information placed in the
  context window is directly accessible and far more reliable. Paste documents in rather than
  relying on memory.
- **Knowledge of self:** the model has no persistent self; asking "what model are you?" gives an
  answer from training data unless the developer hard-codes it in data or a system prompt.
- **Models need tokens to think:** each token gets a fixed, limited amount of computation, so
  complex reasoning should be spread over many tokens (show working step by step). Asking for the
  answer immediately makes errors more likely. Using a **code tool** (e.g. Python) for arithmetic
  and counting is more reliable than "mental arithmetic".
- **Jagged intelligence ("Swiss cheese" capabilities):** models can solve hard problems yet fail
  simple ones (e.g. saying 9.11 > 9.9). Use them as tools and verify their work.

## 7. Post-training: reinforcement learning (RL)
- Analogy with a textbook: pretraining = reading exposition; SFT = studying worked examples;
  **RL = practice problems** where only the final answer is given.
- The model tries many solutions; solutions that reach the correct answer are reinforced. The model
  discovers its own reasoning strategies.
- **Reasoning / "thinking" models** (e.g. DeepSeek-R1, OpenAI o-series) are trained with RL and
  produce long chains of thought, re-checking their work ("aha moments"). Better for maths and
  code; overkill for simple factual questions.
- **AlphaGo** comparison: RL let it surpass human players (move 37), while imitation alone cannot
  exceed humans.
- **RLHF (RL from human feedback)** is used for unverifiable tasks (jokes, poems): humans rank
  outputs, a **reward model** is trained to imitate them, and the LLM is optimised against it.
  Benefit: ranking is easier than writing. Drawback: the reward model can be **gamed**
  (adversarial outputs score high), so RLHF can only run for a limited time; it is not "true" RL.

## 8. Preview and where to find models
- Coming: multimodal models (audio, images, video), **agents** doing longer tasks with human
  supervision, computer use, test-time training.
- Track models on leaderboards such as LM Arena and the AI News newsletter; use proprietary models via the providers'
  websites; run open-weight models locally (e.g. LM Studio) or via hosts like together.ai.

## Key takeaways for the interview
1. LLMs are trained in stages: pretraining → SFT → RL (incl. RLHF).
2. They predict the next token; output is probabilistic.
3. Knowledge in parameters is lossy; put important facts in the context window.
4. Hallucinations come from imitating confident answers; mitigate with "I don't know" training and tools.
5. Use LLMs as tools: check their work, especially on counting, spelling and arithmetic.
