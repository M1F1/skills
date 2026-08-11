# Goals for Codex

Copy one of these goals when starting a recurring Codex task. Adapt project names, paths, and
authority boundaries before use.

## Product and architecture discovery

```text
Turn this product idea into an implementable software initiative: create and review a PRD,
technical specification, and focused design documents; identify bounded contexts, invariants,
compatibility, risks, and acceptance criteria; then produce a dependency-ordered implementation
plan with TDD, DDD, functional-core/imperative-shell, and quality-gate requirements. Do not
implement or change external systems until the design is approved.
```

## Bounded implementation

```text
Implement the agreed task using TDD, DDD, and a functional-core/imperative-shell architecture.
Keep progress evidence current, preserve unrelated changes, run the project quality matrix, and
perform an independent final review. Commit and push only when authorized. Do not merge, tag,
release, or change external production state without explicit approval.
```

## Review and hardening

```text
Review the current change for correctness, domain invariants, test gaps, security boundaries,
performance, compatibility, documentation drift, and unintended side effects. Fix confirmed
critical findings with regression tests, run the relevant quality gates, and record non-critical
deferred risks as explicit follow-up work. Do not publish changes unless authorized.
```

## Delivery follow-through

```text
Continue the approved delivery plan from the current progress record. Work on one bounded task at
a time, keep product/specification/design/implementation evidence aligned, validate every change,
and leave a clean handoff with outcome, proof, remaining risks, and the next explicit task.
```
