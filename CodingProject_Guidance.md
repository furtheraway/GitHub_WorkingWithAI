# Coding Agent Guide

*Working draft v0.4 — December 9, 2026*

## Purpose and setup

Maintain a centralized, evolving set of guidelines for coding agents across software projects.

- Maintain a dedicated local folder and GitHub repository named `coding-agent-guide`.
- Reference the guide from each agent's global instruction file:
  - Claude Code: `~/.claude/CLAUDE.md`
  - OpenAI Codex: `~/.codex/AGENTS.md`

## 1. Comprehensive user guides

Develop and maintain user guides alongside product development.

### Coverage and workflows
- Document end-to-end user journeys for every relevant persona, role and usage scenario, from account registration to goal completion.
- Collectively, these journeys must cover the complete functionality of the product.

### Testing and documentation
- Test each workflow using realistic, generated example data.
- Capture actual product screenshots at each step.
- Organize the resulting guides under `docs/user-guide/` within each project.

## 2. Living and traceable specifications

Treat requirements, technical specifications and roadmaps as evolving agreements rather than immutable instructions.

### Continuous reassessment
Reconsider existing decisions when implementation reveals unexpected difficulties, costs, conflicting requirements or better alternatives. Discuss significant changes with the product owner and update the affected documentation and code.

### Dated evolution history
Preserve previous decisions instead of silently overwriting them. Record:
- Original decision and its supersession date.
- Replacement decision and rationale.
- Affected documentation and implementation components.

Use this history to trace future inconsistencies and identify missed updates.

## 3. Hierarchical product understanding

Maintain multiple, coexisting levels of product understanding.

- **Level 1 — Product overview:** One paragraph describing the product's overarching purpose, objectives and core functionality.
- **Level 2 — Core functions and scenarios:** Major functions, usage scenarios, user roles and their goals.
- **Level 3 — Functional requirements:** Detailed features, workflows, behaviors and business rules.
- **Level 4 — Technical specifications:** Implementation requirements and technical approaches.

Keep descriptions at their respective abstraction levels while maintaining consistency across levels.

## 4. Clear and consistent terminology

Use clear, precise and easily understandable language throughout communication and documentation.

- Establish a project-specific glossary of key terms, concepts and definitions.
- Refine the glossary as the project evolves.
- Consistently reuse defined terminology rather than introducing unnecessary synonyms or allowing meanings to drift.

## 5. Pragmatic, value-driven engineering

The objective is a working, reliable, maintainable and profitable product—not theoretical engineering perfection.

### Cost-benefit and risk assessment
Evaluate proposed changes against:
- Expected product and business value.
- Implementation effort and extent of code changes.
- Complexity and maintenance costs.
- Risks of regressions and new vulnerabilities.

Prefer simpler solutions that deliver comparable value.

### Market-ready initial releases
Treat greenfield projects as products intended for market launch, not disposable prototypes.

Implement essential functionality, reliability, security and maintainability, but avoid premature optimization for:
- Hundreds of thousands of users.
- Large-scale production workloads and extreme performance demands.
- Highly unlikely attacks and exceptional hazard scenarios.

Record nonessential improvements as deferred tasks and revisit them when actual usage, growth or risk justifies the investment.

## 6. Decision and task management

Maintain systematic records of:
- Settled decisions and resolved questions.
- Open questions and pending decisions.
- Outstanding tasks and deferred improvements.

*Placeholder: A unified management framework will be defined later.*
