# IBM Technology: data, retrieval and context

Study notes for five IBM Technology videos, written from the videos' transcripts (full text in
[`transcripts-raw/`](transcripts-raw/)).

---

## Embeddings
Video: [What are Word Embeddings?](https://www.youtube.com/watch?v=wgfSDrqYMJ4) · transcript `07`

- Word embeddings represent words as **numeric vectors** that capture semantic relationships
  and context: **similar meanings are close together**; distance and direction encode similarity.
- Needed because most machine-learning algorithms **can't process raw text**; they need numbers.
- NLP uses: **text classification** (spam detection, topic categorisation), **named entity
  recognition** (people, places, organisations), **word similarity and analogy** (king : queen ::
  man : woman), **question answering**, clustering articles, finding similar documents,
  recommendations.
- Creation: train a model on a large corpus (e.g. all of Wikipedia): preprocess (tokenise,
  remove stopwords/punctuation), use a **sliding context window** of target and context words,
  train to predict words from context, adjusting parameters to minimise errors.
- Toy example: 3-dimensional vectors: apple and orange close; happy and sad opposite directions.
  Real embeddings have **hundreds of dimensions**.
- Two approaches: **frequency-based** (e.g. **TF-IDF**: highlights words frequent in one document
  but rare across the corpus, like "espresso" in a coffee document) and **prediction-based**
  (learns associations such as dog ↔ bark, wag, tail).
- Models: **Word2Vec** (Google, 2013): **CBOW** predicts a target word from its context;
  **skip-gram** predicts context words from a target word. **GloVe** (Stanford, 2014): uses global
  co-occurrence statistics.
- Traditional embeddings give each word one fixed vector; **transformers** use **contextual
  embeddings**: "bank" differs in "deposit money at the bank" vs "the bank of a river".
- **Key points:** words → vectors · similar meaning = close · why (ML needs numbers) · frequency vs
  prediction methods · static vs contextual.

## Vector databases
Video: [What is a Vector Database?](https://www.youtube.com/watch?v=t9IDoenf-lo) · transcript `08`

- Database history: **SQL** (structured data in tables) → **NoSQL** (unstructured documents;
  real-time web apps, big data) → **graph** (nodes and relationships) → **vector databases**
  (built for AI applications).
- Two concepts: a **vector** is an array of numbers representing any complex object (image, text,
  document, audio); an **embedding** is the set of vectors stored in a multi-dimensional format so
  that related items can be grouped and compared.
- Use cases: **LLMs / chatbots** using natural-language processing to understand semantic
  relationships (a car is similar to an engine); **image, video and voice recognition** (audio
  represented numerically and compared); **similarity search** and **recommendation engines**.
- Benefits over storing vectors in SQL/NoSQL: (1) **flexibility**: insert any unstructured data
  (docs, images, text, speech) without much preparation; (2) **scalability**: millions or billions
  of vectors; (3) **speed and performance**: indexed vectors, low-latency queries.
- The presenter recommends a **polyglot** architecture (several database types together) and
  exploring open-source vector databases.
- (Wider context from the AI-stack and RAG videos: vector databases are where external data is
  stored as embeddings so a model can **retrieve relevant context quickly** in RAG.)
- **Key points:** stores data as vectors/embeddings · finds items by similarity, not exact match ·
  handles unstructured data · flexible, scalable, fast · used for chatbots, search, recommendations, RAG.

## Retrieval-augmented generation (RAG)
Video: [What is Retrieval-Augmented Generation?](https://www.youtube.com/watch?v=T-D1OfcDW1M) · transcript `09`

- Presenter: Marina Danilevsky, IBM Research. Anecdote: she told her kids **Jupiter has the most
  moons (88)** from an old article. Two problems: **no source** and **out of date**; NASA now
  says **Saturn (146)**. LLMs show the same two problems, answering confidently from training.
- RAG adds a **content store** (open like the internet, or closed like company documents or
  policies). The LLM is instructed to **first retrieve relevant content**, combine it with the
  question, and only then generate. The prompt now has **three parts: instruction + retrieved
  content + user question**, and the answer can give **evidence**.
- Fixes "out of date": **update the data store instead of retraining** the model.
- Fixes "no source": the model pays attention to **primary source data**, so it is **less likely
  to hallucinate or leak data**, and it can say **"I don't know"** when the store can't answer.
- Downside: if the **retriever** isn't good enough, the model may lack the best grounding, and an
  answerable question may go unanswered. IBM works on improving both **retriever** and **generator**.
- **Key points:** retrieve then generate · grounding in current, trusted sources · cite evidence ·
  no retraining needed · "I don't know" · quality depends on retrieval.

## Prompt engineering vs context engineering
Video: [Context Engineering vs. Prompt Engineering](https://www.youtube.com/watch?v=vD0E3EUb8-8) · transcript `10`

- **Prompt engineering:** crafting the input text (instructions, examples, formatting cues) that
  steers the LLM. **Context engineering:** the broader discipline of **programmatically assembling
  everything the LLM sees** at inference: prompts plus retrieved documents, memory and tools.
- "Agent Graeme" example: books a hotel in **Paris, Kentucky** instead of Paris, France (could
  have checked the calendar or looked up the conference with a tool), then a €900/night Ritz
  (lacked the company **travel policy** in context).
- Prompt-engineering techniques: **role assignment** (e.g. "senior Python developer reviewing for
  security"), **few-shot examples** (show 2-3 input/output pairs, e.g. exact JSON format),
  **chain-of-thought** ("let's think step by step"; popular before RL-trained reasoning models),
  **constraint setting** ("limit to 100 words", "only use the provided context").
- Context-engineering components: **memory** (short-term: summarise long conversations to fit the
  window; long-term: **vector databases** for preferences, past trips), **state management**
  (where are we in a multi-step process?), **RAG** with **hybrid search** (semantic + keyword) that
  returns only relevant sections, **tools** with clear descriptions (what, when, constraints),
  and **dynamic prompts**: a base prompt filled at runtime, maybe **80% dynamic content, 20%
  static instructions**.
- "Prompt engineering gives you better questions; context engineering gives you better systems."
- **Key points:** definitions · prompt ⊂ context · techniques of each · why agents need context
  engineering (memory, state, RAG, tools).

## Synthetic data
Video: [What is Synthetic Data?](https://www.youtube.com/watch?v=HIusawrGBN4) · transcript `23`

- Definition: information **artificially generated** rather than produced by real-world events;
  computer-generated from existing datasets or from algorithms/models to **replicate the
  properties of real data**. Ranges from simple synthesis to deep learning.
- Why: real data is **hard to get** or **sensitive/confidential** (financial records, medical
  histories).
- Advantages: **cheap**, **easy to produce**, and **perfectly labelled**.
- Uses: training data-hungry ML models, then transferring them to real data (Gartner: by 2025,
  70% less real data needed); **fraud detection** probing models for security flaws; **autonomous
  vehicles** testing on road layouts that don't exist; generated to **minimise bias** in real
  datasets for fairer models.
- Challenges: can't capture all **real-world variety** or **unanticipated events** (Leicester
  City winning the Premier League in 2015 at 5,000-to-1).
- Generation: define the data needed, identify sources, generate to spec. Methods: **manipulate
  existing data** (add noise, transform), **GANs** (generative adversarial networks), and
  **statistical generators** following specific distributions.
- **Key points:** definition · privacy/scarcity reasons · cheap and well labelled · use cases ·
  real-world-variety limitation · generation methods.
