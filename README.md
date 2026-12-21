# AI Job Interview Simulator (project version)

A local, project-based mock interview for an **entry-level business position involving AI**.
Open this folder in an AI coding agent or chat project, type **"start an interview"**, and an AI
interviewer asks you about six questions, one at a time, from basic to harder, for about five
minutes. At the end it gives feedback on your **strengths, knowledge gaps and incorrect answers**,
with **what to review**.

The questions and feedback come from the course knowledge base: Andrej Karpathy's
*Deep Dive into LLMs like ChatGPT*, Anthropic Academy's *AI Capabilities and Limitations*, and the
24 IBM Technology videos listed in the assignment.

## How it works

| File | Role |
| --- | --- |
| [`AGENTS.md`](AGENTS.md) | Tells any agent that "start an interview" launches the simulation and that it must use the knowledge base |
| [`CLAUDE.md`](CLAUDE.md) | Points Claude Code to `AGENTS.md` |
| [`skills/ai-interview/SKILL.md`](skills/ai-interview/SKILL.md) | The interview procedure: persona, one question at a time, easy → hard, 5-minute budget, grading, feedback format, saving transcripts |
| [`knowledge-base/`](knowledge-base/) | Full video transcripts, study notes with key points per topic, and a [question bank](knowledge-base/question-bank.md) |
| [`transcripts/`](transcripts/) | Saved interview transcripts |

## Run it

### Option A: Claude Code (recommended)
1. Install Claude Code (<https://claude.com/claude-code>) or use the Claude desktop app's Code tab.
2. Download this repository (**Code → Download ZIP** on GitHub, then unzip) or
   `git clone <this repo URL>`.
3. Open a terminal in the folder and run `claude`, or open the folder in the desktop app.
4. Type: **start an interview**

Claude Code reads `CLAUDE.md` → `AGENTS.md` automatically, and also finds the skill in
`.claude/skills/ai-interview`.

### Option B: OpenAI Codex CLI or other agents
Open the folder with Codex (`codex`), Cursor, Gemini CLI or any agent that reads `AGENTS.md`, then
type **start an interview**.

### Option C: Claude Project on claude.ai (no installation)
1. On claude.ai create a **Project**.
2. Upload `AGENTS.md`, `skills/ai-interview/SKILL.md` and every file in `knowledge-base/` to the
   project knowledge.
3. In the project's instructions paste: *"Follow AGENTS.md. When I say 'start an interview', run
   the interview exactly as described in SKILL.md using the knowledge files."*
4. Start a chat in the project and type **start an interview**.

## Save a transcript
At the end of the interview, type **save the transcript**. The agent writes
`transcripts/interview-YYYY-MM-DD-HHMM.md` with every question, your answers and the feedback,
word for word. In a web chat that cannot write files, it prints the transcript so you can copy it
into a file. You can also copy the whole conversation yourself.

## Knowledge base sources
- `knowledge-base/transcripts-raw/` holds the **full YouTube transcripts** of the Karpathy video
  and all 24 IBM Technology videos.
- The topic notes (`01`-`06`) were written from those transcripts, with **key points** per topic
  that the interviewer uses to grade answers.
- The Anthropic Academy course notes were written from its 13 readings on Coursera (the course
  is CC BY-NC-SA 4.0, © 2026 Anthropic).

## Assignment
Built for the *AI Job Interview Simulator* case (AI in Accounting). The website version of the
simulator is a separate deliverable.
