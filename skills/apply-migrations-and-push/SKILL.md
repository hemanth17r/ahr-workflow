---
name: apply-migrations-and-push
description: >-
  Executes unapplied database migrations, verifies project build safety, and pushes code to GitHub cleanly. Trigger on any deploy or push intent: "push", "push it", "push now", "push changes", "push to github", "sync to github", "deploy code", "ship updates", "apply migrations and push", "run migrations", "deploy changes", "commit and push", "ship this", or "let's push".
---

# Apply Database Migrations, Security Gates & Safe Deploy/Push

## Coordinated Safety & Deploy Precedence Policy (Fail-Closed)
This skill owns the final pre-push / pre-deploy gate and coordinates strictly with `hold-git-push`, `semver-release-craft`, and `GEMINI.md` Zero-Leak / Blast-Radius rules. **Default = Halt & Confirm (`Tier B`) whenever uncertain.**

1. **Gate 1 — Context & `hold-git-push` Check**: Check `git remote -v`, project hosting target (`PROGRESS.md` / `SYSTEM_MAP.md`), and whether `hold-git-push` is active. If `hold-git-push` is active, remote `git push` is strictly forbidden (local commits only).
2. **Gate 2 — Security, Secrets & Public-Exposure Stop Gate (Zero-Leak — Overrides Auto-Deploy)**: Audit all modified, tracked, and staged files before ANY commit, push, or deploy (GitHub, Cloudflare, Vercel) for: (a) private keys, API tokens, `.env` secrets, `ADMIN_SECRET`, or DB passwords; (b) private-only files (`*.private.*`, `dist/.admin-secret.txt`) or private local OS paths (`C:\Users\...`, `/Users/...`) inside public assets; and (c) unapproved sensitive PII or locked content (intentional public portfolio socials/email/UPI excluded). If ANY leak is detected, **halt immediately**, warn the user with the exact finding and file, recommend remediation (env/Worker secret, strip path, exclude file, or rotate key), and wait for explicit confirmation before continuing. Ensure `.gitignore` and staging folders exclude all secret/private files.
3. **Gate 3 — SemVer & Agent-Discovery Sync (`semver-release-craft`)**: Before publishing any public web UI/route/product change, confirm `llms.txt` (root router + product deep `llms.txt`), JSON-LD/meta tags, and `vMAJOR.MINOR.PATCH` stamps are updated in the same changeset.
4. **Gate 4 — Strict Schema-First Migration Gate (Zero-Drift Invariant)**:
   - **Pre-Flight Migration Scan**: Identify the specific newly created or modified `.sql` migration file(s) for the current task before touching code commits.
   - **Ban on Bulk Replay & Resets**: Strictly forbid running `supabase db push` or `supabase db reset` against remote/linked databases—never batch-replay old migration folders.
   - **Mandatory Surgical Execution Before Code Push**: Strictly forbid pushing code referencing new tables, columns, or RPCs before the exact target `.sql` file has been executed individually (`npx supabase db query --remote -f <file.sql>` or Supabase MCP) against the live database.
   - **Read-Only Post-Verification (`--read-only`)**: Immediately after applying the migration, run a read-only check (`npx supabase db query --remote --read-only "<SELECT ...>"`) to prove the target table, column, or RPC exists live without risking accidental writes before committing.
   - **Backward-Compatible Rollouts**: Adhere strictly to the Expand/Contract lifecycle—never drop active columns, rename tables, or add non-null columns without defaults in a single migration phase while active production clients are running.
5. **Gate 5 — Verify Build, Tests & Threshold-Gated Stress Check**:
   - Always run project lint/type-check/build/syntax validation before committing or deploying.
   - **Exempt (Fast Path)**: Pure styling, CSS, color, icon, `llms.txt`, or static copy tweaks skip heavy DB stress tests (build + lint + related tests + Zero-Leak scan only).
   - **Mandatory Feature / Logic / DB Gate**: If changes add or modify a feature, business logic, user flow, or `.sql` migration, strictly block push/deploy until: (a) the project test suite passes including boundary and randomized malformed-input fuzz tests on the new logic, and (b) when SQL RPCs, triggers, constraints, or RLS changed, a rolled-back (`BEGIN; ... ROLLBACK;`) live DB write/update/permission-block/delete slice passes cleanly with zero persistent test rows left behind.
6. **Gate 6 — Fail-Closed 2-Tier Deploy Decision (`Tier A` vs `Tier B`)**:
   - **🟢 Tier A (Auto-Deploy Safe)**: Proceed directly to live deploy/push and report the verified live URL **ONLY** when Gates 1–5 are green AND changes are strictly limited to copy/CSS polish, small UI tweaks, `llms.txt`/JSON-LD/SemVer syncs, or read-only static updates (`<=5` functional files, ZERO backend/Worker/API logic, ZERO auth/RLS/keys, ZERO payments/pricing, ZERO DB/SQL, ZERO new routes/products, ZERO destructive ops).
   - **🛑 Tier B (Approval Required)**: **Halt before pushing or deploying** and ask in 2–3 lines (target, change, blast radius) for ANY DB/SQL change, destructive SQL/Git (`DROP`, `TRUNCATE`, unscoped `DELETE`, `push --force`, `reset --hard`, branch/tag deletes), auth/RLS/key rotation, payment/API/Worker change, new route/product launch, `>5` functional files, or ANY Zero-Leak warning.
7. **Auto-Provision Cloud CI Gate**: Verify whether `.github/workflows/ci.yml` exists in the repository root. If missing, automatically stamp the Universal Polyglot CI workflow from `~/.gemini/config/templates/universal-ci.yml` to guarantee cloud-side build and type verification on GitHub.
8. **Clean Remote Push / Staged Deploy**: Create clear, descriptive git commits and push/deploy safely using verified staged public folders only.

