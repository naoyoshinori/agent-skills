# agent-skills

A curated collection of reusable AI agent skills designed to elevate software engineering quality, architectural clarity, and testing rigor.

These skills guide AI coding agents away from ad-hoc patches and brittle mock-heavy tests, promoting maintainable, behavior-driven software development across the entire lifecycle.

## Included Skills

| Skill | Primary Focus | When to Apply |
|---|---|---|
| [`architecture-and-refactoring`](./architecture-and-refactoring/) | Domain-driven design, module boundaries, and structural improvement | System design, decomposing monoliths, untangling dependencies, major refactoring |
| [`engineering-discipline`](./engineering-discipline/) | Behavior-focused implementation standards and code review discipline | Feature implementation, bug fixing, code reviews, reducing technical debt |
| [`testing-strategy`](./testing-strategy/) | Contract-oriented testing and resilient verification pipelines | Test design, CI validation setup, replacing fragile or over-mocked tests |

## How the Skills Work Together

These three skills are designed to complement each other across the development workflow:

1. **Design (`architecture-and-refactoring`)** — Clarify domain boundaries and enforce clean, unidirectional dependencies before writing code.
2. **Build & Refine (`engineering-discipline`)** — Implement changes cleanly without hacks or workarounds, maintaining high engineering standards.
3. **Verify (`testing-strategy`)** — Protect external behavioral contracts rather than internal implementation details, keeping tests resilient to refactoring.

## Repository Structure

```text
agent-skills/
├── README.md
├── LICENSE
├── .gitignore
├── architecture-and-refactoring/
│   └── SKILL.md
├── engineering-discipline/
│   └── SKILL.md
└── testing-strategy/
    └── SKILL.md
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/naoyoshinori/agent-skills.git
   ```
2. Copy or link the desired skill directories into your AI agent's or coding tool's skills configuration directory.

## Maintenance Guidelines

- **One skill per directory:** Each skill lives in its own top-level directory with `SKILL.md` as the primary entrypoint.
- **Plain-text version control:** Edit skill definitions directly as uncompressed Markdown/text files so changes remain easy to review via Git diffs.
- **Archive distribution:** Do not commit `.zip` archives to the repository. If packaged `.zip` files are needed for distribution or import, attach them to **GitHub Releases**.

## License

This project is licensed under the [MIT License](./LICENSE).