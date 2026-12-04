---
name: get-started
description: Get started with Leapwork Play. Find test cases, runlists, knowledge bases, and agents in a workspace, run and inspect tests, record browser steps, and generate test cases from knowledge bases. Use when the user asks to create, run, debug, or find test assets in Leapwork Play, or when you need context about the connected Leapwork Play workspace and team.
---

# Get started with Leapwork Play

## When to use this skill

- The user asks about Leapwork Play test cases, runlists, knowledge bases, agents, or browser sessions.
- The user wants to find, create, edit, run, or debug tests in Leapwork Play.
- You are about to call a Leapwork Play tool and need the connected workspace and team context first.

## First step: settle the workspace and team

Before calling a data tool, call `play_get_team_context` to learn which
workspace and team the signed-in account can reach.

- If there is only one workspace and team, proceed with those.
- If there are several, ask the user to pick one. Do not guess.

## Then pick the right tool

- Find assets: `play_find_assets` (test cases, runlists, knowledge bases, agents).
- Run or stop tests and runlists: `play_run_tests`, `play_stop_run`.
- Inspect runs, failures, and screenshots: `play_inspect_run`.
- Create or edit test cases and agents, record browser steps: `play_edit_asset`, `play_web_automation`.
- Generate test cases from a knowledge base: `play_create_tests_from_kb`.
- Delete an asset: `play_delete_asset`, always after the user confirms.
- Review or resume pending approvals: `play_get_pending`, `play_respond`.

## Rules

- Never invent workspace, team, asset, or run ids. Get them from the tools first.
- Do not show company or team ids to the user unless they ask for them.
- Bulk team-wide delete is not available. For a single asset, ask the user to
  confirm before deleting.
- Only data from workspaces and teams the signed-in user belongs to is reachable.
