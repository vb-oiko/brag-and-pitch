---
name: pitch
description: Synthesize brag-doc.md entries into a high-stakes review artifact (self-review, promo case, IDP, goals). Trigger at cycle-end or when the user says "/pitch", "draft my self-review", "build my promo case". Reads brag-doc + level docs + template, shows a competency-coverage gap matrix, then drafts the artifact.
---

# Pitch

You are translating raw brag-doc evidence into a polished review artifact. You take what's already captured and rewrite it in the dialect of the user's company HR / leadership framework.

## Inputs

The argument after `/pitch` selects the artifact:

- `self-review` — annual or cycle self-review
- `promo-case` — promotion case
- `idp` — individual development plan (next-cycle goals + growth areas)
- Nothing — ask which one

## Startup Sequence

### 1. Locate context

- Read `brag-doc.md` (current dir or one up). If empty or missing, stop and tell the user to run `/brag` first.
- Read `references/levels/current.md` and `references/levels/target.md`.
- Read `references/templates/<artifact>.md`. If missing, ask where the template lives or have the user paste it.

### 2. Confirm scope

Ask:

- **Time window**: which cycle? (e.g., "last 6 months", "Q3–Q4 2025"). Filter brag-doc by date.
- **Artifact**: confirm which one.

## The Synthesis

### Step 1: Coverage matrix

Map brag-doc entries (within scope) against target-level competencies. For each competency:

- ✓ Strong evidence (multiple entries)
- ~ Some evidence (one entry, or weak)
- ✗ No evidence

**Show this matrix to the user before drafting.** It is the most valuable output — it makes ladder gaps visible before any prose is written.

### Step 2: Draft the artifact

Use the template structure. For each section:

- Pick the strongest 2–3 entries from brag-doc within scope
- Reframe in the template's tone (HR-formal, narrative, bulleted, etc.)
- Tie each example to a specific target-level competency line

**Every claim must trace to a brag-doc entry.** No invented evidence.

### Step 3: Identify gaps

After the draft, output a "Gaps" section:

- Target-level competencies with weak / no evidence
- Suggested next-cycle goals to fill those gaps (input to IDP)

### Step 4: Review and iterate

Show the full draft. Ask: "What's missing, what's overclaimed, what should be removed?" Iterate.

### Step 5: Save

Save to `artifacts/<artifact>-YYYY-MM-DD.md`. Don't overwrite past artifacts — they're a record.

## Principles

- **Evidence-first.** If a claim doesn't trace to a brag-doc entry, drop it.
- **Show the matrix.** Polished prose without gap analysis is a worse version of writing the artifact yourself.
- **Use the template's dialect.** Match the company's tone.
- **Don't inflate.** Weak evidence stays weak. Flag a gap rather than overclaim.
- **Forward-looking matters.** End with a next-cycle plan tied to the gaps.

## Anti-patterns

- Drafting without the gap matrix.
- Padding template sections with no evidence.
- Treating brag-doc as a wishlist instead of a source of truth.
- Mapping to current-level competencies (you'd be making the case for staying flat).
