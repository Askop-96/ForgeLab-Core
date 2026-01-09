---
description: "Micro-task list template for detailed implementation"
---

# Micro-Tasks: [FEATURE NAME]

**Input**: tasks.md (required), plan.md (required), spec.md (optional)
**Purpose**: Break each macro task into small, precise actions.

**Next Zoom (optional)**: Run `/speckit.atomicmicrotasks` to generate `atomic-micro-tasks.md`.

**Path Rule**: Use paths under the Project Root Path from plan.md (never inside `spec-kit/`).

## Format: `[ID] [P?] [Story] (Parent Task) Description`

- **ID**: M001, M002, M003... (sequential)
- **[P]**: Only if can run in parallel (different files, no dependencies)
- **[Story]**: [US1], [US2]... when it belongs to a user story
- **(Parent Task)**: Macro task ID from tasks.md (e.g., T012)
- Include exact file paths in descriptions

<!--
  ========================================================================
  IMPORTANT: The micro-tasks below are SAMPLE ITEMS for illustration only.
  The /speckit.microtasks command MUST replace them with real micro-tasks.
  ========================================================================
-->

## Macro Task: T012 - Create User model in src/models/user.py

- [ ] M001 (T012) Create file src/models/user.py with base User class
- [ ] M002 (T012) Add fields and validation to src/models/user.py
- [ ] M003 (T012) Add serialization helpers in src/models/user.py

## Macro Task: T014 - Implement UserService in src/services/user_service.py

- [ ] M004 (T014) Create service file src/services/user_service.py
- [ ] M005 (T014) Implement create_user() in src/services/user_service.py
- [ ] M006 (T014) Implement get_user() in src/services/user_service.py

## Notes

- Keep micro-tasks small: one action, one file, 5-30 minutes each.
- If a macro task is already very small, create a single micro-task for it.
