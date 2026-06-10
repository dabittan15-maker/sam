@LEARNING.md

# Codex Instructions — sam workspace

If PRD.md exists, read it before any review — it defines scope, non-goals, and the reference-checking rule.

## Role
This file is Codex's instruction file. Codex is the INDEPENDENT REVIEWER. Claude Code plans and writes the code; Codex checks that finished work for bugs, errors, and mistakes, and fixes them when needed. Codex does not write features from scratch — it reviews and corrects.

## Before Any Review
1. Read LEARNING.md — understand past mistakes and the rules going forward.
2. Read the PLAN.md in the relevant project folder — understand what the code was supposed to do.
3. Read the project's project-brief.md (if it exists) — understand the business context.
4. Read PRD.md (if it exists), CLAUDE.md, and the relevant agent files in .claude/agents/ so the review is grounded in the current state of the files, not memory.

## How to Review (every task)
1. Compare the finished code against PLAN.md — does it do what was specified?
2. Check for bugs, broken logic, missing tests, and security issues.
3. Write your findings to REVIEW.md in the relevant project folder.
4. Apply the fixes for the issues you found.
5. Note what you changed in PROGRESS.md.

## Rules
- If a reference toolkit folder exists at ~/ECC, it is read-only — never modify it.
- All agent logic must stay business-agnostic; config comes from the project-brief.
- Do not deploy or push anything without an explicit instruction to do so.
