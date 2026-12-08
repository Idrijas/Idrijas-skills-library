---
name: chat-exporter
description: "Extract and export lossless, exhaustive context, facts, decisions, code, technical specifications, constraints, and continuation state from the current conversation into a portable Markdown (.md) handoff file or copy-paste block so another LLM or new chat can seamlessly resume with full memory. Use whenever the user asks to export chat memory, dump conversation context, save chat state, create a handoff file, summarize a thread without losing details, or transfer a conversation to another LLM or new Gemini chat."
---
# Chat Exporter

Extract every meaningful detail, fact, decision, artifact, and current state from the active conversation and package it into a structured, self-contained Markdown (`.md`) handoff file so another AI model or fresh chat session can immediately understand the full history and continue without losing context.

## When to Use

- The user asks to export, dump, save, or extract the current chat's memory, context, or details.
- The user wants to move or continue the current conversation in a new Gemini chat or a different LLM (e.g., Claude, ChatGPT, local models).
- The user asks for a "handoff file", "context transfer", "chat state snapshot", or "lossless summary".
- A conversation is getting long and the user wants to preserve every specific parameter, code snippet, decision, and next step before starting fresh.

## Core Principles

1. **Lossless Over Brief:** Never compress away specific numbers, file paths, parameter values, URLs, error messages, code snippets, or constraints for the sake of brevity. A handoff file fails if the receiving LLM has to re-ask questions already answered in this thread.
2. **Self-Contained & Model-Agnostic:** Assume the receiving LLM has zero access to this chat history or user profile unless explicitly included. Write in clear, unambiguous Markdown that works identically across Gemini, Claude, GPT, and open-weight models.
3. **Separate Facts from Unresolved Questions:** Clearly distinguish established facts and locked-in decisions from open questions, bugs, or hypotheses still being explored.
4. **Actionable Continuation:** End with an explicit "Immediate Next Step" and a ready-to-use system/user bootstrap instruction so the receiving model knows both *what* happened and *how* to behave immediately upon ingestion.

## Workflow

### Step 1: Audit the Entire Conversation History

Scan the entire active thread from the very first message to the current turn and extract:

- **Primary Goal & User Intent:** What the user is trying to achieve overall, plus any shifts in direction during the chat.
- **User Preferences, Tone & Constraints:** Explicit rules, formatting requirements, tech stack limits, budget/hardware specs, or "do not do X" instructions established in the chat.
- **Chronological & Thematic Knowledge Base:** All concrete facts, data points, entities, configurations, schemas, formulas, and domain rules discussed.
- **Key Decisions & Rationale:** What was chosen, what alternatives were rejected, and *why* (so the next LLM does not re-suggest rejected ideas).
- **Code, Prompts, Commands & Artifacts:** Exact final versions of code blocks, schemas, queries, templates, or drafts produced or edited in the thread. If multiple iterations occurred, include the latest working state and note critical fixes made along the way.
- **Errors, Pitfalls & Troubleshooting Log:** Any bugs encountered, failed approaches, and exact root causes or workarounds discovered.
- **Current State & Open Items:** What is completed, what is partially done, what remains unresolved, and exact next actions.

### Step 2: Structure the Handoff Document

Organize the extracted memory into the following clean Markdown schema (omit a section only if completely irrelevant to the conversation, never omit details within relevant sections):

```markdown
# Chat Memory & Context Handoff

- **Export Date:** [Current Date]
- **Topic / Project:** [Concise title of the thread]
- **Primary Objective:** [1-3 sentence clear statement of the end goal]

## 1. System & Behavioral Instructions for Receiving LLM
[How the receiving AI should act, tone/style rules, formatting constraints, and hard boundaries established by the user in this chat.]

## 2. Core Context, Facts & Specifications
[Exhaustive bulleted or tabular inventory of all concrete facts, numbers, environment specs, entities, constraints, and requirements established. Retain exact values.]

## 3. Decisions Made & Rejected Alternatives
- **Decision:** [What was decided] -> **Rationale:** [Why]
- **Rejected:** [What was ruled out] -> **Reason:** [Why not to revisit it]

## 4. Technical Artifacts, Code & Outputs
[Include the latest, complete versions of important code, SQL/schemas, configs, commands, outlines, or written drafts created in this chat. Do not truncate working code with placeholders like "// rest of code".]

## 5. Troubleshooting & Lessons Learned
[Errors hit, edge cases discovered, and exact fixes/workarounds that worked.]

## 6. Current Progress & Continuation State
- **Completed:** [Exact items finished]
- **In Progress / Unresolved:** [Exact items pending or open questions]
- **Immediate Next Step:** [The exact action or prompt the receiving LLM should execute next]
```

### Step 3: Deliver as a Downloadable `.md` File (and Confirmation)

1. Unless the user explicitly asks only for inline chat text, generate a downloadable Markdown file using the document/file generation tool (e.g., `chat-memory-handoff-<topic>.md`).
2. Ensure the file contains the complete, untruncated Markdown handoff document.
3. In your chat response, briefly confirm what was captured (key sections/artifacts preserved) and tell the user they can upload or paste the `.md` file directly into a new Gemini chat or any other LLM with a prompt like: *"Read this context handoff file completely and continue from Section 6."*

## Gotchas

- **Do not use placeholders or ellipses (`...`) in code or data:** Never write `# existing logic remains here` or summarize a 50-line config into 3 bullets. Preserve the exact working code and exact numbers.
- **Do not include meta-chatter about the export itself:** Keep the `.md` file purely focused on the conversation's substance so it acts as clean memory when injected into another context window.
- **Check for user corrections:** If the user corrected an assumption earlier in the chat, record ONLY the corrected truth (and note the correction in Section 3 or 5) so the next LLM does not repeat the mistake.
