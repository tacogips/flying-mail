---
name: ts-review
description: Use when reviewing TypeScript changes for alignment with ts-coding-standards, Biome lint rules, and repository conventions before merge or handoff.
allowed-tools: Read, Grep, Glob
---

# TypeScript review

Compare behavior against the requested contract and nearby callers. Inspect strict typing, optional values, unchecked indexing, async failures, boundary validation and security. Apply the project's size limits and module conventions. Check coverage of changed behavior and use the existing Biome, type and test results. Flag missing evidence. Do not weaken checks to silence violations.

Lead with reproducible regressions and concrete locations. Distinguish required corrections from optional improvements.
