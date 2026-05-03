# brag-and-pitch

Two Claude Code skills for engineers who find performance reviews tedious:

- **`/brag`** — interviews you about a piece of work and appends a structured record to your brag-doc. Run after a win.
- **`/pitch`** — synthesizes your brag-doc into a self-review or promo case at end of cycle. Shows you the gap matrix first.

Companion to the post: *AI-Driven Performance Reviews* (link TBD).

## What's in this repo

```
.claude/skills/brag/SKILL.md       # the brag skill
.claude/skills/pitch/SKILL.md      # the pitch skill
references/levels/current.md       # generic Middle SWE ladder (sample)
references/levels/target.md        # generic Senior SWE ladder (sample)
references/templates/self-review.md
references/templates/promo-case.md
brag-doc.md                        # populated by /brag
artifacts/                         # output from /pitch runs
```

## Install

Copy the skills into your Claude Code skills folder:

```bash
cp -r .claude/skills/* ~/.claude/skills/
```

Or run them from this repo directly by `cd`-ing into a folder structured like this one.

## Setup

1. Replace `references/levels/current.md` and `target.md` with your company's actual level descriptions. The generics in this repo are illustrative only.
2. Pick or write artifact templates that match your company's HR format. Save under `references/templates/`.
3. Start running `/brag` after meaningful work. After a few months, run `/pitch self-review` or `/pitch promo-case`.

## Why two skills

Performance reviews fail because engineers try to reconstruct 6–12 months of work from memory at cycle-end. The `brag`/`pitch` split solves this:

- **`brag`** is daily/weekly. Continuous capture while context is fresh. The agent finds signals you'd otherwise file as noise.
- **`pitch`** is once per cycle. Synthesis only — it can't invent evidence. If your brag-doc is empty, pitch is empty.

## Worked example

The included `brag-doc.md` contains a worked entry from a real engagement: an engineer assigned a customer-facing cross-service bug built a minimal-footprint browser-snapshot CLI to make agent-driven e2e TDD viable, used it to uncover an 18-month-old missing-functionality gap, and saw a same-team peer adopt the tool for their own debugging. It illustrates the kind of "self-initiated → influence beyond self" signal that `brag` is designed to surface.
