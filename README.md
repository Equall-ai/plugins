# Equall plugin marketplace

Connect your AI agent to [Equall](https://equall.com). Find a data room by name, check company records as of a date, and trace changes back to the documents that support them. In ChatGPT, you can also open existing Equall dashboards in a read-only widget.

## Installation

### ChatGPT desktop / Codex

```sh
codex plugin marketplace add https://github.com/Equall-ai/plugins
codex plugin add equall@equall
```

Sign in to your Equall account when prompted, then open a new chat with the Equall plugin selected.

### Claude Code

Install the plugin from the Equall marketplace.

```sh
claude plugin install equall --marketplace Equall-ai/plugins
```

Start a new Claude Code session and run `/mcp` to sign in to Equall. Try asking “Which Equall data rooms can I access?”

## Using Equall

Try asking one of these questions.

- “Which Equall data rooms can I access?”
- “Find the Equall data room for Acme.”
- “Who sat on Acme’s board at the end of 2025? Cite the sources.”
- “How has the number of authorized common shares changed over time?”
- “What does the document cited for investor approval rights say? Include the source link and page.”
- In ChatGPT, “Show me the Governance dashboard for Acme.”

The plugin is read-only and uses your Equall account's access permissions. Record, finding, and document reads default to Main. Include the editing session number or share its Equall link to review work in progress. If Main has no structured records, the plugin can use a published governance report.

The `equall-diligence` skill helps the agent compare records with the documents behind them. For example, ask “Which approvals would Acme need to issue more preferred shares, and which of those approvals do the signed consents cover?” The agent can check the voting rules, identify exceptions, and flag any gaps in the evidence.

### Records, findings, and source documents

| Tool | What it returns |
| --- | --- |
| `get_record_types` | Available record types, fields and date coverage for a room. |
| `get_records` | Records at the latest covered date or a date you specify, with optional filters and supporting sources. |
| `get_record_history` | Changes to one record in chronological order, with effective dates and available evidence. |
| `get_findings` | Saved issues, affected records, reasons, and any later resolutions. |
| `search_dataroom` | Ranked filename, text, and table matches with document IDs and excerpts. |
| `read_document` | Source text and tables for a window of PDF pages. |

State includes provisional assumptions by default. Ask for documented values only to exclude them. Review-only rows require separate verification.

Follow a citation to open the source in Equall, or ask the agent to read the cited PDF pages. Incomplete coverage can leave gaps in the history. A missing entry alone does not establish that an event never happened.

In ChatGPT, use the dashboard widget to browse sections and tables. If the widget is unavailable, follow the dashboard link. Ask ChatGPT to reopen the dashboard after the underlying data changes.

## Connection

`https://equall.com/mcp` is Equall's production MCP endpoint and OAuth resource identifier. Authentication uses your Equall account through your client's sign-in flow.

## Development

The plugin follows the [Agent Plugins specification](https://agent-plugins.org/specification). Codex and Claude share `mcp.json` and the `equall-diligence` skill. The Claude directory requires a separate `.claude-plugin/plugin.json` manifest, which points to `./mcp.json`. Keep the version in both manifests in sync.

```text
.claude-plugin/marketplace.json
plugins/equall/
├── .claude-plugin/plugin.json
├── .claude-plugin/icon.png
├── plugin.json
├── mcp.json
├── skills/equall-diligence/SKILL.md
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
claude plugin validate --strict --profile directory plugins/equall
codex plugin list --marketplace equall --available --json
```

To check the live connection, sign in and ask which data rooms you can access.

## References

- [Agent Plugins specification](https://agent-plugins.org/specification)
- [OpenAI plugin packaging and marketplaces](https://developers.openai.com/plugins/build/plugins)
- [OpenAI MCP connection setup](https://developers.openai.com/plugins/deploy/connect-chatgpt)
- [Claude Code marketplace authoring](https://code.claude.com/docs/en/plugins/create-marketplace)
- [Claude Code plugin manifests](https://code.claude.com/docs/en/plugins/manifest-reference)

## License

Copyright 2026 Equall Inc.

This repository is licensed under the [Apache License, Version 2.0](LICENSE).
