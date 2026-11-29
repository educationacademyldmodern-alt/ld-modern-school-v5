# LD MODERN EDUCATION ACADEMY — V583 Print History / Reprint

## Install on staging
1. Backup the full deployed project and database. Keep V582 intact. This is a cumulative three-file overlay, not a full deployment. Verify the actual index matches the V582 or V581 original index; if customized, merge only the two cache-version links (or add the V582 mount/assets if not installed).
2. Run the separate `ERP_V583_PRINT_HISTORY_SQL.sql` on a staging Supabase project first. It adds one table, indexes and restricted read/append permissions. No old marks or permissions are changed. It assumes the existing `profiles.id` maps to `auth.uid()` and an active profile can read its own row. Validate the real policies and roles before production. SQL is not applied by this package.
3. Replace the three named frontend files only in the project root. Files retain V582 names for compatibility; index query versions are V583. Hard refresh.
4. Admin → Marksheet Center → choose student/classes and exam → Preview → PDF/Print → actual A4 Print/Save PDF. Open Print History. Reload and test on a second device. Test Reprint then review fresh output before sending it to the printer. No print record is written just by loading either preview.

## Behavior / scope
- One new history record per selected document, grouped by request ID; database timestamp, requesting profile, session, exam, student identity, class, type, format and rank; reprints link to original record. Student name/class/type filter, 50-record pages, IST timestamps, individual Reprint.
- History is restricted to active admin/principal/super_admin roles, using existing profile authorization. Client cannot set server timestamp or change/delete records through granted privileges. Real policy compatibility must be verified against actual Supabase deployment; records are an operational log, not a cryptographically immutable audit.
- History tracks new V582/V583 bulk center only; old separate print buttons and earlier historical prints are not captured. No backfill is invented.
- Browser `beforeprint` (A4 iframe) signals a print/PDF request, not successful output or printer confirmation. Closing the native dialog or printing only some pages may still log all selected documents. Same-origin viewer and supported browser event are required. Duplicate events within one second are suppressed. Network/SQL failure is surfaced, not silently marked as recorded. HTTPS is required for browser UUID generation. No offline queue or retry of uncertain writes.
- Reprint regenerates the current official marksheet using original exam/template/student/class; it is not an archived PDF. Topper reprint is blocked if the original student/class/rank no longer matches a complete published result. Current session only; switch to the appropriate session to find earlier history. Class scope narrowed for reprint. No document snapshots or signed image URLs saved in history.

## QA pass 1
Node syntax check passed; index diff exactly two asset cache query versions against V582. Original source retained. SQL reviewed for additive changes, server timestamp, role-restricted SELECT/INSERT, no UPDATE/DELETE grants. SQL execution and policy tests unavailable in this environment.

## QA pass 2
Chromium with synthetic roster, mocked Supabase and mocked same-origin A4 iframe: individual preview no history; simulated beforeprint logs selected document; duplicate event suppression; history list; reprint restores correct student and links record; clicked topper rank captured; insert denial surfaced; six-document bulk request shares one request ID; name filter; original editor remains intact; no uncaught JS errors. Actual PDF, real A4 iframe, printer, iPad/mobile, database RLS and full roster concurrency are NOT verified.

## Rollback
Restore V582's three files; keep history table and data intact. Do not drop a production history table to roll back UI. If SQL is incompatible, leave new feature disabled/restore V582 and review schema before retrying.
