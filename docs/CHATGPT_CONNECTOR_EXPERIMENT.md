# ChatGPT Connector Experiment

Date: 2026-07-21
Branch: `chatgpt/connector-experiment-2026-07-21`

## What was tested

This file was created from a ChatGPT conversation using the connected GitHub app.

## What actually happened

1. ChatGPT inspected the repository through GitHub connector actions.
2. ChatGPT attempted to clone the public repository into its Debian runtime with `git clone`.
3. The runtime could not resolve `github.com`, so no local clone was created.
4. ChatGPT created this branch through a GitHub connector action.
5. ChatGPT created this file through GitHub's repository contents API. GitHub created the commit directly on the branch.

## What this means

The GitHub connector workflow is not the same as Codex cloning a repository into a worktree. File reads and writes can happen directly through GitHub API operations without a local checkout.

That is enough to:

- inspect repository files and pull requests;
- create branches;
- create, replace, or delete files;
- create commits and pull requests;
- review diffs and CI status.

By itself, it does not provide a running application, installed dependencies, a local Supabase stack, type checking, or test execution. Verification must come from GitHub Actions, a connected deployment platform such as Vercel, or a separate execution environment such as Codex.

## Cross-stack interpretation

- **GitHub connector:** edits the durable source of truth through API-backed repository operations.
- **Supabase connector:** can inspect and operate a remote Supabase project directly. Any durable schema change should also be represented by a migration committed to GitHub.
- **Vercel connector:** can inspect projects, deployments, build output, and runtime logs. A deployment or CI system is where repository code is actually built and run.

## Practical limit

A full feature can theoretically be authored from ChatGPT by editing repository files through GitHub, applying corresponding backend changes through Supabase, and inspecting a Vercel preview. The weak point is the edit-run-fix loop: without a local or cloud worktree, errors are discovered only after CI or deployment runs, making multi-file development slower and less coherent than Codex.
