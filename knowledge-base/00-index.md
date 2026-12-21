# Knowledge base index

The interview draws only on the materials listed in the assignment. Each file contains study notes
with **Key points** that the interviewer uses to grade answers.

| File | Source(s) | Topics |
| --- | --- | --- |
| [01-karpathy-deep-dive-llms.md](01-karpathy-deep-dive-llms.md) | Karpathy, *Deep Dive into LLMs like ChatGPT* | Pretraining data, tokenization, next-token prediction, base models, SFT, hallucinations, working memory, "models need tokens to think", jagged intelligence, RL, reasoning models, RLHF |
| [02-anthropic-ai-capabilities-limitations.md](02-anthropic-ai-capabilities-limitations.md) | Anthropic Academy, *AI Capabilities and Limitations* | 4D framework link, generative vs other AI, training fingerprints (sycophancy, verbosity), next token prediction, knowledge, working memory, steerability, when properties collide |
| [03-ibm-llm-foundations.md](03-ibm-llm-foundations.md) | IBM videos 1-5, 17 | How LLMs work · AI/ML/deep learning/generative AI · transformers · context windows · hallucinations · reasoning models |
| [04-ibm-data-retrieval-context.md](04-ibm-data-retrieval-context.md) | IBM videos 7-10, 23 | Embeddings · vector databases · RAG · prompt vs context engineering · synthetic data |
| [05-ibm-agents-tools-systems.md](05-ibm-agents-tools-systems.md) | IBM videos 6, 11-16, 18 | Tool calling · MCP vs API · AI agents · business workflows · agent skills · memory · AI stack · probabilistic vs deterministic (agents vs business rules) |
| [06-ibm-trust-evaluation-business.md](06-ibm-trust-evaluation-business.md) | IBM videos 19-22, 24 | Prompt injection · benchmarks · LLM as a judge · explainability · selecting AI use cases |
| [question-bank.md](question-bank.md) | All of the above | Example questions at three difficulty levels |

## The 24 IBM Technology videos (numbering as in the assignment)

1. How Large Language Models Work: <https://www.youtube.com/watch?v=5sLYAQS9sWQ>
2. AI, Machine Learning, Deep Learning and Generative AI Explained: <https://www.youtube.com/watch?v=qYNweeDHiyU>
3. What are Transformers?: <https://www.youtube.com/watch?v=ZXiruGOCn9s>
4. What is a Context Window?: <https://www.youtube.com/watch?v=-QVoIxEpFkM>
5. Why Large Language Models Hallucinate: <https://www.youtube.com/watch?v=cfqtFvWOfg0>
6. AI Agents vs Business Rules: <https://www.youtube.com/watch?v=i1ZmNUbRGD4>
7. What are Word Embeddings?: <https://www.youtube.com/watch?v=wgfSDrqYMJ4>
8. What is a Vector Database?: <https://www.youtube.com/watch?v=t9IDoenf-lo>
9. What is Retrieval-Augmented Generation?: <https://www.youtube.com/watch?v=T-D1OfcDW1M>
10. Context Engineering vs. Prompt Engineering: <https://www.youtube.com/watch?v=vD0E3EUb8-8>
11. What is Tool Calling?: <https://www.youtube.com/watch?v=h8gMhXYAv1k>
12. MCP vs API: <https://www.youtube.com/watch?v=7j1t3UZA1TY>
13. What are AI Agents?: <https://www.youtube.com/watch?v=F8NKVhkZZWI>
14. Building AI Agents for Real-World Problems & Workflows: <https://www.youtube.com/watch?v=4Vg2aVtrX8k>
15. What AI Agent Skills Are and How They Work: <https://www.youtube.com/watch?v=Lg-meK5IU8Q>
16. The Four Types of Memory Every AI Agent Needs: <https://www.youtube.com/watch?v=BacJ6sEhqMo>
17. What Are Large Reasoning Models?: <https://www.youtube.com/watch?v=enLbj0igyx4>
18. What Is an AI Stack?: <https://www.youtube.com/watch?v=RRKwmeyIc24>
19. What Is a Prompt Injection Attack?: <https://www.youtube.com/watch?v=jrHRe9lSqqA>
20. What are Large Language Model Benchmarks?: <https://www.youtube.com/watch?v=kDY4TodQwbg>
21. LLM as a Judge: <https://www.youtube.com/watch?v=trfUBIDeI1Y>
22. What is Explainable AI?: <https://www.youtube.com/watch?v=jFHPEQi55Ko>
23. What is Synthetic Data?: <https://www.youtube.com/watch?v=HIusawrGBN4>
24. Select the right AI use case for your business: <https://www.youtube.com/watch?v=C1ecR-sIE1A>

## How these notes were made

- **IBM videos and Karpathy video:** the full YouTube transcripts were downloaded and are stored in
  [`transcripts-raw/`](transcripts-raw/) (files numbered as above; `00` is Karpathy). The topic
  notes were written from these transcripts, so names, examples and numbers match the videos.
- **Anthropic Academy course:** the 13 course readings (with their interactive diagrams) were
  read directly on Coursera, and `02-anthropic-ai-capabilities-limitations.md` was written from
  them. The short lesson videos have no published transcript; their key takeaways appear in the
  readings.
- When notes and a transcript differ, the transcript wins.
