---
name: testing-strategy
description: Design, review, and organize behavior-focused test strategies and verification suites that protect boundary contracts (interfaces, APIs, databases) without coupling to internal implementation. Covers outside-in BDD scenarios (success, failure, and security boundaries), real-by-default execution with minimal stubs limited to external seams or fault injection, selective unit testing, diagnostic-only coverage, and incremental automated invariant/contract-drift checks. Use when planning what tests to write, designing a test suite or CI verification pipeline, reviewing brittle/mock-heavy/flaky tests, or interpreting coverage gaps. Do NOT use for simply running existing tests, 1-line test typo fixes, or throwaway reproduction scripts.
---
# Testing Strategy

A test strategy and policy guide for building refactor-resistant, low-flake verification suites anchored to observable behavior and boundary contracts.

## When to Use

- Deciding what tests to write (and at which layer) for a new feature, refactor, or bug fix
- Designing a test architecture, execution tiers, or CI verification and contract-drift pipeline
- Reviewing or fixing mock-heavy, slow, brittle, or flaky tests
- Interpreting coverage reports to locate untested critical branches

## When NOT to Use

- Simply running an existing test command and reporting its output
- Fixing a 1-line typo in a test message or assertion
- Writing a throwaway reproduction script not meant for a test suite

## Before Writing Tests

Before adding or rewriting tests, state clearly:

- Which boundary contract or observable behavior is being protected
- Whether it can be driven from the outside (public API, CLI, interface, or UI journey)
- If a unit test or test double is used, why outside-in real execution is insufficient

## Core Principles

### 1. Drive from the Outside to Protect Boundary Contracts (BDD)

Treat executable behavior scenarios as living specifications that survive internal refactoring.

- **Define scenarios by observable behavior**: Identify actor, permissions, and starting state, then the action, then the observable response and side effects (persistence, events, audit logs).
- **Prefer outside-in execution**: Drive the system through its public boundaries (Web API, CLI, public service interface, real browser journey) rather than calling internal helpers directly.
- **Cover failures and security boundaries**: Always test invalid inputs, authentication, authorization (including hiding out-of-scope resource existence), invalid state transitions, concurrency conflicts, missing resources, and secret redaction alongside happy paths.

### 2. Run Real Code by Default; Restrict Doubles to True Seams

- Prefer real application layers, real storage, and live services over mocking internal collaborators or fulfilling normal backend APIs with hardcoded JSON.
- Confine stubs and fakes strictly to lowest-level external or non-deterministic boundaries: hardware drivers, sensors, external APIs or agents, wrapped system clocks, and OS/process seams.
- Targeted fault injection (simulated I/O, DB, or 5xx errors) and pass-through concurrency synchronization wrappers are valid when testing recovery, retries, or race guarantees.

### 3. Keep Unit Tests Selective and Coverage Diagnostic

- Do not write unit tests blindly for every class/function or to chase coverage percentages.
- Write unit tests selectively for cases outside-in behavioral tests cannot practically or exhaustively cover (complex pure logic, parsers, combinatorial edge cases, validation/permission/redaction rules, rare fault paths).
- Treat line and branch coverage as a **diagnostic tool** to spot untested critical branches (auth, input boundaries, state transitions, error recovery), never as a numeric CI pass/fail target.

### 4. Avoid Brittle Tests; Enforce Regression Value and Determinism

- **Tests to avoid**: Do not add or retain tests whose only purpose is asserting private functions/variables, source fragments, incidental DOM nesting or CSS classes, a specific internal call order, or duplicating an already-covered failure mode.
- **Resilient UI locators**: Prioritize accessible roles and labels, then stable `data-testid` attributes, then shared screen helpers; fail browser tests on uncaught page or console errors.
- **Verify regression detection**: Confirm each newly added test actually fails when the rule or behavior it protects is broken.
- **Eliminate nondeterminism**: Never mask flakes with fixed sleeps or silent auto-retries. Use wrapped clocks, condition-based waits with bounded timeouts, and reliable resource/process teardown.
- **Never count skipped or blocked tests as passing**: Report unrun tests due to missing runtimes or environments explicitly as unverified/blocked.
- **Failure-only redacted diagnostics**: Keep passing runs quiet; persist diagnostics only on failure, scrub credentials/tokens from failure artifacts, and avoid routine unredactable screenshots.

### 5. Automate Drifting Contracts Incrementally

- **Document structural contracts before testing them**: When an internal rule is an intentional architectural contract (dependency DAG, forbidden cross-layer imports), document it explicitly and enforce it with a fast automated check.
- **Sync contracts from a single source of truth**: Generate API specs, client types, and schema docs from one authoritative source and fail CI on drift.
- **Adopt incrementally**: Keep working software at the center; introduce automated invariant checks and fast vs. deep execution tiers progressively as complexity and real failure modes justify them.

## Gotchas

- **Testing the mock instead of the system**: If breaking the real implementation still leaves the test green, the test is coupled to stubs rather than behavior.
- **Chasing 100% unit coverage**: High coverage padded with implementation-coupled unit tests slows refactoring while missing real boundary and integration regressions.
- **Over-building the harness on day one**: Do not stall delivery building heavy CI infrastructure before working software needs it; add checks as real risks appear.
