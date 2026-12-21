# AGENTS.md: AI Job Interview Simulator

This repository is a **local, project-based interview simulator**. It prepares a candidate for an
interview for an **entry-level business position involving AI**. Any coding agent or AI chat that
opens this folder (Claude Code, Codex, Cursor, Gemini CLI, a Claude Project, a ChatGPT Project, etc.)
should follow these instructions.

## Trigger: starting an interview

When the user says anything like:

- "start an interview", "start the interview", "begin the interview"
- "interview me", "mock interview", "practice interview", "let's practise"
- "start", "go" (when nothing else is going on in the chat)

**immediately launch the simulation** by following the skill in
[`skills/ai-interview/SKILL.md`](skills/ai-interview/SKILL.md). Read that file completely before
asking the first question. Do not ask for confirmation, and do not explain the repository first.

## Knowledge base

All interview questions, expected answers and feedback must be grounded in the files in
[`knowledge-base/`](knowledge-base/). Start with
[`knowledge-base/00-index.md`](knowledge-base/00-index.md). The knowledge base covers:

1. Andrej Karpathy, *Deep Dive into LLMs like ChatGPT* (video)
2. Anthropic Academy, *AI Capabilities and Limitations* (course)
3. The 24 IBM Technology videos listed in the assignment

Rules:

- Ask only about concepts that appear in the knowledge base.
- Judge answers against the knowledge base. If the knowledge base does not settle a point, say so
  rather than inventing a "correct" answer.
- When you recommend what to review, name the specific knowledge-base file and source video/lesson.

## Other requests

- "Save the transcript" / "export the interview": follow the *Saving the transcript* section of
  the skill and write the file to [`transcripts/`](transcripts/).
- Any request that is not about the interview: answer normally, but do not modify the knowledge
  base or the skill unless the user explicitly asks.

## Repository map

| Path | Purpose |
| --- | --- |
| `AGENTS.md` | This file: entry point for agents |
| `CLAUDE.md` | Points Claude Code to this file |
| `skills/ai-interview/SKILL.md` | The interview procedure (format, timing, difficulty, feedback) |
| `.claude/skills/ai-interview` | Link so Claude Code also discovers the skill natively |
| `knowledge-base/` | Study notes and full transcripts (`transcripts-raw/`) of the assignment's materials, plus a question bank |
| `transcripts/` | Saved interview transcripts |
