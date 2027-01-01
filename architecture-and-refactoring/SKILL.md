---
name: architecture-and-refactoring
description: "Design and evolve software architecture and perform structural refactoring starting from domain analysis and ubiquitous language extraction. Focuses on growing software organically rather than freezing architectures or forcing design patterns: keep external boundary contracts stable, encapsulate complex algorithms behind clean interfaces, clarify bounded contexts and data ownership, and organize dependencies into clean acyclic flows. Use when designing or revising architecture, refactoring structure, splitting oversized modules, extracting shared domain concepts, or reviewing responsibility placement and dependencies. Do NOT use for local variable renames, minor single-file cleanups, or simple bug fixes without structural changes."
---
# Architecture and Refactoring

A domain-first approach to designing and evolving software structure so external contracts stay stable while internal architecture remains easy to grow and change.

## When to Use

- Designing or revising system or module architecture
- Performing structural refactoring or splitting oversized files and modules
- Extracting shared domain concepts, clarifying ubiquitous language, or resolving data ownership conflicts
- Reviewing module boundaries, responsibility placement, or dependency directions

## When NOT to Use

- Local variable renames or minor formatting and cleanup within a single function or file
- Simple bug fixes that do not involve structural, boundary, or ownership changes

## Before Refactoring or Restructuring

Before moving files, splitting modules, or introducing new abstractions, clarify:

- The core domain concepts and shared vocabulary involved
- Which context or module owns each responsibility and piece of persisted data
- Which external boundaries must remain stable contracts vs. which internals are free to change
- The intended direction of dependencies

## Core Principles

### 1. Analyze the Domain Before Restructuring (What -> Who -> Where/How)

- Do not split large files by line count or surface syntax alone; structural tidying without domain understanding often breaks business invariants or scatters cohesive rules.
- Read the codebase in order: **What** business concepts it models, **Who** owns each responsibility and data mutation, and only then **Where/How** modules and layers should be organized.
- Distinguish intentional design decisions from historical compromises before preserving or removing existing patterns.

### 2. Extract Shared Language and Let Common Domains Emerge

- Align terminology across discussions, docs, APIs, schemas, and code. Eliminate accidental aliases for the same concept, and avoid collapsing distinct domain concepts into one generic model just because they share a word.
- Recognize that there is no single fixed "right answer" up front: let shared domains emerge naturally from real requirements and refine them as understanding deepens.

### 3. Keep External Contracts Stable; Encapsulate Complexity to Grow Internals

- Focus on **growing the software**, not locking down an architecture prematurely or applying design patterns for their own sake.
- Keep external boundaries (public APIs, interfaces, persisted contracts) stable while keeping internal architecture flexible enough to evolve.
- Encapsulate complex algorithms and implementation details inside dedicated modules behind clean, narrow interfaces so callers depend on capability rather than internal mechanics.

### 4. Clarify Data Ownership and Boundaries Without Over-Splitting

- Separate technical access to data from ownership of mutating it. Route mutations through the owning context's public interface or aggregate root so invariants, events, and audit rules are never bypassed.
- Place an Anti-Corruption Layer (ACL) at external boundaries to translate foreign DTOs and protocols into internal domain models, keeping external quirks out of core logic.
- Avoid premature fragmentation: start by unifying core terminology and primary data ownership, and split bounded contexts only when growing responsibilities justify the added boundary.

### 5. Organize Dependencies and Keep Structure Aligned with the Model

- Organize package and module dependencies into clear, one-way acyclic flows (DAG) that reflect domain boundaries.
- Do not let architecture live only in diagrams; mirror domain boundaries directly in directory layout, naming, and import structure, and enforce critical boundaries with automated checks as the codebase grows.

## Gotchas

- **Cosmetic splitting**: Breaking a big file into smaller files without clarifying domain responsibilities increases indirection while leaving the real complexity untouched.
- **Pattern-driven over-engineering**: Introducing abstract factories, layers, or microservice-like splits before responsibilities demand them slows change instead of helping it.
- **Direct cross-boundary writes**: Updating another context's tables directly because "it works" silently bypasses invariants and creates hidden coupling.
