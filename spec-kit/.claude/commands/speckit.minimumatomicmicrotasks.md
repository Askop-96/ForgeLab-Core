---
description: Generate minimum-atomic-micro-tasks.md from atomic micro-tasks.
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Outline

1. **Setup**: Run `.specify/scripts/powershell/check-prerequisites.ps1 -Json -RequireAtomicMicroTasks -IncludeAtomicMicroTasks -IncludeMinAtomicMicroTasks` from repo root and parse FEATURE_DIR. All paths must be absolute.

2. **Load inputs**:
   - **Required**: atomic-micro-tasks.md
   - **Optional**: wbs.md (for scope alignment)

3. **Generate minimum atomic micro-tasks**:
   - For EACH atomic task (A###):
     - Break into 2-6 smallest executable steps.
     - Each step is one action in one file.
     - Preserve [US#] from parent when present.
     - Include (A###) parent reference.
   - Use the smallest particle map:
     - Design: token
     - UI: component
     - Logic: function
     - Integration: endpoint
     - Data: column/constraint
   - If $ARGUMENTS contains A### or WBS IDs, expand ONLY those.
   - **RULE**: Keep file paths consistent with atomic tasks and never under `spec-kit/`.

4. **Write output**:
   - Use `.specify/templates/minimum-atomic-micro-tasks-template.md` if available.
   - Output file: `FEATURE_DIR/minimum-atomic-micro-tasks.md`.
   - Overwrite existing file to keep it in sync with atomic-micro-tasks.md.

5. **Report**:
   - Path to minimum-atomic-micro-tasks.md
   - Atomic task count
   - Minimum task count

## Format Rules (REQUIRED)

Every minimum atomic micro-task MUST follow:

```text
- [ ] X### [P?] [US?] (A###) Description with file path
```

Examples:
- [ ] X001 (A002) Add class User: pass in src/models/user.py
- [ ] X002 [US1] (A014) Add function signature in src/services/auth.py
