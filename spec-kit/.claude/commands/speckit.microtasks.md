---
description: Generate a micro-tasks.md file by breaking each macro task into smaller, precise actions.
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Outline

1. **Setup**: Run `.specify/scripts/powershell/check-prerequisites.ps1 -Json -RequireTasks -IncludeTasks -IncludeMicroTasks` from repo root and parse FEATURE_DIR. All paths must be absolute.

2. **Load inputs**:
   - **Required**: tasks.md (macro tasks)
   - **Required**: plan.md (structure, stack, PROJECT_ROOT)
   - **Optional**: spec.md (user stories and priorities)
   - **Optional**: wbs.md (if present, use to keep scope aligned)
   - **Optional**: data-model.md, contracts/, research.md

3. **Generate micro-tasks**:
   - For EACH macro task in tasks.md:
     - Break into 2-8 micro steps (unless already atomic).
     - Each micro-task must be a single action in a single file.
     - Keep ordering consistent with macro task order.
     - Preserve [US#] story label from the parent task when present.
     - Include (T###) parent task reference.
     - Only use [P] if the micro-task is clearly parallel (different file, no dependency).
   - If a macro task is already very small, create exactly 1 micro-task for it.
   - **RULE**: File paths must target PROJECT_ROOT and never `spec-kit/`.
   - Use the smallest particle map to keep precision:
     - Design: token
     - UI: component
     - Logic: function
     - Integration: endpoint
     - Data: column/constraint
   - If $ARGUMENTS contains WBS IDs or Task IDs, expand ONLY those and leave others untouched.

4. **Write output**:
   - Use `.specify/templates/micro-tasks-template.md` if available.
   - Output file: `FEATURE_DIR/micro-tasks.md`.
   - Overwrite existing micro-tasks.md to keep it in sync with tasks.md.

5. **Report**:
   - Path to micro-tasks.md
   - Macro task count
   - Micro-task count
   - Reminder: run `/speckit.implement` to execute (it will use micro-tasks.md if present).

## Format Rules (REQUIRED)

Every micro-task MUST follow:

```text
- [ ] M### [P?] [US?] (T###) Description with file path
```

Examples:
- [ ] M001 (T001) Create base folder structure in src/
- [ ] M002 [US1] (T012) Create file src/models/user.py with User class
- [ ] M003 [P] [US1] (T012) Add validation helpers in src/models/user.py

## Micro-Task Quality Rules

- 5 to 30 minutes each.
- One file per micro-task.
- No vague verbs (e.g., "handle", "support") without a concrete file/action.
- If a task mentions multiple files, split into multiple micro-tasks.
