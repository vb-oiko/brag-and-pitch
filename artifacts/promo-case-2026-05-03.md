# Promotion Case — Senior Software Engineer

## TL;DR

The candidate shows clear Senior signal in *Scope* (problem reframing, identifying multi-cycle silent issues) and *Technical execution* (cross-boundary debugging, complexity judgment), and partial signal in *Influence* (self-initiated tooling, one same-team adopter). Evidence is concentrated in a single high-impact engagement; multiple Senior dimensions (mentoring, cross-team, design ownership, communication) are not yet supported. **This case is not yet ready** — recommend filling identified gaps over the next cycle and resubmitting.

## The Case

In Q1–Q2 2026, the candidate took on an assigned customer-facing order-recompute defect that initially looked like a localized computation bug. Their investigation reframed the symptom into a missing-functionality gap that had silently miscomputed orders across 4 backend services for ~18 months — work demonstrating Senior-level scope shaping and problem identification. They additionally built a minimal-footprint browser-snapshot CLI when Playwright MCP's per-call context cost made agent-driven e2e testing impractical, used it to land an end-to-end TDD fix, and saw a same-team peer adopt the tool for their own debugging.

This engagement maps cleanly to several Senior competencies. However, brag-doc evidence within scope is concentrated in this single arc; the case lacks the breadth across Influence and Communication that a Senior promotion typically requires.

## Evidence by Competency

### Scope

- **Order recompute defect → 18-month feature gap**: Reframed assigned defect into a multi-service missing-functionality investigation. Maps to *"Takes on ambiguous work… and shapes them"* and *"Identifies meaningful problems the team isn't yet looking at."*

### Technical Execution

- **Cross-service debugging**: 4 backend services + async worker. Maps to *"Debugs unfamiliar systems independently, including across team boundaries."*
- **Complexity judgment**: Built a thin alternative to Playwright MCP rather than working around its context cost or attempting to fix it. Maps to *"Picks the right level of complexity for the problem."*

### Influence

- **Self-initiated tooling**: The CLI was not on any sprint plan. Maps to *"Self-initiates — meaningful work that ships originated from you."*
- **Peer adoption**: One same-team peer adopted the tool. Partial evidence for *"Peers adopt your work."* Senior-level adoption typically implies broader spread.

### Communication

- *No qualifying evidence in current brag-doc within scope.*

## Gaps

Senior-level competencies with no qualifying evidence in scope:

- **Influence**: mentoring, cross-team bridging, design-review influence.
- **Technical execution**: design authorship for team-scope work, raising others' quality risks.
- **Communication**: stakeholder trade-off framing, reusable design docs, productive disagreement.
- **Scope**: longitudinal delivery — Senior typically requires reliable delivery *across multiple cycles*; current scope is one cycle.

### Recommended next-cycle focus

1. Establish a named mentoring relationship; produce documented review touchpoints.
2. Author a team-scope design doc others reference or reuse.
3. Drive one cross-team alignment with a documented outcome.
4. Run `/brag` more continuously — many of the above signals likely already happen but aren't being captured.

## Endorsements

*None on file. Recommend gathering peer/manager statements before resubmitting.*

## Manager Recommendation

*Manager-written. Left blank.*
