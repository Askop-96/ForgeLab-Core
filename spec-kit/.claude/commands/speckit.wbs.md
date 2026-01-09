---
description: Generate a WBS (Work Breakdown Structure) for the current feature.
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Outline

1. **Setup**: Run `.specify/scripts/powershell/check-prerequisites.ps1 -Json -PathsOnly` from repo root and parse FEATURE_DIR and FEATURE_SPEC. All paths must be absolute.

2. **Load inputs**:
   - **Required**: spec.md
   - **Optional**: plan.md (if it exists)

3. **Build WBS** using the standard layer model:
   - Product -> App -> Domains -> Features -> Flows -> UI -> Components -> Tokens/Units -> API/Interfaces -> DB/Records -> Tests
   - Use stable IDs (WBS-1, WBS-1.1, WBS-1.1.1, ...)
   - Keep each node short and precise (one line each)
   - Stop at the "smallest particle" for the objective:
     - Design: token
     - UI: component
     - Logic: function
     - Integration: endpoint
     - Data: column/constraint
   - If non-code domain, replace API with Interfaces/Channels and DB with Records/Assets.

4. **Write output**:
   - Use `.specify/templates/wbs-template.md` if available.
   - Output file: `FEATURE_DIR/wbs.md`.
   - Overwrite existing wbs.md to keep it aligned with spec.

5. **Report**:
   - Path to wbs.md
   - Domain count
   - Feature count
   - Leaf count
