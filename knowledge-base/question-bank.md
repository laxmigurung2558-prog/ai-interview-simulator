# Question bank

Example questions for the interviewer. Use them as inspiration: rephrase them and vary the
selection so that each interview is different. Grade answers against the **Key points** in the
topic file shown in brackets.

## Level 1: basic understanding (definitions)

1. In simple terms, how does a large language model generate text? [03, 01]
2. What is the difference between AI, machine learning, deep learning and generative AI? [03]
17. What are the three components of an LLM according to IBM (data, architecture, training)? [03]
18. What are the four types of hallucination IBM describes? [03]
3. What is a token, and why do LLMs work with tokens instead of letters? [01]
4. What is a context window? [03, 02]
5. What is a hallucination in an LLM? [03]
6. What is an embedding? [04]
7. What is a vector database used for? [04]
8. What does RAG stand for, and what does it do? [04]
9. What is an AI agent? [05]
10. What is tool calling? [05]
11. What is a prompt injection attack? [06]
12. What is an LLM benchmark? [06]
13. What is synthetic data? [04]
14. What is explainable AI? [06]
15. What is the difference between a base model and an assistant model? [01]
16. What are the four core properties of AI covered in Anthropic's *AI Capabilities and Limitations* course? [02]

## Level 2: applied understanding (how / why / compare)

1. Why do LLMs hallucinate, and name two ways to reduce hallucinations. [03, 01]
2. How does RAG reduce hallucinations, and what is its main limitation? [04]
3. What is the difference between prompt engineering and context engineering? [04]
4. Explain the difference between an API and MCP. Why was MCP created? [05]
5. Describe the four types of memory an AI agent needs, with one example each. [05]
6. Why is a probabilistic AI system not suitable for every business decision? Give an example where a deterministic rule is better. [05]
7. What is the attention mechanism in a transformer, and why was it important? [03]
8. What are the trade-offs of a very large context window? [03]
9. How is a reasoning model different from a standard LLM, and when is it worth the extra cost? [03, 01]
10. Karpathy says "models need tokens to think". What does that mean for how you should prompt them? [01]
11. Explain the three stages of training an assistant like ChatGPT. [01]
12. What is RLHF, and what is one of its weaknesses? [01]
13. What are the limitations of LLM benchmarks when choosing a model for your company? [06]
14. What is LLM-as-a-judge, and what biases does it have? [06]
15. What is an agent skill, and what is progressive disclosure? [05]
16. Direct vs indirect prompt injection: what is the difference? [06]
17. Give an example where knowledge and working memory "collide" to cause a bad output, and how you would fix it. [02]
18. What is steerability, and what is sycophancy? [02]
22. What "fingerprints" does fine-tuning leave on an AI assistant's behaviour? [02]
23. Why does the course say working memory has a "cliff" rather than a gradient? [02]
24. What is "letter over spirit", and how do you fix it? [02]
19. Compare traditional and embedded tool calling. [05]
20. What are the three primitives an MCP server can expose? [05]
21. What is the difference between a compound AI system and an AI agent? [05]

## Level 3: business judgement (scenarios)

1. Your accounting team wants an AI assistant that answers questions about internal expense policies. How would you design it so the answers are accurate and up to date? (Expect: RAG over policy documents, vector database, citations, "I don't know", evaluation, access control.) [04, 06]
2. A manager wants an AI agent to automatically approve or reject supplier invoices. What would you let the AI do, what would you keep as business rules, and what risks would you control? (Expect: rules engine first for clear cases, agent for messy/unstructured invoices and exceptions, deterministic guardrails and thresholds, human in the loop, indirect prompt injection via invoice text, audit trail/explainability.) [05, 06]
3. Your company must choose between two LLMs for a customer-service chatbot. One has better public benchmark scores. How would you decide? (Expect: benchmark limits such as missing edge cases, overfitting and finite lifespan; test on own data; LLM-as-a-judge with bias checks plus human review; cost, latency, context window, safety.) [06]
4. You have a list of ten possible AI projects and budget for two. How do you choose? (Expect: problem-first, don't default to gen AI, the four considerations of needs, capabilities, integration and skills, existing investments, TCO and ROI.) [06]
5. An AI chatbot on your website starts offering customers discounts it is not allowed to give. What probably happened and how do you prevent it? (Expect: prompt injection like the $1 SUV chatbot, least privilege, deterministic rules for pricing, input filtering, human in the loop.) [06, 05]
6. A bank wants to use AI to recommend whether to grant small-business loans. What concerns would you raise? (Expect: explainability and regulation, bias in training data, deterministic rules for eligibility, human review, monitoring drift.) [06, 05]
7. You want to train a fraud-detection model but have very few real fraud cases and strict privacy rules. What could you do and what are the risks? (Expect: synthetic data, privacy, edge cases, validation, bias.) [04]
8. An employee pastes a 200-page contract into a chatbot and gets a summary that misses an important clause. Explain why this can happen and what to do. (Expect: context window limits in tokens, lost in the middle, RAG that returns only relevant sections, targeted questions, verification.) [03, 02]
9. Describe the layers of an AI stack you would need to build an internal knowledge assistant, and one decision you must make at each layer. [05]
10. Your team wants an agent that books business travel end to end. What memory, tools and safeguards does it need? [05, 04, 06]
