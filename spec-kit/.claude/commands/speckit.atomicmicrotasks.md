---
description: Generate atomic-micro-tasks.md by splitting micro-tasks into atomic steps.
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Outline

1. **Setup**: Run `.specify/scripts/powershell/check-prerequisites.ps1 -Json -RequireMicroTasks -IncludeMicroTasks -IncludeAtomicMicroTasks` from repo root and parse FEATURE_DIR. All paths must be absolute.

2. **Load inputs**:
   - **Required**: micro-tasks.md
   - **Optional**: tasks.md (for macro reference)
   - **Optional**: wbs.md (for scope alignment)

3. **Generate atomic micro-tasks**:
   - For EACH micro-task (M###):
     - Break into 2-6 atomic steps.
     - Each atomic task is one concrete action in one file.
     - Preserve [US#] from the parent micro-task when present.
     - Include (M###) parent reference.
     - If the parent line includes (T###), include it too.
   - If $ARGUMENTS contains M### or WBS IDs, expand ONLY those.
   - **RULE**: Keep file paths consistent with micro-tasks and never under `spec-kit/`.

4. **Write output**:
   - Use `.specify/templates/atomic-micro-tasks-template.md` if available.
   - Output file: `FEATURE_DIR/atomic-micro-tasks.md`.
   - Overwrite existing file to keep it in sync with micro-tasks.md.

5. **Report**:
   - Path to atomic-micro-tasks.md
   - Micro-task count
   - Atomic task count

## Format Rules (REQUIRED)

Every atomic micro-task MUST follow:

```text
- [ ] A### [P?] [US?] (M###) (T###?) Description with file path
```

Examples:
- [ ] A001 (M001) (T001) Create file src/models/user.py
- [ ] A002 [US1] (M012) (T012) Add User class skeleton in src/models/user.py
