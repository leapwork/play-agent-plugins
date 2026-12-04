<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/play-logo-light-v-c.svg">
  <img src="assets/play-logo-dark-v-c.svg" alt="Leapwork Play" width="200">
</picture>

# Leapwork Play for Codex

Connect Codex to Leapwork Play to create and record Playwright tests, run tests and runlists, investigate failures, and build agents alongside your local work. Sign in with your Leapwork Play account to use its existing access and permissions.

## What you can do

| Area | Examples |
| --- | --- |
| **Create** | Create test cases, or generate them from specs you upload to a knowledge base |
| **Record** | Describe a flow in plain English and Play records it as Playwright steps in a cloud browser |
| **Run** | Run a test case or a whole runlist, now or on a schedule, and see the results |
| **Debug and fix** | Find out why a run failed, fix the failing step, and rerun only the failed steps |
| **Build agents** | Create Leapwork agents that run on a schedule, an event or an API call |

## Before you start

You need:

- Codex, signed in.
- A Leapwork Play account.

## Sign in

1. Start a new Codex session, since sessions that were already open don't see the plugin.
2. The first time Codex uses Leapwork Play, it asks you to sign in. Complete the sign-in in your browser.

## Try it

- "Create a test case in Leapwork Play for this bug."
- "Search Leapwork Play for test cases mentioning admin."
- "Open the failing test case in Leapwork Play and start a browser session."

## Working with Leapwork Play

- **Approvals and questions.** If Leapwork Play needs your approval or more detail, Codex shows the question and carries on after you answer.
- **Long jobs.** Bigger jobs, such as recording a flow in a browser, keep running while Leapwork Play works. Codex gets the result, or the next question, when it is ready.

## The Leapwork Play MCP server

The plugin connects Codex to the Leapwork Play MCP server at `https://mcp.leapwork.ai/v2/mcp`. Every call runs with your own Leapwork Play permissions. The first time Codex does anything with your assets, runs, knowledge bases or triggers, it asks which workspace and team to use. The server gives Codex these tools:

**Assets**

| Tool | What it does |
| --- | --- |
| `play_find_assets` | Find, search, list or open test cases, runlists, knowledge bases, folders, agents and TypeScript files |
| `play_create_asset` | Create an empty test case, runlist, knowledge base, folder, agent or TypeScript file |
| `play_edit_asset` | Edit content, rename, move, duplicate or restore an asset, or configure a runlist |
| `play_delete_asset` | Delete an asset, empty the trash or remove a knowledge base source (always asks first) |

**Runs**

| Tool | What it does |
| --- | --- |
| `play_inspect_run` | Inspect run status, history and failures, with screenshots and videos when asked |
| `play_create_run_report` | Create a runlist reporting session from run ids |
| `play_run_tests` | Start a test-case or runlist run, or rerun failed steps |
| `play_stop_run` | Stop a run or cancel an upcoming scheduled run (always asks first) |

**Knowledge base**

| Tool | What it does |
| --- | --- |
| `play_add_to_knowledge_base` | Add a file or Git source to a knowledge base |
| `play_create_tests_from_kb` | Plan, create, stop or clear test case blueprints from a knowledge base |
| `play_ask_knowledge_base` | Answer a question from a knowledge base's content |

**Team**

| Tool | What it does |
| --- | --- |
| `play_get_team_context` | Pick your workspace and team, and view members, environments, credits, variables and settings |
| `play_set_team_settings` | Create or update environments, variables, settings and tags |

**Integrations and triggers**

| Tool | What it does |
| --- | --- |
| `play_list_integrations` | List triggers, events, Git and Azure DevOps connections, repos and branches |
| `play_configure_trigger` | Create, update, enable, disable or delete triggers (always asks first) |
| `play_manage_connections` | Link, publish, commit or unlink Git, and import or sync Azure DevOps (always asks first) |

**Browser recording**

| Tool | What it does |
| --- | --- |
| `play_web_automation` | Record browser steps into a test case in plain words |

**Helpers**

| Tool | What it does |
| --- | --- |
| `play_get_skill` | Step-by-step instructions for a multi-step job, such as recording or debugging |
| `play_get_pending` | Checks on a request that is still running or waiting for an answer |
| `play_respond` | Sends your answer to a question or approval from Leapwork Play |
| `play_cancel_workflow` | Stops a request that is still running |
| `play_search_docs` | Search Leapwork Play documentation |

## Troubleshooting

**Codex can't reach Leapwork Play**

- Make sure Leapwork Play is reachable from your machine.
- Re-authenticate Leapwork Play when Codex prompts you.
- Start a new Codex session.

**The connection dropped during a job**

Ask Codex to check the pending Leapwork Play request and continue from there.

## Privacy

See the [Leapwork privacy policy](https://leapwork.com/legal/privacy-policy/).

---

Playwright is a trademark of Microsoft Corporation. This project is not affiliated with or endorsed by Microsoft.
