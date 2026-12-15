# Stack Internal plugin for AI Agents

![Stack Internal logo](assets/stack-internal-logo.png)

This plugin adds a search skill for Stack Internal knowledge. With a connected, read-only Stack Internal MCP server, it helps AI Agents search indexed knowledge nodes, retrieve relevant results, and cite the original sources when answering questions about your organization.

This plugin follows the [Agent Plugins 1.0.0 manifest standard](https://agent-plugins.org/schemas/1.0.0/plugin.schema.json).

## Contents

- `plugin.json` declares the plugin's name and metadata.
- `mcp.json` declares the default US MCP server for Agent Plugins.
- `.mcp.json` declares the US and EU MCP connectors for Claude.
- `skills/search/SKILL.md` guides AI Agents' search and source-reading workflow.

## MCP addresses and data handling

Stack Internal offers separate MCP addresses for US- and EU-hosted workspaces:

- **United States (default):** `https://mcp.stackinternal.com`
- **European Union:** `https://mcp.eu.stackinternal.com`

Each MCP address connects to the Stack Internal regional application and data plane assigned to your workspace. Stack Internal's regional hosting commitment applies to that application and data plane, subject to your service agreement. When you use the plugin in Claude, Claude sends the request and receives the result through Anthropic's infrastructure. Choosing a Stack Internal MCP address does not control where Claude processes or stores prompts, results, or conversation data. See [Stack Internal regional hosting](https://support.stackinternal.com/support/solutions/articles/22000296699-stack-internal-regional-hosting-and-resilience) and [Claude connector data handling](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities).

In Claude, install this plugin and connect only the entry that matches your workspace's region in the plugin's **Connectors** section: **Stack Internal MCP US** for a US-hosted workspace, or **Stack Internal MCP EU** for an EU-hosted workspace. US is the default when no EU region is specified or known. The search skill uses only that region's connector and does not switch to the other region if a connection or search fails. The plugin does not detect your workspace's region automatically. On Team and Enterprise plans, an organization owner must make the regional connector available to members; each member then connects with their own account.

For other Agent Plugin clients, `mcp.json` uses the US address by default; change that URL to the EU address before installing for an EU-hosted workspace. The server runs at the root URL; do not append `/mcp`. See the [MCP server overview](https://support.stackinternal.com/support/solutions/articles/22000295773-mcp-server-overview) and [Stack Internal privacy notice](https://policies.stackoverflow.co/internal/privacy-notice/).

## Configure and test

Users sign in through [OAuth 2.1 with PKCE](https://support.stackinternal.com/support/solutions/articles/22000296041-mcp-server-infosec-overview-and-faq); no credentials belong in this repository.

The [current server](https://support.stackinternal.com/support/solutions/articles/22000296130-mcp-server-quickstart) exposes two read-only tools, `search_nodes` and `get_node`, subject to the service's access controls and your organization's policies.

## Ecosystem dependent differences

- OpenAI Plugin utilizes `extensions` in `plugin.json` to define the marketplace listing.
- Claude Plugin requires a `plugin.json` and `icon.png` in the `.claude-plugin` directory for marketplace listing. Its `.mcp.json` lists both regional connectors.

## License

The plugin files are distributed under the [proprietary license](LICENSE). Stack Internal service use remains subject to the applicable service agreement and policies linked above.
