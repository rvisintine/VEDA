---
type: system
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [system, index]
---

# VEDA — System Index

> VEDA is a personal knowledge management system, operated by an AI assistant (Claude Code by default; works with GitHub Copilot, Cursor, Gemini, Aider, ChatGPT — see README).
> This index is a human-readable map of what's here and where to find it.

---

## Quick Navigation

| Directory | What's In It | Start Here |
|-----------|-------------|------------|
| `people/` | Profiles for everyone you interact with — family, friends, colleagues, service providers | `people/` — grep for a name |
| `teams/` | Team or circle composition (work team, family, book club, household) | `teams/` — one file per team or circle |
| `meetings/` | Processed meeting / conversation records — summaries, decisions, action items | `meetings/YYYY/MM/` |
| `decisions/` | Decision log — your institutional memory | `decisions/INDEX.md` ← start here |
| `actions/` | Action item tracking | `actions/OPEN.md` ← live dashboard |
| `journal/` | Daily notes, morning briefings, end-of-day wraps | `journal/YYYY/MM/YYYY-MM-DD.md` |
| `projects/` | Active and archived projects (light files + heavyweight directories) | `projects/` — see `*-brief.md` for summaries; `projects/_archive/` for finished |
| `research/` | Sourced research briefs on specific topics | `research/YYYY-MM-DD-*.md` |
| `focus/` | Current priorities | `focus/CURRENT.md` |
| `rhythms/` | Recurring weekly/monthly/annual events and obligations | `rhythms/RECURRING.md` |
| `style/` | Voice and tone reference for drafting on your behalf | `style/style-guide.md` |
| `slack/` | Slack channel summaries, registry, user-ID cache | `slack/channel-summaries/` |
| `inbox/` | Externally ingested files (original copies before processing) | `inbox/YYYY/MM/` |
| `meta/` | System health, stats, changelog | `meta/STATS.md` |

---

## System Files

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Operating manual — every session reads this first |
| `MEMORY.md` | Cross-session state — people, projects, open questions |
| `INDEX.md` | This file |

---

## Key Operational Files

| File | Purpose | Update Frequency |
|------|---------|-----------------|
| `actions/OPEN.md` | Live action item dashboard | Every session |
| `decisions/INDEX.md` | One-liner per logged decision | Every new decision |
| `focus/CURRENT.md` | Current quarterly priorities | When priorities shift |
| `meta/STATS.md` | Entity counts and last-updated | Every session close |
| `meta/CHANGELOG.md` | System change log | When VEDA evolves |

---

## Entity Counts

*See `meta/STATS.md` for current numbers*

---

## How VEDA Works

You input information in natural language. Your AI assistant translates that into structured knowledge:

1. **"Good morning VEDA"** → Pulls calendar, Slack, email; generates daily briefing
2. **Quick notes** → Files facts to the right person profile and journal
3. **Meeting / conversation transcript** → Creates record, decision logs, action items, updates people
4. **"Prep me for [meeting]"** → Pulls all relevant context, suggests agenda
5. **"Why did we [decision]?"** → Searches decision log and surfaces answer with sources
6. **"Wrap up"** → Files unsorted captures, writes EOD summary
7. **"Research [topic]"** → Produces a sourced research brief

### Configuration & discovery

8. **"/onboard"** → First-time interview to fill in placeholders
9. **"/setup"** → Numbered menu of configurable workflows
10. **"/style"** → Capture voice and tone for drafting on your behalf
11. **"/brainstorm"** → Guided questions to surface what would help most
12. **"Archive [project]"** → Move a finished project to `projects/_archive/`

---

*See CLAUDE.md for full documentation*
