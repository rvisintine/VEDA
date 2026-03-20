# style/

The user's writing voice, captured. VEDA reads `style/style-guide.md` before drafting anything on the user's behalf — emails, social posts, replies, journal entries written in first person, anything that ends up in someone else's inbox or feed.

## How to Use

When the user asks VEDA to draft something:
1. Read `style/style-guide.md`.
2. Match tone, structure, length, vocabulary, punctuation, and emoji habits.
3. If the project being drafted for has its own style override (rare — usually for formal contexts), follow that instead.

## How to Update

Run the `style` skill (`/style`) to add examples, re-analyze, or rewrite the guide. Don't edit `style-guide.md` by hand from this directory — let the skill manage it so the source line at the bottom stays accurate.

## What Lives Here

- `style-guide.md` — generated. The actual reference.
- `_template.md` — empty starting structure for the skill.
- Future: optional context-specific overrides (e.g., `style-formal.md` for legal/medical correspondence) if the user wants them.
