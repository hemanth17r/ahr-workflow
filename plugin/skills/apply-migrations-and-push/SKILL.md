---
name: apply-migrations-and-push
description: >-
  Executes unapplied database migrations, verifies project build safety, and pushes code to GitHub cleanly. Trigger on any deploy or push intent: "push", "push it", "push now", "push changes", "push to github", "sync to github", "deploy code", "ship updates", "apply migrations and push", "run migrations", "deploy changes", "commit and push", "ship this", or "let's push".
---

# Apply Database Migrations & Push to GitHub

## Rules
1. **Verify Project Context**: Check `git remote -v` and project path first to ensure operating on the correct target repository and database environment.
2. **Security & Secrets Guard**: Audit staged files to ensure `.env` files, API keys, passwords, credentials, tokens, or sensitive user data are NEVER staged or committed. Ensure `.gitignore` properly excludes secret files.
3. **Strict Schema-First Migration Gate (Zero-Drift Invariant)**:
   - **Pre-Flight Migration Scan**: Identify the specific newly created or modified `.sql` migration file(s) for the current task before touching code commits.
   - **Ban on Bulk Replay & Resets**: Strictly forbid running `supabase db push` or `supabase db reset` against remote/linked databases—never batch-replay old migration folders.
   - **High-Blast-Radius Stop & Warn Gate**: Before running any SQL or Git command, scan the target `.sql` file(s) and command flags. If any destructive operation is present (`DROP`, `TRUNCATE`, unscoped `DELETE`, dropping active columns, or `git push --force`), **halt before executing**, warn the user in 2–3 crisp lines (exact target, what changes, blast radius), and wait for explicit confirmation.
   - **Mandatory Surgical Execution Before Code Push**: Strictly forbid pushing code referencing new tables, columns, or RPCs before the exact target `.sql` file has been executed individually (`npx supabase db query --remote -f <file.sql>` or Supabase MCP) against the live database.
   - **Read-Only Post-Verification (`--read-only`)**: Immediately after applying the migration, run a read-only check (`npx supabase db query --remote --read-only "<SELECT ...>"`) to prove the target table, column, or RPC exists live without risking accidental writes before committing.
   - **Backward-Compatible Rollouts**: Adhere strictly to the Expand/Contract lifecycle—never drop active columns, rename tables, or add non-null columns without defaults in a single migration phase while active production clients are running.
4. **Verify Build, Tests & Threshold-Gated Stress Check**:
   - Always run project lint/type-check/build validation before committing.
   - **Exempt (Fast Path)**: Pure styling, CSS, color, icon, or static copy tweaks skip heavy testing (build + lint + related tests only).
   - **Mandatory Feature / Logic / DB Gate**: If changes add or modify a feature, business logic, user flow, or `.sql` migration, strictly block push until: (a) the project test suite passes including boundary and randomized malformed-input fuzz tests on the new logic, and (b) when SQL RPCs, triggers, constraints, or RLS changed, a rolled-back (`BEGIN; ... ROLLBACK;`) live DB write/update/permission-block/delete slice passes cleanly with zero persistent test rows left behind.
5. **Auto-Provision Cloud CI Gate**: Verify whether `.github/workflows/ci.yml` exists in the repository root. If missing, automatically stamp the Universal Polyglot CI workflow from `~/.gemini/config/templates/universal-ci.yml` to guarantee cloud-side build and type verification on GitHub.
6. **Clean Remote Push**: Create clear, descriptive git commits and push safely to the verified remote repository.

