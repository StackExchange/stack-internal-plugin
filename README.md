# Stack Internal plugin for AI Agents

![Stack Internal logo](assets/stack-internal-logo.png)

This plugin adds a search skill for Stack Internal knowledge. With a connected, read-only Stack Internal MCP server, it helps AI Agents search indexed knowledge nodes, retrieve relevant results, and cite the original sources when answering questions about your organization.

This plugin follows the [Agent Plugins 1.0.0 manifest standard](https://agent-plugins.org/schemas/1.0.0/plugin.schema.json).

## Contents

- `plugin.json` declares the plugin's name and metadata.
- `mcp.json` declares the MCP server for Agent Plugins.
- `.mcp.json` declares the MCP connector for Claude.
- `skills/search/SKILL.md` guides AI Agents' search and source-reading workflow.

## Connect in Claude

Install this plugin and connect **Stack Internal MCP** on its **Connectors** page. If your organization already provides a Stack Internal connector for your workspace, you can use that connection with the search skill. On Team and Enterprise plans, an organization owner must make the connector available to members; each member then connects with their own account.

The plugin sends search requests to the connected Stack Internal MCP server, and the server returns results to Claude. Claude's handling of that content follows your Anthropic plan and settings. See [Claude connector data handling](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) and the [Stack Internal privacy notice](https://policies.stackoverflow.co/internal/privacy-notice/).

For other Agent Plugin clients, configure `mcp.json` with the MCP server address for your workspace before installing. The server runs at the root URL; do not append `/mcp`.

## Configure and test

Users sign in through [OAuth 2.1 with PKCE](https://support.stackinternal.com/support/solutions/articles/22000296041-mcp-server-infosec-overview-and-faq); no credentials belong in this repository.

The [current server](https://support.stackinternal.com/support/solutions/articles/22000296130-mcp-server-quickstart) exposes two read-only tools, `search_nodes` and `get_node`, subject to the service's access controls and your organization's policies.

## Ecosystem dependent differences

- OpenAI Plugin utilizes `extensions` in `plugin.json` to define the marketplace listing.
- Claude Plugin requires a `plugin.json` and `icon.png` in the `.claude-plugin` directory for marketplace listing. Its `.mcp.json` declares one connector.

## License

The plugin files are distributed under the [proprietary license](LICENSE). Stack Internal service use remains subject to the applicable service agreement and policies linked above.
