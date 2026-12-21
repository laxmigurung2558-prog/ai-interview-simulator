# IBM Technology: agents, tools and AI systems

Study notes for eight IBM Technology videos, written from the videos' transcripts (full text in
[`transcripts-raw/`](transcripts-raw/)).

---

## Tool calling
Video: [What is Tool Calling? Connecting LLMs to Your Data](https://www.youtube.com/watch?v=h8gMhXYAv1k) · transcript `11`

- Tool calling makes an LLM aware of **real-time data** such as databases or APIs.
- **Traditional tool calling:** the **client application** sends the **messages plus a list of
  tool definitions** to the LLM. The LLM **recommends a tool to call**; the **application calls
  it** and sends the result back; the LLM interprets it and either asks for the next tool or gives
  the final answer.
- A **tool definition** has a **name**, a **description** (how/when to use it) and the **input
  parameters**. Tools can be APIs, databases, or code run by a code interpreter.
- Example: "What is the temperature in Miami?" + a weather API tool → LLM says how to call it →
  app calls API → 71 degrees → LLM answers.
- Downside: the LLM can **hallucinate** or create **incorrect tool calls**.
- **Embedded tool calling:** a **library/framework** sits between the app and the LLM, holds the
  tool definitions, **executes the tool calls** and **retries** if needed, and returns the final
  answer, which reduces hallucinated or incorrect calls.
- **Key points:** purpose (real-time data) · tool definition parts · model recommends, app/library
  executes · results fed back · embedded vs traditional.

## MCP and APIs
Video: [MCP vs API: Simplifying AI Agent Integration with External Data](https://www.youtube.com/watch?v=7j1t3UZA1TY) · transcript `12`

- **MCP (Model Context Protocol):** open standard introduced by **Anthropic in late 2024**;
  standardises how applications provide context to LLMs. Metaphor: a **USB-C port for AI apps**.
- Architecture: an **MCP host** runs **MCP clients**; each opens a **JSON-RPC 2.0** session to an
  **MCP server**, which exposes capabilities (database, code repository, email…). Laptop = host,
  USB-C = protocol, peripherals = servers.
- Meets two needs of AI agents: **providing context** (documents, knowledge-base entries, database
  records) and **using tools** (web search, external services, calculations).
- Three **primitives**: **tools** (actions such as get_weather, create_event; server executes
  them), **resources** (read-only data such as files or database schemas), **prompt templates**.
  Agents **discover capabilities at runtime** (tools/list, resources/list, prompts/list) and can use
  new functions without redeploying code.
- **API:** a set of rules for requesting another system's services or data; an **abstraction
  layer** (e.g. a payment API). **REST APIs** use HTTP methods **GET, POST, PUT, DELETE** on
  endpoints (GET /books/123), usually returning JSON. Many LLMs themselves are offered over REST.
- Similarities: both **client-server**, both **abstraction layers** that simplify integration.
- Differences: MCP is **purpose-built for LLM apps**, APIs are **general-purpose**; MCP supports
  **dynamic discovery**, REST usually doesn't (clients must be updated by developers); every MCP
  server speaks the **same protocol**, while each API is unique ("five APIs may need five
  adapters; five MCP servers answer the same calls").
- Many MCP servers are **wrappers around existing APIs** (e.g. the GitHub MCP server calls the
  GitHub REST API). "MCP and APIs are not adversaries, they're **layers** in an AI stack."
- **Key points:** definitions · host/client/server · tools/resources/prompts · dynamic discovery
  and standardisation · MCP often uses APIs underneath.

## AI agents
Video: [What are AI Agents?](https://www.youtube.com/watch?v=F8NKVhkZZWI) · transcript `13`

- Shift 1: **monolithic models → compound AI systems.** Models alone are limited by training
  data and hard to adapt. Example: "how many vacation days do I have?" fails with a model alone but
  works in a **system** that lets the model query the vacation database. Systems are **modular**
  (models + programmatic components: output verifiers, query decomposition, database search,
  tools) and faster to adapt than tuning a model. **RAG** is a common compound AI system.
- Compound systems usually have **programmatic control logic** defined by a human, so a weather
  question fails if the path always searches the vacation policy.
- **AI agents** put an **LLM in charge of the control logic** (possible thanks to improved
  reasoning). Spectrum: "think fast, act as programmed" vs "think slow: plan, act, check, adjust".
- Three agent capabilities: **reason** (plan and reason about each step), **act** via **tools**
  (web/database search, calculator, code, other models, APIs), **access memory** (inner logs of
  its reasoning and conversation history for personalisation).
- **ReAct** (reason + act): plan → act (call a tool) → **observe** the result → iterate until a
  final answer. Example: how many 2-oz sunscreen bottles to bring to Florida (memory for vacation
  days, weather forecast for sun hours, public-health dosage, maths).
- **Sliding scale of autonomy:** for **narrow, well-defined** problems the **programmatic**
  approach is more efficient (agents may loop unnecessarily); for **complex, varied** tasks (e.g.
  solving GitHub issues) the **agentic** approach helps. Usually keep a **human in the loop**.
- **Key points:** compound AI systems · LLM controls the logic · reason/act/memory · ReAct ·
  agentic vs programmatic trade-off.

## Business workflows
Video: [Building AI Agents for Real-World Problems & Workflows](https://www.youtube.com/watch?v=4Vg2aVtrX8k) · transcript `14`

- Many agents fail moving from demo to production because real problems are **complex,
  constrained and interconnected**. Real problems **span multiple systems**, involve **policies,
  approvals and rules**, must **fit existing workflows**, and need a **human in the loop**.
- So successful agents are **coordination layers**, not standalone decision makers: maintain
  context, orchestrate actions across systems, enforce rules, know when to hand control to a human.
- Four patterns:
  1. **Multi-step orchestration across systems**: e.g. **employee onboarding** (access, resources,
     scheduling, training), sequenced by role, location, start date. "The hard part isn't
     reasoning; it's reliably orchestrating multiple systems."
  2. **Policy-governed action execution**: e.g. **IT support**; low-risk requests are executed
     automatically, ambiguous or high-risk ones are escalated.
  3. **Exception handling in defined processes**: e.g. **invoice processing / order management**:
     extract data, match records, validate against rules, route approval, update systems; the value
     is handling **missing or mismatched data** and surfacing exceptions to humans.
  4. **Triage and routing at volume**: e.g. **customer service**: categorise, route, suggest
     responses; humans still resolve issues.
- Successful agents are **narrowly scoped**, orchestrate across systems, apply rules, keep humans in
  the loop, and are designed for **integration, not isolation**.
- **Key points:** why demos fail in production · agent as coordination layer · the four patterns
  with examples · rules + human oversight.

## Agent skills
Video: [What AI Agent Skills Are and How They Work](https://www.youtube.com/watch?v=Lg-meK5IU8Q) · transcript `15`

- LLMs know facts but lack **procedural knowledge** (e.g. a 47-step workflow for a compliant
  financial report). Without skills someone must prompt every step or the agent guesses.
- A skill = a folder with a **SKILL.md** file: **YAML front matter** with two mandatory fields,
  **name** and **description** (the **trigger condition** for when to use it), then the body of
  plain-markdown instructions. Optional folders: **scripts/** (code to run), **references/**
  (extra docs), **assets/** (templates, data files).
- **Progressive disclosure** in three tiers: (1) at startup load only **name + description** (a
  "table of contents", few tokens each); (2) load the **full body** when a request matches (the LLM's
  own reasoning decides); (3) load **scripts/references/assets** only when needed.
- Compared with other knowledge: **MCP** = tool access (what the agent can reach), **RAG** =
  factual reference material, **fine-tuning** = baked into weights (permanent, expensive),
  **skills** = **procedural** knowledge (how, in what order, with what judgement); files are easy
  to version, update and move between platforms. Skills often use MCP.
- SKILL.md is an **open standard** (agentskills.io, Apache 2.0) adopted by Claude Code, OpenAI
  Codex and others.
- Memory analogy: semantic (facts) ↔ RAG/knowledge bases; episodic (experiences) ↔ conversation
  logs; procedural (skills) ↔ skill files.
- **Risk:** skill scripts can access files, environment variables, API keys; public skills have
  contained **prompt injection, tool poisoning, malware**, so review skills like software dependencies.
- **Key points:** procedural knowledge · SKILL.md structure · progressive disclosure · vs MCP/RAG/
  fine-tuning · security. (This simulator itself is a skill.)

## Memory
Video: [The Four Types of Memory Every AI Agent Needs](https://www.youtube.com/watch?v=BacJ6sEhqMo) · transcript `16`

Framework: **CoALA** (Cognitive Architectures for Language Agents, Princeton), mirroring human
short-term memory, factual knowledge, learned skills and personal experience.

1. **Working memory**: the **context window**: current conversation, system instructions,
   loaded files. Like **RAM**: fast but **volatile** (gone when the session ends) and limited
   (even ~1M tokens has a ceiling; overload causes lost-in-the-middle).
2. **Semantic memory**: knowledge base of **facts, rules, conventions, documentation**. In
   theory vector databases or knowledge graphs; in practice often **markdown files**, e.g.
   **CLAUDE.md** at a project root (architecture, conventions, build commands, what not to do),
   loaded at the start of every session. Without it the agent repeats the same mistakes.
3. **Procedural memory**: **how to do things**: **agent skills** (SKILL.md) loaded via
   **progressive disclosure** (~100 tokens per skill in the index).
4. **Episodic memory**: record of **past interactions and decisions**. Naive: save every
   transcript; better: **distilled notes** worth remembering ("last time the auth bug was in the
   middleware"). Looks like learning, but hardest: **what to forget** is an engineering problem.

- Not every agent needs all four: **reflex agent** (thermostat/routing bot): working only;
  **password-reset agent**: working + procedural; **coding agent**: all four.
- "Memory is what separates a chatbot from an agent."
- **Key points:** name, define and give an example of each type · which agents need which.

## Complete AI systems: the AI stack
Video: [What Is an AI Stack?](https://www.youtube.com/watch?v=RRKwmeyIc24) · transcript `18`

- Example: an app helping drug-discovery researchers analyse the latest papers. The model is one
  piece; choices at every layer affect **quality, speed, cost and safety**.
- Five layers:
  1. **Infrastructure:** LLMs usually need **GPUs**; deploy **on-premise**, **cloud** (rent and
     scale), or **local** (laptop, small models only).
  2. **Models:** **open vs proprietary**, **size** (large vs small language models),
     **specialisation** (reasoning, tool calling, code, languages); 2M+ models on Hugging Face.
  3. **Data:** models have a **knowledge cutoff**, so add **data sources**, **pipelines**
     (pre/post-processing), **vector databases** and **retrieval (RAG)**.
  4. **Orchestration:** break the query into tasks: **thinking** (planning), **execution**
     (tool/function calling), **reviewing** (LLM critiques its own output, feedback loops). Fast
     evolving, e.g. **MCP**.
  5. **Application:** **interfaces** (text, image, audio, data; revisions and **citations**) and
     **integrations** with the user's other tools.
- **Key points:** the five layers with one decision each · why every layer matters.

## Probabilistic vs deterministic: AI agents vs business rules
Video: [AI Agents vs Business Rules: Which Should Make Decisions?](https://www.youtube.com/watch?v=i1ZmNUbRGD4) · transcript `06`

- Both automate decisions (approve a refund, flag a transaction).
- **Business rules** run in a **rules engine**: logic written explicitly by a person, with
  **conditions and an action**: IF order < 30 days old AND not final sale THEN approve refund.
  Boolean logic, no guesswork: **deterministic**: the **output is a fixed function of the input**.
- **AI agents** get a **goal, context and tools** and work out the steps themselves. Built on
  LLMs predicting next tokens from a **probability distribution**, so they're **probabilistic**:
  "approve" is most likely but "deny" has some probability; the same request can get different calls.
- Use **rules** when the decision is **well-defined** with structured inputs (refund policies,
  **loan eligibility**, **insurance pricing tiers**). Advantages: the rule **is the explanation**
  (great for **audits**/regulated work), easy **unit testing**, **no AI inference cost**.
- Use **agents** when the logic **can't be written in advance**: messy/unstructured input,
  unanticipated cases, judgement (the dumbbells returned for being "too heavy"). Rules only handle
  what was anticipated; agents **generalise**.
- **Hybrid** (common in real systems): request → **rules engine first** (cheap, fast) → clear
  approve/decline → done. If rules can't decide → **escalate to an AI agent** (handles
  unstructured text/photos, calls tools such as a vision model or order history) → its
  recommendation passes **deterministic guardrails** (e.g. above a threshold → **human in the
  loop**) → final decision.
- **Key points:** define deterministic vs probabilistic · strengths of each · when to use which ·
  hybrid flow with guardrails and human review.
