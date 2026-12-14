---
name: ts-coding-standards
description: Use when writing, reviewing, or refactoring TypeScript code. Provides type safety patterns, error handling, project layout, and async programming guidelines.
allowed-tools: Read, Grep, Glob
---

# TypeScript Coding Standards

## File size

Split touched files of 1000+ lines by responsibility unless the user explicitly excludes that work. Keep public entry points stable.

## Quick Reference

### Must-Use Patterns

| Pattern                   | Use Case                                                                                |
| ------------------------- | --------------------------------------------------------------------------------------- |
| Discriminated Unions      | State machines, API responses, Result types                                             |
| Enums                     | Fixed value domains reused by validation sets, config kinds, providers, modes, statuses |
| Branded Types             | IDs, emails, validated strings                                                          |
| `readonly`                | Data that should not mutate                                                             |
| `unknown` in catch        | Safe error handling                                                                     |
| Explicit undefined checks | Array/object indexed access                                                             |

### Must-Avoid Anti-Patterns

| Anti-Pattern                           | Alternative                   |
| -------------------------------------- | ----------------------------- |
| `any` type                             | `unknown` with type guards    |
| `string` for fixed known values        | string enum                   |
| Throwing exceptions for control flow   | Result type pattern           |
| Unchecked nullable access   | Explicit narrowing            |
| Deep folder nesting (>3 levels)        | Flat, feature-based structure |
| Implicit `undefined` in optional props | Explicit `T \| undefined`     |

## Detailed Guidelines

For comprehensive guidance, see:

- [Error Handling Patterns](./error-handling.md) - Result types, discriminated unions, neverthrow
- [Type Safety Best Practices](./type-safety.md) - Branded types, strict config, type guards
- [Project Layout Conventions](./project-layout.md) - Directory structure, file naming, imports
- [Async Programming Patterns](./async-patterns.md) - Promise handling, concurrent execution
- [Security Guidelines](./security.md) - Credential protection, path sanitization, sensitive data handling

## tsconfig.json Strict Mode

This project uses maximum TypeScript strictness (including `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes`); see `tsconfig.json` for the full configuration. Code must compile under it without suppressions.
