---
name: engineering-discipline
description: "Apply a consistent, behavior-focused engineering workflow across planning, implementation, code review, and verification: think through the clean target design before editing, separate direct answers from proposals, reject hacky code and band-aid patches (ad-hoc workarounds, redundant fallback branches), design testable boundaries, clean up obsolete, dead, or duplicated code, and report verified vs. unverified items honestly. Use when implementing features, refactoring, fixing bugs, changing architecture/APIs/schemas, or reviewing code for hacky patches or maintainability. Do NOT use for 1-line typo fixes, minor config tweaks, read-only code explanations, or throwaway scratch scripts."
---
# Engineering Discipline

A lightweight, phase-based workflow that prevents rushed literal implementations, hacky code, and overstated completion claims while staying out of the way of trivial tasks.

## When to Use

- Implementing features, bug fixes, or refactors that affect behavior, interfaces, data models, or shared logic
- Reviewing code or diffs for hacky code (band-aid patches, ad-hoc workarounds, redundant branches) and maintainability
- Concluding any coding, debugging, or verification task

## When NOT to Use

- Single-line typo fixes or trivial config value edits
- Read-only questions asking to explain existing code or concepts
- Throwaway scratch scripts for quick one-off checks

## Workflow

### 1. Before Editing: Plan, Check Impact, and Align

Before modifying code on any multi-file, interface, or behavioral change (for small behavioral edits, state the plan in 1-2 lines; still check impact):

- **Simulate literal execution**: Ask what breaks or degrades if the request is implemented literally as worded, and identify the clean target design instead.
- **Investigate first, then ask what remains**: Resolve every uncertainty the codebase, docs, or tests can settle before asking. If requirements are still ambiguous or involve real design trade-offs only the user can decide, stop and ask with concise, concrete options and consequences rather than silently guessing. In unattended runs, proceed on reversible choices and state your assumptions. For irreversible or high-risk ones, stop before acting, finish safe preparation, and report the open decision.
- **Separate answers from proposals**: Present the direct answer or requested work first, and label any unsolicited alternative or improvement clearly as a separate proposal so the user keeps decision control. If the clean target design exceeds the requested scope, propose the extra work separately; do not implement it without approval.

### 2. While Coding or Reviewing: Keep It Simple and Clean

- **Reject hacky code and band-aid patches**: Do not add ad-hoc `if` branches, workarounds, or silent fallbacks merely to pass a test condition or make broken states look smooth. Fix the root cause so control flow stays simple, predictable, and fail-fast for the next maintainer.
- **Design testable boundaries**: Structure interfaces so behavior can be verified from the outside without invasive mocks. Wrap external or non-deterministic seams (such as system clock/time, device drivers, or external I/O) behind thin, injectable boundaries.
- **Eliminate clutter as you go**:
  - Delete obsolete or dead code, stale comments, and outdated docs superseded by your change.
  - Do not delete pre-existing unused code without approval; list it as a proposal. Read `references/leftover-cleanup.md` first.
  - Keep concept names consistent across code, APIs, schemas, and docs.
  - Consolidate duplicated domain logic into a single source of truth instead of copy-pasting.

### 3. Before Concluding: Verify Honestly

Treat "it runs and tests pass" as the minimum floor, not the finish line.

- **Audit the result**: Briefly re-check that the final diff matches the clean target design, introduces no hacky branches or leftover clutter, and preserves system invariants.
- **Report Verified vs. Unverified explicitly**: State concisely what checks were actually run after the final edit and passed, and explicitly list every unverified, skipped, or blocked check (and why) without downplaying gaps.

## Gotchas

- **Over-triggering on trivial edits**: Keep the full planning and review ceremony off 1-line fixes or quick explanations so conversational tempo stays crisp.
- **Defensive bloat disguised as safety**: Broad `try/except` blocks and speculative fallback branches hide real bugs and inflate maintenance cost.
- **Stale verification claims**: Re-run checks after the final edit; if a check was not re-run or was skipped, list it under Unverified.
