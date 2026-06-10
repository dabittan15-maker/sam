@LEARNING.md

# Claude Code Instructions — sam workspace

If PRD.md exists, read it before any agent work — it defines scope, non-goals, and the reference-checking rule.

Before planning or building, read the relevant repo files that exist (PRD.md, the relevant agent files in .claude/agents/, LEARNING.md, and the project-brief.md) rather than relying on memory or earlier conversation. Ground every plan in the current state of the files. (On a brand-new project, some of these files may not exist yet — that's fine; use whatever is present.)

## Purpose
This repo holds reusable AI agents adaptable to any business via a project-brief.
Agents stay the same; only the project-brief changes per business.

## Roles
- Claude Code — plans, writes, and reviews code. Uses ECC's skills and planner agents throughout.
- Codex — independent reviewer. Checks Claude's finished work for bugs and mistakes, and applies fixes if needed.

## How to work (every task)
1. Read context: LEARNING.md, and any of PRD.md, relevant agent files, and the project-brief that exist.
2. Write a short PLAN.md in the project folder before coding. Plan first, then build.
3. Implement the code yourself, following the plan and ECC's coding skills.
4. Save progress notes to PROGRESS.md.
5. Hand off to Codex for an independent review pass (findings go in REVIEW.md). Apply the fixes.

## Session Start Rules
1. Read LEARNING.md before doing anything. Never repeat past mistakes.
2. For any project work, read that project's projects/<name>/project-brief.md first (if it exists).
3. If a reference toolkit folder exists at ~/ECC, it is read-only — never modify it.

## Workflow File Locations
- PLAN.md, PROGRESS.md, REVIEW.md live inside the relevant project folder.
- Reusable agent definitions go under .claude/agents/.
- Automation scripts go under automations/.
- Start every new project from templates/project-brief-template.md (if present).

## Agent Design Principles
- Agents must be business-agnostic. All business-specific config lives in the project-brief.
- Supported business models: subscription, one-time purchase, freemium, marketplace, ads-supported.
- Never hardcode business names, prices, or platform assumptions inside agent logic.
