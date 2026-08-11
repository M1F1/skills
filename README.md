# M1F1 Skills

Public authoring repository for M1F1 agent skills and reusable agent guidance.

## Purpose

This repository is the source of authorship for reusable skills and repository-level agent
instructions. It is intentionally separate from an AART registry:

1. author and review a skill or `AGENTS.md` guidance here;
2. publish it to an AART-compatible source layout;
3. let an AART registry validate, pin, curate, and distribute the reviewed version.

Users can then subscribe to the registry without needing to know this repository directly. AART
can also consume this repository as a direct source once it contains a valid native-source
manifest and canonical artifact packages.

## Current status

`collaborative-delivery@1.0.0` is the first installable artifact. This repository is now an
AART-native source; do not add a parallel legacy catalog layout.

## Canonical layout

```text
aart-source.json
artifacts/
  skill/
    <skill-name>/
      artifact.json
      payload/
        SKILL.md
AGENTS.md
```

- `artifacts/skill/<skill-name>/` contains one portable, versioned AART skill package.
- `AGENTS.md` contains repository-level authoring instructions, not a replacement for a portable
  skill.
- A registry owns compiled indexes, locks, trust evidence, and distribution decisions.

## Publishing flow

1. Draft and review the skill content.
2. Add or update the canonical package and its metadata.
3. Validate it as an AART native source.
4. Add a pinned native reference or reviewed import in the target registry.
5. Regenerate registry outputs and pass the registry quality gates.

## Goals for Codex

[GOALS.md](GOALS.md) contains copyable goals for recurring Codex work. It is an authoring aid,
not an installable artifact.
