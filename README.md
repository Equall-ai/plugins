# Equall plugin marketplace

Connect your AI agent to [Equall](https://equall.com). Search your data rooms by name, ask questions about published governance reports, and read the source documents behind citations. In ChatGPT, you can also open existing Equall dashboards in a read-only widget.

## Installation

### ChatGPT desktop / Codex

```sh
codex plugin marketplace add https://github.com/Equall-ai/plugins
codex plugin add equall@equall
```

Sign in to your Equall account when prompted, then open a new chat with the Equall plugin selected.

### Claude Code

Add the marketplace:

```sh
claude plugin marketplace add https://github.com/Equall-ai/plugins
```

The marketplace uses Claude Code's catalog format. The Equall plugin uses the portable Agent Plugins format, which requires a client that supports `mcp.json` to load its MCP tools. Claude Code's `.mcp.json` configuration is not included.

## Using Equall

Start with a question:

- “Which Equall data rooms can I access?”
- “Find the Equall data room for Acme.”
- “Who sits on the board of this company?”
- “What does the document cited for investor approval rights say? Include the source link and page.”
- “Show me the Governance dashboard for Acme.”

The plugin uses your Equall account's access permissions. In ChatGPT, use the dashboard widget to browse available sections and tables. Ask ChatGPT to reopen the dashboard after the underlying data changes.

## Connection

`https://equall.com/mcp` is Equall's production MCP endpoint and OAuth resource identifier. Authentication uses your Equall account through your client's sign-in flow.

## Development

Plugins follow the [Agent Plugins specification](https://agent-plugins.org/specification). The marketplace catalog lives in `.claude-plugin/marketplace.json`, and each plugin lives under `plugins/`.

```text
.claude-plugin/marketplace.json
plugins/equall/
├── plugin.json
├── mcp.json
├── skills/equall-governance/SKILL.md
└── assets/equall.svg
```

Register a local checkout with Codex from the repository root:

```sh
codex plugin marketplace add "$PWD"
codex plugin add equall@equall
```

Validate the marketplace and check plugin discovery:

```sh
claude plugin validate --strict .
codex plugin list --marketplace equall --available --json
```

To check the live connection, sign in and ask which data rooms you can access.

## References

- [Agent Plugins specification](https://agent-plugins.org/specification)
- [OpenAI plugin packaging and marketplaces](https://developers.openai.com/plugins/build/plugins)
- [OpenAI MCP connection setup](https://developers.openai.com/plugins/deploy/connect-chatgpt)
- [Claude Code marketplace authoring](https://code.claude.com/docs/en/plugins/create-marketplace)
- [Claude Code plugin manifests](https://code.claude.com/docs/en/plugins/manifest-reference)
