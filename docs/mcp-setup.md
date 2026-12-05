# HW5 Part 2: Neon MCP server

## What it connects and why

The P3 app (AI Planning Companion) stores its data in a Neon Postgres project that was created through the Vercel integration. Every Vercel preview deployment gets its own Neon branch, named `preview/<git branch>`, copied from `main`. Drizzle migrations run on each branch when it deploys.

Before this server, answering "which migrations are on which preview database?" meant opening the Neon console, copying a connection string, and running `psql` by hand for each branch. With the Neon MCP server, Claude Code can list the branches, diff their schemas and run read-only SQL itself, and match the results against the repo's migration files and pull requests in one session.

## Setup (how to reproduce)

### 1. Add the server at project scope

From the HW5 folder:

```bash
claude mcp add --scope project --transport http neon "https://mcp.neon.tech/mcp?readonly=true&projectId=snowy-frog-08834886&secrets=none&category=branches&category=schema&category=querying"
```

Quote the URL: unquoted, the shell treats each `&` as "run in background". `--scope project` writes the server to [`.mcp.json`](../.mcp.json) so it is committed and shared, instead of only living in the local user config.

Each query parameter limits what the server can do:

| Parameter | Effect |
|---|---|
| `readonly=true` | Write tools (create or delete branches, run migrations, etc.) are removed. SQL runs read-only. |
| `projectId=snowy-frog-08834886` | The connection only sees the AI Planning Companion project. |
| `secrets=none` | Connection strings and passwords are redacted from tool results. |
| `category=branches`, `schema`, `querying` | Only these tool groups are loaded (18 tools). |

No API key is stored in the repo. Authentication is OAuth, and the token stays in Claude Code's local credential store.

### 2. Authorize with OAuth

1. Start Claude Code in the folder and type `/mcp`, choose `neon`, then **Authenticate**.
2. The browser opens Neon's consent page. Check that it shows the project id, the three tool categories, "No secrets" and **Permissions: Read only**, then **Approve**.
3. A second page asks to authorize the Neon MCP Server for your Neon **account**. Check the account name before clicking **Authorize** (see Troubleshooting).

### 3. Verify

```bash
claude mcp get neon
```

It should show `Scope: Project config`, `Status: ✔ Connected` and the URL above. In the Claude desktop app, the MCP servers dialog shows `neon` with type Web, Project, and a check mark ([screenshot](../evidence/part2-mcp/neon-connected.png)). In a session, ask Claude to list the project's branches; it should call `list_branches` and return `main` plus the preview branches.

## Troubleshooting: `HTTP 404 project not found`

This happened during setup, even though `claude mcp list` said Connected and the project id was right.

**Cause:** two separate Neon accounts with the same email. The project was created through Vercel, so it belongs to a Vercel-managed Neon account (organization "Vercel: gingobell"). Earlier, a different Neon account had been created by signing in to neon.tech with GitHub. Neon does not merge the two. OAuth ran in the default browser, which was signed in to the GitHub account, so the token was for an account that cannot see the project.

**How to spot it:** the account name on the "Authorize Neon MCP Server" page differs from the account shown in the Neon console that lists the project.

**Fix:**
1. In the default browser (the one OAuth opens), sign out of the Neon console.
2. Sign in to the Vercel-managed account from Vercel: project → **Storage** → the Neon database → **Open in Neon**. The neon.tech login page has no Vercel button, so this is the only way in.
3. In Claude Code, `/mcp` → `neon` → **Re-authenticate**, and confirm the account name before clicking **Authorize**.

Re-authenticating while still signed in to the wrong account, or signing in to the right account in a different browser, does not help.

Also: if `claude` is "command not found" in a terminal, the CLI is at `~/.local/bin/claude` and `~/.local/bin` is not on `PATH`.

## Demonstrated workflow: is migration 0004 on the PR #72 preview database?

Task given to Claude Code: list the Neon branches, compare the preview branch for `feat/time-block-proposal` (PR #72) with the default branch, check whether `drizzle/0004_open_question_minutes.sql` is applied there, and list preview branches whose pull requests are already merged or closed.

| Step | Tool | Result |
|---|---|---|
| 1. List branches | `list_branches` | 4 branches: `main` (default) and previews `preview/feat/time-block-proposal`, `preview/feat/preferences-page`, `preview/chore/security-reviewer` |
| 2. Schema diff | `compare_database_schema` (preview vs `main`) | Only difference: `open_questions` has two extra columns on the preview, `proposed_minutes integer` and `answer_options jsonb` |
| 3. Migrations | `run_sql` on both branches: `SELECT id, hash, created_at FROM drizzle.__drizzle_migrations` | Preview has 5 rows, `main` has 4. The extra row's hash equals the SHA-256 of `0004_open_question_minutes.sql` and its `created_at` equals the 0004 entry in `drizzle/meta/_journal.json`. **0004 is applied on the preview only.** |
| 4. Stale previews | `gh pr list --state all` in the P3 repo | PRs #72, #76 and #77 are all open, so no preview branch belongs to a merged or closed PR. |

Conclusion: PR #72's migration has been tested on its own preview database and has not reached production. `main` gets it when the PR merges and production deploys. No preview branch needs cleanup.

Nothing in Neon was changed. All calls were reads, and the server had no write tools.

The full session log, with each tool call's input and result, is in [`evidence/part2-mcp/neon-demo-session.txt`](../evidence/part2-mcp/neon-demo-session.txt).

## What this enables

- Checking database state per pull request, which the app's per-PR preview branches make important, without leaving Claude Code or handling connection strings.
- Joining three sources in one answer: the live database (Neon MCP), the migration files in the repo, and pull request status (`gh`).
- Doing it safely. Read-only mode, project scoping and secret redaction are enforced by the server, not left to the prompt.
