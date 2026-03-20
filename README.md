# VEDA

A personal knowledge management system operated by an AI assistant. VEDA holds institutional memory, tracks people and projects, logs decisions, surfaces action items, and produces a daily intelligence briefing.

You never touch the files. Your AI assistant does. You feed it streams of consciousness — meeting transcripts, quick notes, observations — and it translates that into a structured, queryable knowledge base.

AI-assistant integration is included for [Claude Code](https://claude.com/claude-code) out of the box, and adapts to GitHub Copilot, Cursor, Gemini Code Assist, Aider, ChatGPT, and other tools — see [Adapting to Other LLMs](#adapting-to-other-llms).

This repo is the **template**. Clone it, fill in a few placeholders, and start your own VEDA.

---

## Why VEDA?

Knowledge workers lose context constantly: who said what in which meeting, why a decision was made six months ago, what was promised to whom and when. VEDA exists so you never have to remember any of it. The AI does the structuring; you do the thinking.

It is opinionated. The directory layout, file naming conventions, action-item lifecycle, and decision logs are fixed. That structure is what makes the system durable across thousands of entries and dozens of projects — and what lets you switch AI assistants without losing your knowledge base.

---

## Prerequisites

- An AI assistant that can read files and follow markdown instructions: [Claude Code](https://claude.com/claude-code) (recommended — works out of the box), or any of the alternatives covered in [Adapting to Other LLMs](#adapting-to-other-llms)
- A workstation where you can keep this repo cloned long-term (this is your second brain)
- Optional but recommended: API integrations (Google Calendar, Gmail, Slack, GitHub, Jira) configured for your AI assistant so the morning briefing can pull live data

---

## Setup

1. **Clone this template** into a permanent location:
   ```bash
   git clone https://github.com/rvisintine/VEDA.git ~/veda
   cd ~/veda
   ```

2. **Open the directory in your AI assistant** and start a session. The assistant reads `CLAUDE.md` automatically (Claude Code) or after a one-time wire-up (other tools — see [Adapting to Other LLMs](#adapting-to-other-llms)).

3. **Say hello.** The assistant detects the unfilled `[YOUR NAME]` placeholder and offers to run `/onboard` — a 5-minute conversational interview that fills in `CLAUDE.md`, `MEMORY.md`, `focus/CURRENT.md`, and creates initial people stubs and project files. You don't edit anything by hand.

   *(Non–Claude Code users: invoke onboarding by saying "read `Resources/Skills/onboard/SKILL.md` and run it" — same workflow, manual trigger.)*

4. **From day two onward**: just talk. Stream-of-consciousness notes, transcripts, observations — the assistant files them.

If you ever want to add more (voice matching, recurring rhythms, watching specific Slack channels, etc.), run `/setup` for a menu, or `/brainstorm` if you're not sure what's missing.

---

## Daily Use

| Trigger | What the assistant does |
|---|---|
| `Good morning VEDA` | Pulls calendar/email/Slack, surfaces overdue items, writes briefing to today's journal |
| Free-form notes / observations | Files them to the right journal/person/project, links sources, suggests next steps |
| `Process this meeting` (with transcript) | Creates meeting record, extracts decisions and action items, updates affected profiles |
| `Prep me for [meeting]` | Pulls history with attendees, open items, suggested agenda, sensitive considerations |
| `Why did we decide X?` | Searches decision records, returns answer with citations |
| `Research [topic]` | Produces a sourced research doc in `research/` |
| `Wrap up` / goodbye | Files unprocessed captures, writes EOD summary, closes session |

### Configuration & discovery (run anytime)

| Trigger | What the assistant does |
|---|---|
| `/onboard` | Re-runs the first-time interview if your situation has changed |
| `/setup` | Numbered menu of configurable workflows (Slack channels, focus areas, projects, etc.) |
| `/style` | Captures your writing voice for drafting in your tone |
| `/brainstorm` | 2–3 guided questions that surface what VEDA could help with that it isn't |
| `Archive [project]` | Resolves open items, moves project to `projects/_archive/`, updates references |

Slash-command syntax (`/onboard`, `/setup`, etc.) is Claude Code–specific. With other tools, invoke the same workflows by name in plain English (*"run onboarding"*, *"show me the setup menu"*) — the assistant reads the matching procedure from `Resources/Skills/{name}/SKILL.md` and follows it.

Full workflow specifications live in `CLAUDE.md` (the file the assistant reads at every session start).

---

## Directory Layout

```
CLAUDE.md            Operating manual — the assistant reads this first every session
MEMORY.md            Persistent state across sessions (about you, ground rules, key relationships)
INDEX.md             Top-level index of the system
focus/CURRENT.md     Active priorities

actions/             OPEN.md (live dashboard) + CLOSED.md (archive)
people/              One file per person — family, friends, colleagues, service providers
teams/               One file per team or circle (work team, family, book club, etc.)
projects/            Project files (light) + heavyweight project directories + _archive/
meetings/            YYYY/ subdirs, one file per meeting or conversation
decisions/           YYYY/ subdirs + INDEX.md of all decisions
journal/             YYYY/MM/ subdirs, one file per day
research/            Sourced research briefs
rhythms/             Recurring weekly/monthly/annual events and obligations
style/               Writing voice reference (style-guide.md) for drafting on your behalf
inbox/               Unprocessed captures awaiting filing
slack/               Channel summaries + user ID cache
meta/                CHANGELOG.md, STATS.md
Resources/Skills/    Skill procedures (morning, prep, wrap, onboard, setup, style, brainstorm, archive)
.claude/skills/      Symlink → Resources/Skills/ (for Claude Code auto-discovery)
```

Every entity directory has a `_template.md`. The assistant uses these when creating new records — you should not need to look at them.

Skills live under `Resources/Skills/` (platform-agnostic) and are symlinked to `.claude/skills/` so Claude Code auto-discovers them. Other tools read the same files at their canonical `Resources/Skills/` paths.

---

## Customization

After setup, the template is yours. Conventions in `CLAUDE.md` are designed to be edited:

- Add or remove API integrations in the **Available API Integrations** table
- Adjust the morning briefing curation rules
- Add new workflows beyond the seven core ones
- Tune the decision-significance threshold

Tell the assistant what to change in plain language. It will edit `CLAUDE.md` for you and confirm.

---

## Adapting to Other LLMs

VEDA is structured so the **content layer** (templates, folder conventions, skill procedures, configs) is platform-agnostic markdown. Only the slash-command syntax and auto-loading behavior are Claude Code–specific.

### What's portable

| Asset | Format | Works with |
|---|---|---|
| `CLAUDE.md` | Plain markdown | Any LLM that reads instruction files |
| `Resources/Skills/*/SKILL.md` | Plain markdown procedures | Any agent — paste into a system prompt or rules file |
| Templates, folder structure, action/decision/people schemas | Pure markdown + frontmatter | Any tool, no AI required |
| `style/style-guide.md`, `rhythms/RECURRING.md`, slack registry | Plain markdown | Any LLM (read + follow) |

### What's Claude Code–only

- Slash-command syntax (`/onboard`, `/setup`, etc.) — other tools invoke workflows by name in plain English
- Auto-loading of `CLAUDE.md` and `SKILL.md` files — other tools need a one-time wire-up

For other tools, invoke the same workflows by reading the corresponding skill file. E.g., *"Read `Resources/Skills/onboard/SKILL.md` and run it."*

### Setup per tool

| Tool | How to wire it up |
|---|---|
| **Claude Code** | Works out of the box. `CLAUDE.md` and skills auto-load via the `.claude/skills` symlink. |
| **GitHub Copilot Chat** | Create `.github/copilot-instructions.md` symlinked or copied from `CLAUDE.md`. Copilot treats it as workspace context. |
| **Cursor** | Add a `.cursorrules` file (or `.cursor/rules/veda.mdc`) referencing `CLAUDE.md`, or copy its contents in. |
| **Gemini Code Assist** | Add `.idx/airules.md` (in IDX) or paste `CLAUDE.md` into Gemini's chat as a system prompt. |
| **Aider** | Symlink `CONVENTIONS.md → CLAUDE.md` and set `read: CLAUDE.md` in `.aider.conf.yml`. |
| **OpenAI Codex CLI / generic agents** | Symlink `AGENTS.md → CLAUDE.md` (the emerging cross-tool standard). |
| **ChatGPT / generic chat** | Paste `CLAUDE.md` into a Project's instructions or the system prompt. Reference skill files when invoking workflows. |

A one-shot symlink that covers most modern agent-style tools:

```bash
ln -s CLAUDE.md AGENTS.md
```

### Caveats for non–Claude Code tools

- **No auto-onboarding.** The `/onboard` slash command is Claude-specific. With another tool, either edit `CLAUDE.md` and `MEMORY.md` placeholders by hand, or paste `Resources/Skills/onboard/SKILL.md` into the chat and ask the assistant to follow it.
- **No auto-detection of placeholders on session start.** Other tools won't proactively offer onboarding — you have to invoke it.
- **All other workflows still work** — point the assistant at `Resources/Skills/{morning,prep,wrap,setup,style,brainstorm,archive}/SKILL.md` and ask it to run the procedure.
- **API integrations** (Google Calendar, Gmail, Slack, etc.) depend on whichever assistant you're using and how it's configured to access those services. CLAUDE.md's **Available API Integrations** table assumes Claude Code's MCP setup; adjust for your tool.

If you wire up another tool, commit the wiring file (`.cursorrules`, `.aider.conf.yml`, `AGENTS.md` symlink, etc.) alongside `CLAUDE.md` so anyone forking your VEDA inherits the same setup.

---

## License

MIT. Use it, fork it, share it. If you build something interesting on top of it, open a PR or an issue — would love to see it.
