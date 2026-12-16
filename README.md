<p align="center">
  <img src="assets/fullenrich-icon.svg" alt="FullEnrich logo" width="72" height="72">
</p>

# FullEnrich MCP Server

[![M8ven Score](https://m8ven.ai/badge/mcp/fullenrich-fullenrich-mcp-h39azp?v=57c9562727a961124401a6c94df1a64b)](https://m8ven.ai/mcp/fullenrich-fullenrich-mcp-h39azp?s=readme)

<p align="center">
  Official remote MCP server for <a href="https://fullenrich.com">FullEnrich</a>: search B2B people and companies, enrich verified work emails and mobile phone numbers, and export results, from any MCP client.
</p>

<p align="center">
  <a href="https://cursor.com/install-mcp?name=fullenrich&config=eyJ1cmwiOiJodHRwczovL21jcC5mdWxsZW5yaWNoLmNvbS9tY3AifQ%3D%3D"><img src="https://img.shields.io/badge/Add_to-Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white" alt="Add to Cursor"></a>
  <a href="https://vscode.dev/redirect/mcp/install?name=fullenrich&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.fullenrich.com%2Fmcp%22%7D"><img src="https://img.shields.io/badge/Add_to-VS_Code-0098FF?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="Add to VS Code"></a>
  <a href="https://claude.ai/directory/fullenrich-mcp"><img src="https://img.shields.io/badge/Add_to-Claude-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Add to Claude"></a>
</p>

```text
https://mcp.fullenrich.com/mcp
```

| Detail | Value |
|---|---|
| **Type** | Remote (hosted by FullEnrich), nothing to install or run |
| **Transport** | Streamable HTTP |
| **Auth** | OAuth 2.1 (PKCE, dynamic client registration). Sign in with your FullEnrich account, no API key to copy |
| **Tools** | 13 (search, enrichment, export, credits) |
| **Category** | Sales, B2B data enrichment |
| **Requires** | A [FullEnrich](https://fullenrich.com) account with credits |
| **Registry** | Official MCP Registry: [`io.github.FullEnrich/fullenrich`](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.FullEnrich/fullenrich) |

This repository is the public distribution page of the FullEnrich MCP server: documentation and client configuration. The server itself is hosted and operated by FullEnrich; its source code is not in this repository.

## What you can do

- **Find people and companies** by title, seniority, function, industry, location, company size or name.
- **Enrich contacts** with verified work emails and mobile phone numbers, through waterfall enrichment across 20+ data providers.
- **Reverse-lookup** a contact from an email address.
- **Export** search and enrichment results to CSV or JSON.
- **Check credits** before any paid action.

## Try asking

- "Check my FullEnrich credits."
- "Find 20 VP Sales at software companies in France with 50 to 200 employees."
- "Enrich the emails and phones of these 15 contacts."
- "Who is behind `jane.doe@acme.com`?"
- "Export every Head of Growth at fintechs in London to CSV."

## Setup

### Claude (web, desktop, mobile)

Open [FullEnrich in the Claude directory](https://claude.ai/directory/fullenrich-mcp), click **Connect**, and sign in with your FullEnrich account.

Or add it as a custom connector: **Customize → Connectors → + → Add custom connector**, URL `https://mcp.fullenrich.com/mcp`. On Team and Enterprise plans, an owner adds it first under **Organization settings → Connectors**. See [Anthropic's guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

### Claude Code

```sh
claude mcp add --transport http fullenrich https://mcp.fullenrich.com/mcp
```

Then run `/mcp` in Claude Code and authenticate.

### ChatGPT

Add a custom MCP server with the URL `https://mcp.fullenrich.com/mcp` and **OAuth** authentication, then sign in with your FullEnrich account. Availability depends on your ChatGPT plan and workspace settings. See [OpenAI's guide](https://developers.openai.com/api/docs/guides/developer-mode).

### Cursor

Click **Add to Cursor** above, or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "fullenrich": {
      "url": "https://mcp.fullenrich.com/mcp"
    }
  }
}
```

### VS Code (GitHub Copilot)

Click **Add to VS Code** above, or add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "fullenrich": {
      "type": "http",
      "url": "https://mcp.fullenrich.com/mcp"
    }
  }
}
```

### Windsurf

Add this to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "fullenrich": {
      "serverUrl": "https://mcp.fullenrich.com/mcp"
    }
  }
}
```

### OpenAI Codex CLI

```sh
codex mcp add fullenrich --url https://mcp.fullenrich.com/mcp
```

### Gemini CLI

```sh
gemini mcp add --transport http fullenrich https://mcp.fullenrich.com/mcp
```

### Any other MCP client

Use the URL `https://mcp.fullenrich.com/mcp` with the Streamable HTTP transport. The client discovers OAuth automatically from `https://mcp.fullenrich.com/.well-known/oauth-protected-resource`.

On first use, your browser opens the FullEnrich sign-in page. Approve access, then ask the assistant to check your credits to confirm the connection works.

### Clients that only support stdio

Use the open-source [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) bridge (third-party, not maintained by FullEnrich):

```json
{
  "mcpServers": {
    "fullenrich": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.fullenrich.com/mcp"]
    }
  }
}
```

## Tools

| Tool | What it does |
|---|---|
| `get_credits` | Return the workspace's remaining credits |
| `list_industries` | List valid industry codes for filters |
| `list_seniorities` | List valid seniority levels for filters |
| `list_functions_subfunctions` | List valid job function and subfunction codes for filters |
| `search_people` | Preview up to 10 people matching title, company, location, industry and more |
| `search_companies` | Preview up to 10 companies matching name, industry, location or size |
| `search_contact_by_email` | Find contact profiles from up to 100 email addresses (reverse lookup) |
| `enrich_search_contact` | Enrich a contact found via search with verified emails and phones |
| `enrich_bulk` | Enrich a list of known contacts in one asynchronous job |
| `get_enrichment_results` | Get the status and first results of an enrichment job |
| `export_contacts` | Export up to 10,000 contacts matching search filters to CSV or JSON |
| `export_companies` | Export companies matching search filters to CSV or JSON |
| `export_enrichment_results` | Export all results of an enrichment job to CSV or JSON |

**Credits.** Checking credits and search previews are free. Enrichment costs about 1 credit per email found and 10 credits per phone found; credits are refunded when a contact comes back invalid. Exporting search results costs credits (0.25 credit per contact for `export_contacts`). Reverse email lookup uses reverse email credits. See [pricing](https://fullenrich.com/pricing).

The server is designed for a preview, then confirm flow: check credits, preview the results for free, confirm the paid action, then enrich or export.

## Security and data

- **No secrets in your config.** Authentication is OAuth 2.1 with PKCE; tokens are issued to your MCP client after you sign in, and you can revoke access at any time.
- **What is sent.** Search filters, contact identifiers and the contacts you ask to enrich are sent to FullEnrich's hosted service to perform the operation you requested.
- **Where the contact data comes from.** Third-party B2B data providers, queried in a waterfall. FullEnrich processes it on the basis of legitimate interest, as described in its [privacy policy](https://fullenrich.com/privacy-policy).
- **Opt-out.** Anyone listed can object or ask for deletion at [fullenrich.com/optout](https://fullenrich.com/optout) or [support@fullenrich.com](mailto:support@fullenrich.com).
- **Vulnerabilities.** See [SECURITY.md](SECURITY.md). More in the [Trust Center](https://fullenrich.com/trust).

## Troubleshooting

| Problem | Fix |
|---|---|
| Connected, but nothing happens | Ask "Check my FullEnrich credits". If it answers, auth and routing work. |
| Sign-in finished but the client looks stuck | Close the browser tab after the FullEnrich confirmation page. |
| `401 Unauthorized` | Your session expired or was revoked. Reconnect the server in your client to sign in again. |
| Results look thin | Use standard industry and title wording, start broad, then narrow. |

## Also listed on

- [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.FullEnrich/fullenrich) as `io.github.FullEnrich/fullenrich`
- [Claude connectors directory](https://claude.ai/directory/fullenrich-mcp)
- [Glama](https://glama.ai/mcp/connectors/io.github.FullEnrich/fullenrich)
- [MCP Market](https://mcpmarket.com/server/fullenrich)

## Workflows and skills

Guided workflows built on this server (prospecting, CSV enrichment, outreach, meeting prep, org mapping and more) live in [FullEnrich/fullenrich-skills](https://github.com/FullEnrich/fullenrich-skills), which also packages the server as a Claude Code, Cursor and Gemini CLI plugin.

## Links

- [FullEnrich](https://fullenrich.com)
- [API documentation](https://docs.fullenrich.com)
- [Help center](https://help.fullenrich.com)
- [Pricing](https://fullenrich.com/pricing)
- [Trust Center](https://fullenrich.com/trust)
- [Support](mailto:support@fullenrich.com)

## License

The documentation and configuration in this repository are released under the [MIT License](LICENSE).
