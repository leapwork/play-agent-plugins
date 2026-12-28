<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/leapwork/play-agent-plugins/main/play-claude-plugin/assets/play-logo-light-v-c.svg">
    <img src="https://raw.githubusercontent.com/leapwork/play-agent-plugins/main/play-claude-plugin/assets/play-logo-dark-v-c.svg" alt="Leapwork Play" width="240">
  </picture>
</p>

<h1 align="center">Leapwork Play MCP Server</h1>

<p align="center">
  <b>The official Model Context Protocol (MCP) server for Leapwork Play: a cloud-hosted connection that lets your AI tools create, record, run and debug Playwright-based tests with your own Leapwork Play account.</b>
</p>

<!-- Line 1 · Project -->
<p align="center">
  <a href="https://leapwork.ai/"><img src="https://img.shields.io/badge/Official-Leapwork-002423" alt="Official Leapwork server"></a>
  <a href="https://github.com/leapwork/play-agent-plugins"><img src="https://img.shields.io/github/stars/leapwork/play-agent-plugins?style=flat&amp;logo=github&amp;label=Stars&amp;color=002423" alt="GitHub stars"></a>
  <a href="https://github.com/leapwork/play-agent-plugins/blob/main/LICENSE.md"><img src="https://img.shields.io/badge/License-MIT-002423" alt="License: MIT"></a>
</p>

<!-- Line 2 · Protocol & access -->
<p align="center">
  <a href="https://modelcontextprotocol.io"><img src="https://img.shields.io/badge/Model_Context_Protocol-compatible-000000?logo=modelcontextprotocol&amp;logoColor=white" alt="Model Context Protocol compatible"></a>
  <a href="https://registry.modelcontextprotocol.io/"><img src="https://img.shields.io/badge/MCP_Registry-io.github.leapwork%2Fplay-000000?logo=modelcontextprotocol&amp;logoColor=white" alt="MCP Registry: io.github.leapwork/play"></a>
  <a href="https://docs.leapwork.com/leapwork-play/latest/mcp-integrations"><img src="https://img.shields.io/badge/Auth-OAuth-2E8B57" alt="Auth: OAuth"></a>
  <a href="https://docs.leapwork.com/leapwork-play/latest/mcp-integrations"><img src="https://img.shields.io/badge/Transport-Streamable_HTTP-618FA4" alt="Transport: Streamable HTTP"></a>
</p>

<!-- Line 3 · Capabilities -->
<p align="center">
  <a href="https://docs.leapwork.com/leapwork-play/latest/play/getting-started-with-leapwork-play"><img src="https://img.shields.io/badge/Test_cases-618FA4" alt="Test cases"></a>
  <a href="https://docs.leapwork.com/leapwork-play/latest/feature-guides/runlists"><img src="https://img.shields.io/badge/Runlists-618FA4" alt="Runlists"></a>
  <a href="https://docs.leapwork.com/leapwork-play/latest/feature-guides"><img src="https://img.shields.io/badge/Knowledge_bases-618FA4" alt="Knowledge bases"></a>
  <a href="https://docs.leapwork.com/leapwork-play/latest/feature-guides/agent-assets-create-and-use-agents"><img src="https://img.shields.io/badge/Agents-618FA4" alt="Agents"></a>
  <a href="https://docs.leapwork.com/leapwork-play/latest/feature-guides/typescript-and-playwright-editor"><img src="https://img.shields.io/badge/Playwright-2EAD33" alt="Playwright"></a>
</p>

<p align="center">
  <a href="https://docs.leapwork.com/leapwork-play/latest/mcp-integrations"><b>Getting started</b></a> ·
  <a href="https://docs.leapwork.com/leapwork-play/latest"><b>Documentation</b></a> ·
  <a href="https://docs.leapwork.com/leapwork-play/latest/join-the-community"><b>Community</b></a> ·
  <a href="https://support.leapwork.com/s/contactsupport"><b>Support</b></a>
</p>

---

