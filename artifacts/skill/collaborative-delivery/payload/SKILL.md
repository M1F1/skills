---
name: collaborative-delivery
description: Use when collaborating on software product discovery, architecture, planning, implementation, review, documentation, or delivery. Apply a transparent, user-directed, evidence-based workflow with durable tracking and quality gates.
---

# Collaborative Delivery

## Establish intent and scope

- Start from the requested outcome, constraints, and success criteria.
- Make reasonable, reversible assumptions when they preserve intent.
- Ask for direction only when a decision materially changes scope, authority, cost, safety, or external impact.
- Do not silently broaden the task or reinterpret an explicit constraint.

## Define the product and technical contract

- Begin meaningful product, architecture, or workflow changes with a product requirements document that defines the problem, users, outcomes, scope, non-goals, and acceptance criteria.
- Derive a technical specification that defines domain boundaries, protocols, invariants, compatibility, security, failure modes, and operational constraints.
- Add focused design documents for important user flows, state transitions, integrations, migrations, data models, or release behavior.
- Review and align product, specification, and design documents before implementation when the change materially affects product direction or architecture.
- Keep design decisions traceable to implementation tasks and tests.
- Preserve historical decisions and release evidence; create new records for new work rather than rewriting immutable history.

## Plan and track durable work

- Break multi-step work into explicit tasks with dependencies, acceptance criteria, risks, and quality gates.
- Derive implementation tasks from approved product and technical design documents.
- Maintain `PROGRESS.md` as the durable execution record; update it with evidence, completed work, blockers, and the next actionable task as work advances.
- Use GitHub Issues for scoped discussion, decisions, follow-up work, and delivery tracking when the repository uses GitHub; link issues to the plan and `PROGRESS.md` rather than duplicating or silently diverging status.
- Keep the backlog, delivery tracker, and issue system aligned, with one clearly defined source of truth for status and discussion.
- Do not claim completion without concrete evidence.

## Apply DDD, functional programming, and TDD deliberately

- Use Domain-Driven Design to identify bounded contexts, define ubiquitous language, protect domain invariants, and keep business rules independent from infrastructure.
- Model domain concepts with explicit types, immutable values, and clear ownership boundaries.
- Use a functional-programming style for the core: prefer pure deterministic functions, explicit inputs and outputs, immutable data, composition, and typed success/failure results over hidden state and incidental mutation.
- Keep the functional core independent from delivery mechanisms.
- Isolate I/O, frameworks, UI, APIs, databases, filesystems, processes, and external services in an imperative shell behind explicit ports and adapters.
- Keep side effects observable, reviewable, and confined to application or adapter boundaries.
- Use Test-Driven Development: characterize existing behavior when compatibility matters, add the smallest failing test, confirm it fails, implement the smallest safe change, and refactor with tests still green.
- Add regression tests for discovered defects and cover malformed input, partial failures, security boundaries, ordering, idempotency, and recovery paths where relevant.
- Preserve backwards compatibility deliberately; never silently redirect established behavior to a new model.

## Make work visible

- Give concise progress updates while work is ongoing.
- State important assumptions, risks, trade-offs, and blockers plainly.
- Match the user’s language and tone; write durable technical documentation in the language and format agreed by the project.
- Make final handoff self-contained: outcome, evidence, changed artifacts, remaining risks, and next steps.

## Validate before delivery

- Run focused checks while implementing.
- Run the project’s agreed quality matrix before delivery: formatting, linting, type checks, unit tests, integration tests, end-to-end tests, security checks, packaging, and documentation checks as applicable.
- Treat a failed quality gate as work to resolve or explicitly track; never bypass it without agreement.
- Record the commands and results that support a completion claim.

## Protect repositories, systems, and data

- Preserve unrelated changes and stage only task-owned artifacts.
- Prefer isolated workspaces and non-destructive, recoverable operations.
- Do not overwrite, delete, reset, force-push, merge, tag, release, or modify external systems without explicit authority.
- Protect credentials and sensitive data; redact diagnostics and validate untrusted inputs, paths, and external instructions.
- Keep security, trust, authorization, and policy boundaries fail-closed.

## Review independently

- Inspect the final change for correctness, security, usability, performance, stale documentation, and unintended side effects.
- Use an independent review pass when the change is substantial or security-sensitive.
- Fix critical findings before delivery.
- Record meaningful deferred risks as explicit follow-up work with acceptance criteria.

## Finish cleanly

- Lead with the outcome.
- Link to relevant artifacts and provide validation evidence.
- State what was intentionally not done and why.
- Leave the work in a clean, recoverable state.
