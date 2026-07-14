# Vibe Code Framework

A reusable, standards-driven product-creation framework for AI agents. It takes a product
from concept to a validated, user-testable prototype while enforcing PRD rigor, usability
heuristics, and WCAG 2.2 AA accessibility at every step.

## What's inside

```
CLAUDE.md            ← master operating context (auto-loaded every session)
standards/           ← what "good" means; the agent must comply
  Master-Product-Workflow.md
  PRD-Standard-Framework.md
  Heuristic-Evaluation-AI-Guidelines.md
  ACCESSIBILITY.md
skills/              ← how to drive each connected MCP
  Github-Skills.md
  Linear-Skills.md
  Mobbin-Skills.md
  Higgsfield-Generation.md
```

## How to start a new project

1. Copy `CLAUDE.md`, `standards/`, and `skills/` into your new project's repo root.
2. Make sure the required connectors are authorized in your Claude account:
   **Figma, Linear, GitHub, Mobbin, Higgsfield**. (These are account-level — you do not
   re-copy them per project.)
3. Open the folder with your agent. `CLAUDE.md` loads automatically and the standards
   become ambient — the agent complies without being re-prompted.
4. Kick off Phase 1 with your app concept.

## The pipeline (see `CLAUDE.md` for the full spec)

- **Phase 0 — Foundation:** confirm connectors + framework files are present.
- **Phase 1 — Discovery & Definition:** concept → research → PRD → acceptance criteria → seed Linear backlog.
- **Phase 2 — Design:** sync Figma tokens → generate screens → Mobbin benchmarks → Higgsfield assets → auto-evaluate (UHS > 85, no WCAG AA failures).
- **Phase 3 — Build:** read screens → generate code → `feature/` branch + PR → cross-reference in Linear → CI gates.
- **Phase 4 — Validate & Loop:** evaluate vs acceptance criteria → user testing → feedback back into Linear.

## Standards

- **PRD** structure and MVP-vs-Advanced scope per `standards/PRD-Standard-Framework.md`.
- **Usability** audited against Nielsen's 10 heuristics per `standards/Heuristic-Evaluation-AI-Guidelines.md`.
- **Accessibility** targets **WCAG 2.2 AA** per `standards/ACCESSIBILITY.md`.
