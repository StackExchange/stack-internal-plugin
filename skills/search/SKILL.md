---
name: search
description: Search Stack Internal when the user asks about their organization's knowledge, policies, technical decisions, or documentation, or explicitly asks to look something up in Stack Internal.
---

Choose exactly one regional Stack Internal MCP connector before making any tool call:

- If the user says their workspace is EU-hosted, or its region is already known to be EU, use `Stack Internal MCP EU` only.
- Otherwise use `Stack Internal MCP US` only. US is the default when no EU region is specified or known.
- Do not try the other region first or fall back to it after a connection, authentication, or search failure. The presence or failure of a connector does not establish the workspace's region. If the selected connector is unavailable, explain which one needs to be connected and stop.

Use only the selected connector's tools for the following steps.

1. Search for the user's topic with `search_nodes`. Start with a clear phrase, then narrow or change terms if the results are too broad or miss the likely terminology.
2. Retrieve the most relevant results with `get_node`, using node IDs from the search results. Read the available text and metadata, including dates, classification, and trust information when present.
3. Answer from the retrieved nodes and link to their original sources when the server provides URLs. If no URL is available, identify the source by title and node ID. Distinguish source facts from your own inference, and call out stale or conflicting guidance.
4. If the connection fails or the sources do not answer the question, say so plainly. Do not invent internal facts.
