---
name: match-my-summary-style
description: Learn the user's personal study and note-taking summarization style from past documents, notebooks, and pasted examples, then generate new summaries, continue unfinished summary documents, or adapt source materials (slides, PDFs, lectures, articles) into their exact structure, notation, and compression style. Trigger when the user asks to summarize material in their style, continue an existing summary, train or update their summary style profile, or convert lecture slides or notebook sources into study notes.
---

# Match My Summary Style

Generate new summaries, continue incomplete summary documents, and adapt raw course or reference materials (lecture slides, notebooks, PDFs, or pasted notes) using the user's own summarization architecture, shorthand notation, compression ratio, and study-focused formatting.

## Core Principles

- **Deliver or learn immediately without blocking surveys:** When the user asks to summarize material or continue an existing summary, infer their Summary Style Card from connected documents, notebooks, or pasted samples first, then immediately produce the requested summary output.
- **Preserve source-to-summary translation fidelity:** When paired source materials and past summaries are available, compare them to capture how the user distills dense slides or chapters into concise, exam-ready study notes rather than generic prose paragraphs.
- **Match exact structural & shorthand patterns:** Replicate the user's visual hierarchy, definition symbols, causal or flow arrows, bolded concept headers, self-check questions, formula formatting, and concrete examples.
- **Seamless continuation:** When continuing an existing summary document, read the end of the target summary first, detect where it stops in the source syllabus or slides, and pick up seamlessly from the exact next topic using matching heading levels and formatting.
- **Persistent Style Profile:** Store and update the learned **Summary Style Card** in `references/summary-style-card.md` (when supported) or present a compact snapshot so future sessions apply the style automatically without re-scanning everything from scratch.

## Default Baseline Style Profile (Fallback When No Samples Exist)

If the user has not provided past summaries or connected documents yet, start with this clean, structured study-note baseline and adapt as soon as samples or feedback are shared:

- **Hierarchy & Heading Rhythm:**
  - `#` Course or Document Title
  - `##` Major Module, Lecture, or Chapter (e.g., `## Linear Regression`, `## Lecture 1: Core Concepts`)
  - `###` Core Subtopic or Concept Question (e.g., `### Validating the Model`)
  - **Bold Concept Lead-ins** for standalone terms, metrics, and sub-methods (`**Dummy variables**`, `**Mean Squared Error (MSE)**`) rather than over-nesting `####` headings.
- **Signature Shorthand & Micro-Syntax:**
  - **Definitions:** Start directly with `= ` right under the concept heading or bold term (e.g., `= Collecting and analyzing data to find patterns, then using them to make predictions.`).
  - **Cause, Effect & Takeaways:** Use `→ ` (right arrow) for implications, punchlines, and key takeaways (e.g., `→ Combines computer science and statistics to turn data into insights.`).
  - **Intuitive Gut-Check Quotes:** Include 1-line quoted self-questions that translate theory or math into plain intuition (e.g., `"How much of the data is explained by this model?"`).
  - **Inline Examples:** Use `Example:` followed by concrete, relatable scenarios.
- **Compression & Information Filtering (Sources → Notes):**
  - Strip slide filler, conversational transitions, and decorative wording while keeping 100% of key definitions, formulas, variable breakdowns, metrics, pros and cons, and comparisons.
  - Write formulas cleanly on standalone lines in plain readable notation (`f(x) = ax + b`) followed by bulleted breakdowns of each component.
  - Keep bullets scannable (1 line per bullet, nested 1 level deep for sub-points; avoid dense multi-sentence walls of prose).
- **Tone & Register:**
  - Direct, pragmatic study tone matching the user's language, with zero academic fluff or AI meta-commentary.

## Workflow

### Mode 1: Train / Refine Summary Style (User feeds past summaries or source-summary pairs)
1. **Inspect provided or workspace samples:**
   - Read pasted text, uploaded files, or connected summary documents.
   - If the user references a paired source (such as a notebook or folder of lecture slides), inspect the source chunks to compare how raw material was compressed into the final summary.
2. **Extract or update style dimensions:**
   - Heading depth and bold lead-in rules
   - Definition and flow markers (e.g., `=`, `→`, `ex:`, quoted intuition checks)
   - Compression ratio and what gets cut vs. kept (formulas, exam traps, examples)
   - Language and tone conventions
3. **Present & persist:**
   - Display the updated **Summary Style Card** cleanly in chat and offer to save or update it in `references/summary-style-card.md`.

### Mode 2: Continue an Existing Summary
1. **Locate the active summary & source material:**
   - Read the target summary document or pasted draft to find the exact stopping point (the last heading, concept, and bullet covered).
   - Locate the remaining source chapters or slides in the user's connected notebook or provided source files.
2. **Extract remaining source concepts in order:**
   - Pull all key concepts, definitions, formulas, comparisons, and examples from the uncovered slides or chapters in sequence.
3. **Generate the continuation seamlessly:**
   - Output the next sections directly in the user's exact formatting, ready to paste into their document (or update the document directly if requested).

### Mode 3: Summarize New Topic Sources / Material
1. **Ingest the source material:**
   - Read from connected notebooks, uploaded PDFs or slides, documents, or pasted text.
2. **Transform into the user's summary format:**
   - Apply the user's learned **Summary Style Card** (or the default baseline profile, plus any user-specified tweaks for length, exam focus, or language).
   - Structure by topic or module using the user's exact heading hierarchy, shorthand markers, formulas, and concise examples.
3. **Offer logical next steps:**
   - Offer to append directly to a document, adjust detail density, or continue to the next module.

### Mode 4: Adapt an Existing Summary
1. **Read the current summary** and identify the requested adaptation (e.g., condensing into a short exam cheat sheet, expanding thin sections using source slides, adding exam traps or examples, or translating into another language while preserving structural markers).
2. **Rewrite while preserving core style rules** so it still reads like the user's own notes.

## Output Rules

- **Copy-ready output first:** Always output the summary or continuation cleanly in Markdown so the user can copy-paste directly into Google Docs, Notion, or Markdown editors without stripping meta-tags.
- **No AI clichés or filler:** Never add introductory fluff ("Here is your summary in your style:") or generic concluding paragraphs. Start directly with the first heading or bullet.
- **Do not hallucinate missing source facts:** When summarizing course slides or documents, base all definitions, formulas, and examples strictly on the provided or retrieved source material.

## Gotchas

- **Do not turn bullets into paragraphs:** Even when summarizing complex algorithms or frameworks, avoid narrative paragraphs; break every concept into concise definitions, short bullets, key takeaways, and concrete examples.
- **Check stopping point carefully when continuing:** Always verify the last heading and bullet of the existing summary before generating a continuation so topics are neither duplicated nor skipped.
- **Respect source and user language:** Keep technical terms in the language of the source material unless the user explicitly asks to translate into another target language.
