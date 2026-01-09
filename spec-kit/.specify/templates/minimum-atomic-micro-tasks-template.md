---
description: "Minimum atomic micro-task list template"
---

# Minimum Atomic Micro-Tasks: [FEATURE NAME]

**Input**: atomic-micro-tasks.md (required)
**Purpose**: The smallest executable steps (highest precision).

**Path Rule**: Use paths under the Project Root Path from plan.md (never inside `spec-kit/`).

## Format: `[ID] [P?] [Story] (Parent Atomic) Description`

- **ID**: X001, X002, X003... (sequential)
- **[P]**: Only if can run in parallel (different files, no dependencies)
- **[Story]**: [US1], [US2]... when it belongs to a user story
- **(Parent Atomic)**: Atomic micro task ID (A###)
- Include exact file paths in descriptions

<!--
  ============================================================================
  IMPORTANT: The minimum atomic micro-tasks below are SAMPLE ITEMS only.
  The /speckit.minimumatomicmicrotasks command MUST replace them with real items.
  ============================================================================
-->

## Atomic Task: A002 Define User class skeleton in src/models/user.py

- [ ] X001 (A002) Add class User: pass in src/models/user.py
- [ ] X002 (A002) Add __init__ signature in src/models/user.py
- [ ] X003 (A002) Add docstring for User in src/models/user.py

## Notes

- Keep steps 1-5 minutes each.
- One file per task.
