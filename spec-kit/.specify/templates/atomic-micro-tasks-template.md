---
description: "Atomic micro-task list template"
---

# Atomic Micro-Tasks: [FEATURE NAME]

**Input**: micro-tasks.md (required), tasks.md (optional)
**Purpose**: Break each micro-task into atomic steps (single action, single file).

**Next Zoom (optional)**: Run `/speckit.minimumatomicmicrotasks` to generate `minimum-atomic-micro-tasks.md`.

**Path Rule**: Use paths under the Project Root Path from plan.md (never inside `spec-kit/`).

## Format: `[ID] [P?] [Story] (Parent Micro) (Parent Task) Description`

- **ID**: A001, A002, A003... (sequential)
- **[P]**: Only if can run in parallel (different files, no dependencies)
- **[Story]**: [US1], [US2]... when it belongs to a user story
- **(Parent Micro)**: Micro task ID (M###)
- **(Parent Task)**: Macro task ID (T###) when available
- Include exact file paths in descriptions

<!--
  ============================================================================
  IMPORTANT: The atomic micro-tasks below are SAMPLE ITEMS for illustration.
  The /speckit.atomicmicrotasks command MUST replace them with real items.
  ============================================================================
-->

## Micro Task: M012 (T012) Create User model in src/models/user.py

- [ ] A001 (M012) (T012) Create file src/models/user.py
- [ ] A002 (M012) (T012) Define User class skeleton in src/models/user.py
- [ ] A003 (M012) (T012) Add fields and validation in src/models/user.py

## Notes

- Keep atomic steps 5-15 minutes each.
- One file per atomic task.
