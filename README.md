# idrijas-skills-library

Custom skills I use for workflows, automation, and everyday tasks. Built for skill-enabled agents, and usable in regular LLM chats by pasting or attaching the skill instructions.

## Structure

Each skill lives in `skills/<skill-name>/` with a `SKILL.md` file and optional helper files (`scripts/`, `references/`, `assets/`).

## Skills

| Skill | What it does |
| --- | --- |
| `chat-memory-exporter` | Exports conversation context, decisions, and artifacts into a portable Markdown handoff file to continue in a new chat or another LLM. |
| `deal-finder` | Compares prices, discounts, and buying options across retailers and second-hand/refurbished sources. |
| `match-my-summary-style` | Learns and applies a personal study-note structure, shorthand, and compression style to new summaries, continuations, or source material. |

## Usage

Copy a skill folder into your agent or tool's skills directory, or paste or attach its `SKILL.md` directly into an LLM chat.
