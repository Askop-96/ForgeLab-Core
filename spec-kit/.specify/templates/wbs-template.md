---
description: "Work Breakdown Structure (WBS) template"
---

# WBS: [FEATURE NAME]

**Input**: spec.md (required), plan.md (optional)
**Purpose**: Provide a hierarchical decomposition for precision, scope control, and progressive zoom.

## Layer Model (standard)

Product
App
Domains (auth, checkout, profile, ...)
Features
Flows (happy path + errors)
UI (pages/screens)
Components
Tokens/Units (universal term for design or domain units)
API (endpoints) or Interfaces (non-code)
DB (tables/columns/constraints) or Records (non-code)
Tests (unit/integration/e2e)

## Smallest Particle Map (by objective)

- Design: token
- UI: component
- Logic: function
- Integration: endpoint
- Data: column/constraint

## WBS (hierarchical)

Use the format below. Keep IDs stable.

- WBS-1 Product: [Product name]
  - WBS-1.1 App: [App or surface]
    - WBS-1.1.1 Domain: [domain name]
      - WBS-1.1.1.1 Feature: [feature name]
        - WBS-1.1.1.1.1 Flow: [happy path]
        - WBS-1.1.1.1.2 Flow: [error path]
        - WBS-1.1.1.1.3 UI: [page/screen]
        - WBS-1.1.1.1.4 Component: [component name]
        - WBS-1.1.1.1.5 Tokens/Units: [unit set]
        - WBS-1.1.1.1.6 API/Interfaces: [endpoint or interface]
        - WBS-1.1.1.1.7 DB/Records: [table/column or record]
        - WBS-1.1.1.1.8 Tests: [unit/integration/e2e]

## Zoom Rules

- Level 0-1: keep broad and stable (Product/App).
- Level 2-3: domains and features (core scope).
- Level 4+: flows, UI, components, tokens, API, DB, tests.
- Stop at the "smallest particle" for the objective (see map).
