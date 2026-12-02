---
name: business-logic-fix
description: >-
  Diagnose root causes and fix bugs safely across any project architecture (Web, H5, mini-program, backend API, or DB
  migrations)—usable completely standalone from a bug report, stack trace, or screenshot, or optionally consuming 7-column
  QA test drafts and `{topic}业务梳理.md` / `{topic}测试矩阵.md`—with sibling-pattern sweeps, business-rule ambiguity
  gates, regression tests, and build/verification before reporting done. Use whenever the user asks to fix bugs
  ("修bug", "修复缺陷", "按测试底稿修复", "排查修复", "修一下").
---

# Business Logic Fix (`business-logic-fix`)

Fix bugs by curing the root cause—not patching symptoms in one place—while refusing to guess unapproved business rules and proving every fix with real tests and builds.

## Core Principles

1. **Standalone first, loosely coupled when docs exist**: Work directly from a user prompt, error stack, console log, or screenshot. If a 7-column QA test draft, `{topic}业务梳理.md`, or `{topic}测试矩阵.md` exists (or is referenced), automatically read it to align defect IDs (`#N` / `Txx`) and approved rules (`Sxx` / `Rxx`).
2. **Architecture-adaptive diagnosis**: Inspect the project's actual stack, client surfaces, DB engine/version, build tools, and existing test frameworks first—never assume fixed frameworks or directories.
3. **Root-cause fix + sibling sweep**: Fix bugs at the true source layer (do not hide a backend 500 or wrong SQL with a frontend workaround alone), and scan sibling files/surfaces (e.g., Web + Mobile H5 + Client H5/mini-program) for the exact same pattern so fixes don't leave another surface broken.
4. **Business-rule ambiguity gate**:
   - **Deterministic technical defects** (NPEs, `Set.of(null)`, dropped filter params, enum/dict mismatches, missing `@submit.prevent`, uncaught confirm-dialog cancel, stale local-only toggles, typos, double-counted SQL deltas): fix directly.
   - **Ambiguous business / data / permission rules** (e.g., whether invalidating/deleting a master record should cancel or hide child tasks, whether empty candidate pools should block or auto-supplement, who is allowed to edit/view cross-org records): **stop before coding**, list the conflict and concrete options, and get the user's decision.
5. **Verify before claiming fixed**: Never declare a bug fixed based on code inspection alone. Add or run a targeted regression test (failing before / passing after when feasible) plus the affected module's test suite and build.

---

## Phase 1: Input Parsing, Context Detection & Sibling Sweep

1. **Parse the fix scope**:
   - **Single bug / error / stack trace**: Reproduce or trace the exact failing call chain from UI entry -> API request -> Service/SQL -> DB response.
   - **Batch fix from a 7-column QA test draft**: Group `不通过` items by **root cause and module** (fixing shared root causes together rather than making fragmented edits), and work in small, reviewable batches (e.g., `P0` / one module at a time, confirming with the user between batches when fixing a large list).
2. **Check optional project context**: Scan `{project-root}/business-docs/业务梳理/` and `{project-root}/business-docs/测试底稿/` (falling back to legacy `docs/业务梳理/` or user-referenced artifact paths) for `{topic}业务梳理.md`, `{topic}测试矩阵.md`, and 7-column QA drafts to confirm approved definitions and trace IDs (`S/R/Q/T`).
3. **Locate root cause & sweep siblings**: Check [references/fix-checklist.md](./references/fix-checklist.md) for common defect families, inspect exact code paths, and search across other components/surfaces/endpoints for identical bugs (duplicate queries, mismatched field names, missing parameter wiring, parallel H5 implementations).

---

## Phase 2: Risk & Business-Ambiguity Gate

Before editing code:
1. Flag any defect whose fix requires choosing an unapproved product rule, deletion policy, default fallback, or permission boundary, and ask the user concisely (with a recommended option).
2. Flag any change that alters DB schema or historical production records; design idempotent incremental migrations compatible with the **actual target DB engine** (e.g., MySQL 8.0 compatibility—no MariaDB-only `ADD COLUMN IF NOT EXISTS`) and safe handling for legacy/null records already in the DB.
3. For large batch fixes from a test draft, propose the first batch scope (`P0` blockers or one target module) if there are many items, or proceed directly when the requested fix scope is already small and clear.

---

## Phase 3: Minimal Fix, DB Safety & Regression Tests

1. **Apply clean, minimal fixes**:
   - Fix at the authoritative source layer; share or extract helpers rather than duplicating logic across branches/surfaces.
   - Keep changes tightly scoped to the bug(s); preserve unrelated comments, formatting, and behavior.
2. **Database & legacy-data compatibility**:
   - Write incremental migration SQL if schema changes are required; verify existing rows with `NULL`/legacy enum values won't crash new code paths.
3. **Add regression test coverage**:
   - Add targeted unit/API tests inside the project's existing test framework (`src/test`, `tests/`, etc.) covering the exact failure input/state guard/formula bug so it cannot regress silently. (If a repository has no test runner at all, verify via an executable script or live browser/API check and note the gap.)

---

## Phase 4: Mandatory Verification & Fix Summary

1. **Run real checks after the final edit**:
   - Run the new/updated regression tests + relevant module tests (e.g., `mvn test -Dtest=...`, `npm test`, `pytest`).
   - Run the affected build/compile check (e.g., `mvn test-compile` / `npm run build`) to guarantee zero compile/bundle errors.
   - If local dev servers are already running (or the user asks), verify the live UI/API behavior via browser or targeted request against the QA environment (respecting all non-local/production safety boundaries).
2. **Deliver a concise 5-column fix summary** (per [references/fix-checklist.md](./references/fix-checklist.md)):
   - List each fixed item (`修复项/缺陷号 | 根因定位 | 改动文件 | 验证方式与结果 | 迁移/注意事项`) in chat; for batch/QA-draft fixes or whenever the user requests archival, also save it to `{project-root}/business-docs/修复记录/{topic}-修复记录.md` (creating `business-docs/修复记录/` if needed, honoring any user-specified destination).
   - When fixing items from a QA test draft or `{topic}测试矩阵.md`, explicitly list the defect/matrix IDs (`#N` / `Txx`) ready for `/business-logic-qa` **定向复测** (do **not** mark the matrix `通过` yourself until QA re-verifies in the target environment).
