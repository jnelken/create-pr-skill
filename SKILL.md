---
name: create-pr
description: Generate or update a GitHub PR from the current branch using the /create-pr Claude Code plugin workflow. Use when asked to execute the create-pr workflow, create a PR summary, or open/update a PR with an AI-generated description.
---

# Create PR

## Overview
Execute the `/create-pr` plugin workflow to generate a PR title/body, push the branch if needed, and create or update the GitHub PR.

## Prerequisites
- Ensure `gh` is installed and authenticated.
- Ensure the repo has a configured `origin` remote.
- Ensure changes are committed on a branch.

## Workflow
1. Confirm the target repo and current branch.
2. Read `docs/ai-workflows/create-pr.md` when it exists for repo-specific expectations.
3. Run `/create-pr` in the Claude Code session.
4. Return the PR URL and state whether it was created or updated.
5. If it fails, report the error and suggest the next remediation step (auth, network, or `gh auth status`).