The **official Leapwork Play MCP Server** connects your AI client to [Leapwork Play](https://leapwork.ai/), so you can build, run and fix [Playwright](https://playwright.dev/)-based tests from the same place you write code. You sign in with **OAuth**, and every action uses the access and permissions of your Leapwork Play account.

With the Leapwork Play MCP Server, you can:

* **Create and record** test cases by describing a flow in plain English or by generating them from specs in a knowledge base.
* **Run** a test case or a whole runlist, now or on a schedule, and see the results.
* **Debug and fix** failed runs, update the failing step, and rerun only the steps that failed.
* **Build agents and triggers** that automate work on a schedule, an event or an API call.

Connect once, then describe what you need. Your AI client picks the right Leapwork Play actions and asks you when it needs an answer or approval.

## One-click setup

Pick your AI client below to add Leapwork Play.

<table align="center">
  <tr>
    <td align="center" width="180">
      <a href="https://grok-build.directory/plugins/leapwork-play">
        <img src="https://img.shields.io/badge/Cursor-000000?style=for-the-badge&amp;logo=cursor&amp;logoColor=white" alt="Add to Cursor"><br>
        <b>Add to Cursor</b>
      </a>
      <br><sub>Build and run tests next to your code.</sub>
    </td>
    <td align="center" width="180">
      <a href="https://vscode.dev/redirect/mcp/install?name=play&amp;config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.leapwork.ai%2Fmcp%22%7D">
        <img src="https://img.shields.io/badge/VS_Code-0098FF?style=for-the-badge" alt="Add to VS Code"><br>
        <b>Add to VS Code</b>
      </a>
      <br><sub>Debug test failures with GitHub Copilot.</sub>
    </td>
    <td align="center" width="180">
      <a href="https://chatgpt.com/plugins/plugin_asdk_app_6b129898b1288191a4c262e9213105a6">
        <img src="https://img.shields.io/badge/ChatGPT_%26_Codex-10A37F?style=for-the-badge" alt="Add to ChatGPT and Codex"><br>
        <b>Add to ChatGPT and Codex</b>
      </a>
      <br><sub>Create and check tests from a chat.</sub>
    </td>
    <td align="center" width="180">
      <a href="https://antigravity.google/docs/marketplace/?plugin=leapwork-play">
        <img src="https://img.shields.io/badge/Antigravity-4285F4?style=for-the-badge&amp;logo=google&amp;logoColor=white" alt="Add to Google Antigravity"><br>
        <b>Add to Antigravity</b>
      </a>
      <br><sub>Install from the Antigravity Marketplace.</sub>
    </td>
  </tr>
</table>

Or set up Leapwork Play with your client's own command or configuration:

| Client | Command or configuration |
| --- | --- |
| Cursor | Open the [Leapwork Play plugin](https://grok-build.directory/plugins/leapwork-play) and install it |
| Codex Desktop / ChatGPT | **Plugins** → search for **Leapwork Play** → **Install**, or open the [Leapwork Play plugin](https://chatgpt.com/plugins/plugin_asdk_app_6b129898b1288191a4c262e9213105a6) |
| Codex CLI | `codex plugin marketplace add leapwork/play-agent-plugins`, then `codex plugin add leapwork-play@leapwork` |
| Google Antigravity | **Customizations → Marketplace** → search for **Leapwork Play** → **Add**, or run `agy plugin install leapwork-play@antigravity-plugins-partners` |
| VS Code / GitHub Copilot | Add `"play": { "type": "http", "url": "https://mcp.leapwork.ai/mcp" }` under `servers` in `.vscode/mcp.json`, then use Copilot Chat in **Agent** mode |
| GitHub Copilot CLI | `copilot plugin marketplace add leapwork/play-agent-plugins`, then `copilot plugin install leapwork-play@leapwork` |
| Claude Code | `/plugin marketplace add leapwork/play-agent-plugins`, then `/plugin install leapwork-play@leapwork`. Run `/mcp` to authenticate if needed |
| Any other MCP client | Use the server URL `https://mcp.leapwork.ai/mcp` |

> [!TIP]
> Sign in with your Leapwork Play account in the browser when your client asks. No API key is needed.

Each plugin folder's `README.md` describes what the plugin does in that agent: [Claude Code](play-claude-plugin), [Codex](play-codex-plugin), [GitHub Copilot](play-copilot-plugin), [Cursor](play-cursor-plugin) and [Google Antigravity](play-antigravity-plugin).

---

## Example workflows

Describe what you want in your client's chat. If you belong to more than one workspace or team, you'll be asked which one to use.

* **Create**: "Create a Leapwork Play test case for this password reset bug."
* **Record**: "Record a test that opens our staging site, searches for a product, and checks the results."
* **Run**: "Run TC-28 in Leapwork Play and tell me the result."
* **Debug**: "Why did the latest run of TC-28 fail?"
* **Run a suite**: "Run the Nightly smoke runlist and summarize any failures."

If Leapwork Play needs an answer or approval, your client shows the question and continues after you reply.

---

## Repository layout

Each agent reads its marketplace file from the repository root, and that file points to the agent's plugin folder:

| Marketplace file | Read by | Points to |
| --- | --- | --- |
| `.claude-plugin/marketplace.json` | Claude Code | `play-claude-plugin` |
| `.agents/plugins/marketplace.json` | Codex | `play-codex-plugin` |
| `.github/plugin/marketplace.json` | GitHub Copilot | `play-copilot-plugin` |
| `.cursor-plugin/marketplace.json` | Cursor | `play-cursor-plugin` |

Antigravity has no marketplace file; it installs from the `play-antigravity-plugin` folder.

Keep `version` in step across the plugin manifests and marketplace files when you release.

---

## Support and policies

- [Report a plugin issue](https://github.com/leapwork/play-agent-plugins/issues)
- [Leapwork Play documentation](https://docs.leapwork.com/leapwork-play/latest)
- [Privacy policy](https://leapwork.com/legal/privacy-policy/)
- [Terms](https://leapwork.com/legal/trial-evaluation-agreement/)

Review requested actions before approving them. Tool arguments and results can include test case data, team variables, run screenshots and videos. Never include credentials, secrets or customer test data in public reports.

---

Playwright is a trademark of Microsoft Corporation. This project is not affiliated with or endorsed by Microsoft.
