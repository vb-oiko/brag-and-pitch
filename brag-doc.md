# Brag Doc

A running log of work worth remembering. Append entries via `/brag`.

---

### Order recompute defect: 18-month feature gap fixed via agent-driven e2e TDD; built browser-snapshot CLI to enable it

- **Date**: 2026-05-03
- **Source**: internal tool repo (separate); internal Jira ticket and fix MR (private)
- **What**: Assigned a customer-facing order-recompute bug spanning 4 backend services. Investigation revealed the symptom wasn't a defect but missing functionality silently undetected for ~18 months. Built a minimal-footprint browser-snapshot CLI to make the multi-step async workflow (products → promotions → order submit → supplier-side cancel → async recompute → validate) practical to test under agent supervision, then drove an end-to-end red-green TDD loop with the agent to land the fix.
- **Impact**:
  - Customer waiting on the fix unblocked; two CS escalations closed. Manual remediation of affected orders was infeasible at scale.
  - Identified and closed a functionality gap that had been silently miscomputing orders for ~18 months — root cause documented, fix landed with e2e regression coverage.
  - The tool cut agent snapshot cost from ~8–9k tokens per Playwright MCP call to a fraction, making agent-driven e2e tests viable for async multi-service flows that were previously too tedious to test by hand or by agent.
  - Adopted by one peer on the team for their own debugging workflow.
- **Competencies**:
  - *Technical execution*: "Picks the right level of complexity for the problem — rejects over-engineering, avoids under-engineering." (Built a minimal alternative to Playwright MCP rather than living with the context bloat or attempting to fix MCP itself.)
  - *Influence*: "Peers adopt your work — code, tools, patterns, conventions you introduced are picked up by other engineers."
- **Next-Level Signal**: A Middle would have fixed the assigned bug. This work additionally reframed the symptom into an 18-month cross-service feature gap, exercised complexity judgment by building a thin tooling alternative rather than working around the context limit, and produced a durable team artifact another engineer adopted — moving from "executes the assigned ticket" to "leaves the team's debugging capability higher than they found it."
- **Evidence**:
  - Browser-snapshot CLI repo (separate)
  - Internal Jira ticket (private)
  - Bug fix MR + e2e test MR (private)
