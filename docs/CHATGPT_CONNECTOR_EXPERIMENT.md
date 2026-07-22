# ChatGPT Connector Experiment

Date: 2026-07-21
Branch: `chatgpt/connector-experiment-2026-07-21`
Draft PR: #1

## What was tested

This file was created from a ChatGPT conversation using the connected GitHub app.

## Direct GitHub connector path

1. ChatGPT inspected the repository through GitHub connector actions.
2. ChatGPT attempted to clone the public repository into its Debian runtime with `git clone`.
3. The runtime could not resolve `github.com`, so no local clone was created.
4. ChatGPT created this branch through a GitHub connector action.
5. ChatGPT created files through GitHub's repository contents API. GitHub created commits directly on the branch.
6. ChatGPT opened draft pull request #1 through the connector.
7. The connector found no CI workflow runs or commit statuses for the branch commit.

## Hybrid runtime probe

ChatGPT also tested a limited hybrid path:

1. Create `scripts/chatgpt-runtime-probe.mjs` through the GitHub connector.
2. Read that individual file back through the connector.
3. Manually copy its contents into the writable Debian runtime.
4. Execute it with the runtime's installed Node.js.

Observed output:

```json
{
  "node": "v22.16.0",
  "platform": "linux",
  "architecture": "x64",
  "sum": 17,
  "message": "Executed inside the ChatGPT Debian runtime after connector-based file transfer."
}
```

The runtime had Git 2.47.3, Node.js 22.16.0, and npm 10.9.2. It did not have pnpm or Docker. The repository requires Node.js 24+ and pnpm 11+, so the full application could not be installed or tested in this runtime even if its files were reconstructed manually.

## What this means

The GitHub connector workflow is not the same as Codex cloning a repository into a worktree. File reads and writes can happen directly through GitHub API operations without a local checkout.

That is enough to:

- inspect repository files and pull requests;
- create branches;
- create, replace, or delete files;
- create commits and pull requests;
- review diffs and CI status.

Selected source files can be copied manually into the Debian runtime and executed when they have no unavailable dependencies. This is possible but is not a synchronized repository checkout: there is no automatic index, package installation, branch state, or edit-run-commit loop.

By itself, the GitHub connector does not provide a running application, installed dependencies, a local Supabase stack, type checking, or test execution. Verification must come from GitHub Actions, a connected deployment platform such as Vercel, or a separate execution environment such as Codex.

## Cross-stack observations

During the same conversation, ChatGPT used the Supabase connector to:

- list the `jarvis-app` public tables and confirm RLS was enabled;
- list applied database migrations;
- run the Supabase security advisors, which returned no notices;
- list Edge Functions.

ChatGPT used the Vercel connector to:

- list `jarvis-web` deployments;
- inspect the latest production deployment and its linked GitHub commit;
- inspect build logs;
- fetch the deployed application and confirm an HTTP 200 response with the Jarvis sign-in page.

## Cross-stack interpretation

- **GitHub connector:** edits the durable source of truth through API-backed repository operations.
- **Supabase connector:** can inspect and operate a remote Supabase project directly. Any durable schema change should also be represented by a migration committed to GitHub.
- **Vercel connector:** can inspect projects, deployments, build output, runtime logs, and deployed URLs. Vercel or CI is where repository code is actually built and run.

## Practical limit

A full feature can theoretically be authored from ChatGPT by editing repository files through GitHub, applying corresponding backend changes through Supabase, and inspecting a Vercel preview. The weak point is the edit-run-fix loop: without a synchronized local or cloud worktree, errors are discovered only after CI or deployment runs, making multi-file development slower and less coherent than Codex.
