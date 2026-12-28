# Stape MCP Server

This project implements an **MCP (Model Context Protocol) server** for the **Stape** platform.

## Table of Contents

- [API Documentation](#api-documentation)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [EU Endpoint Support](#eu-endpoint-support)
- [Available tools](#available-tools)
- [Troubleshooting](#troubleshooting)
- [Useful resources](#useful-resources)

## API Documentation

The server wraps the Stape REST API. Full endpoint reference:
- Global: https://api.app.stape.io/api/doc
- EU: https://api.app.eu.stape.io/api/doc

## Prerequisites
- A Stape account
- Node.js (v20 or higher), only if you connect through `mcp-remote`

## Installation

The Stape MCP Server is a remote MCP endpoint over Streamable HTTP. Use the URL of the region your Stape account is in:

| Your account            | Server URL                    |
| ----------------------- | ----------------------------- |
| Global (`app.stape.io`) | `https://mcp.stape.io/mcp`    |
| EU (`app.eu.stape.io`)  | `https://mcp.eu.stape.io/mcp` |

The configs below use the Global URL. For an EU account, replace it with the EU one and change nothing else. If you set up an EU account before the EU server existed, see [EU Endpoint Support](#eu-endpoint-support).

There are two ways to connect:

- **Sign in with your Stape account.** Add the URL, and the client opens the Stape login page in your browser. You need no key.
- **API key.** Create a key in your Stape account ([learn how](https://stape.io/helpdesk/documentation/api-keys)) and use it instead of `${your_stape_api_key}` below.

| Client                                                            | Sign in | API key |
| ----------------------------------------------------------------- | ------- | ------- |
| [Claude](#claude) (claude.ai, Desktop)                            | Yes     | Yes     |
| [Claude Code](#claude-code)                                       | Yes     | Yes     |
| [VS Code](#vs-code), [GitHub Copilot](#github-copilot) in VS Code | Yes     | Yes     |
| [ChatGPT](#chatgpt)                                               | Yes     | No      |
| [Antigravity](#antigravity)                                       | Yes     | Yes     |
| [Cursor](#cursor)                                                 | No      | Yes     |
| [Copilot CLI](#copilot-cli)                                       | No      | Yes     |
| [Lovable](#lovable)                                               | No      | Yes     |

Sign-in needs a client that supports [Client ID Metadata Documents](https://modelcontextprotocol.io/specification/latest/basic/authorization/client-registration). The Stape login server does not support dynamic client registration, so clients that rely on it use an API key.

A signed-in connection can do what an API key can, except create or delete API keys.

### Claude

<details>
<summary>⬇️ Click to expand ⬇️</summary>

A custom connector works on claude.ai and in Claude Desktop.

**Sign in**

1. Open **Connectors**, select **Add**, then **Add custom connector**. On Team and Enterprise plans, an Owner adds it under **Organization settings → Connectors**.
2. Enter `https://mcp.stape.io/mcp` and select **Continue**.
3. Keep the sign-in settings Claude suggests. If it asks for an OAuth client, choose **Claude's OAuth client (CIMD)**. Select **Add**.
4. Select **Connect** and sign in with your Stape account. On Team and Enterprise plans, each member does this and works in their own Stape account.

**API key**

In step 3, choose **API key** instead, paste your Stape API key and set **Send as** to **Authorization (no prefix)**. On Team and Enterprise plans, every member then uses the key the Owner entered: everyone in the organization acts as that one Stape account, including its write and delete tools, so only do this when that's intended.

If you don't see the **API key** option, connect Claude Desktop through [`mcp-remote`](https://github.com/geelen/mcp-remote#readme), which needs [Node.js](#prerequisites). Add this to your `claude_desktop_config.json` (Settings → Developer → Edit Config) and restart Claude:

```json
{
  "mcpServers": {
    "stape-mcp-server": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.stape.io/mcp",
        "--header",
        "Authorization: ${your_stape_api_key}"
      ]
    }
  }
}
```

EU accounts: use `https://mcp.eu.stape.io/mcp` as the URL.

</details>

### Claude Code

<details>
<summary>⬇️ Click to expand ⬇️</summary>

**Sign in**

```bash
claude mcp add --transport http stape-mcp-server https://mcp.stape.io/mcp
```

```bash
claude mcp login stape-mcp-server
```

The second command opens the Stape login page. You can also sign in from `/mcp` inside Claude Code.

**API key**

```bash
claude mcp add --transport http stape-mcp-server https://mcp.stape.io/mcp \
  --header "Authorization: ${your_stape_api_key}"
```

`claude mcp add` adds the server to the current project only. Add `--scope user` to use it in every project, or `--scope project` to write it to the project's `.mcp.json` (with an API key, avoid that one if the file is committed, since it holds your key). Run `claude mcp list` or `/mcp` inside Claude Code to confirm it connected.

EU accounts: use `https://mcp.eu.stape.io/mcp` as the URL.

</details>

### VS Code

<details>
<summary>⬇️ Click to expand ⬇️</summary>

**Sign in**

Add this to `.vscode/mcp.json` (this workspace) or to the file **MCP: Open User Configuration** opens (every workspace). VS Code asks you to sign in when the server starts:

```json
{
  "servers": {
    "stape-mcp-server": {
      "type": "http",
      "url": "https://mcp.stape.io/mcp"
    }
  }
}
```

**API key**

VS Code asks for the API key the first time the server starts and stores it, so the key never lands in the file:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "stape-api-key",
      "description": "Stape API key",
      "password": true
    }
  ],
  "servers": {
    "stape-mcp-server": {
      "type": "http",
      "url": "https://mcp.stape.io/mcp",
      "headers": {
        "Authorization": "${input:stape-api-key}"
      }
    }
  }
}
```

EU accounts: use `https://mcp.eu.stape.io/mcp` as the URL.

</details>

### GitHub Copilot

<details>
<summary>⬇️ Click to expand ⬇️</summary>

GitHub Copilot Chat in VS Code uses VS Code's own MCP client, so it reads the same `.vscode/mcp.json` file. See [VS Code](#vs-code) above. No separate configuration is needed.

</details>

### ChatGPT

<details>
<summary>⬇️ Click to expand ⬇️</summary>

**Sign in**

1. Go to [chatgpt.com/plugins](https://chatgpt.com/plugins), select **+**, then **Add custom MCP server**.
2. Enter a name, and `https://mcp.stape.io/mcp` as the **Server URL**.
3. Choose **OAuth** as the authentication.
4. Review the warning, select **I understand and want to continue**, then **Create as a plugin**.
5. Install the plugin and sign in with your Stape account.

ChatGPT can't send an API key to a custom MCP server. See [OpenAI's docs](https://developers.openai.com/api/docs/guides/custom-mcp-server) for more.

EU accounts: use `https://mcp.eu.stape.io/mcp` as the URL.

</details>

### Antigravity

<details>
<summary>⬇️ Click to expand ⬇️</summary>

Add the server to `~/.gemini/config/mcp_config.json`, which the Antigravity editor and CLI share.

**Sign in**

```json
{
  "mcpServers": {
    "stape-mcp-server": {
      "serverUrl": "https://mcp.stape.io/mcp"
    }
  }
}
```

In the editor, open **Plugins → Installed**, select **Authenticate** next to the server, sign in, then copy the code from the browser and paste it into **Enter authorization code**. In the CLI, run `/mcp`, select the server and choose **Authenticate**.

**API key**

```json
{
  "mcpServers": {
    "stape-mcp-server": {
      "serverUrl": "https://mcp.stape.io/mcp",
      "headers": {
        "Authorization": "${your_stape_api_key}"
      }
    }
  }
}
```

EU accounts: use `https://mcp.eu.stape.io/mcp` as the URL.

</details>

### Cursor

<details>
<summary>⬇️ Click to expand ⬇️</summary>

Cursor can't sign in to the Stape MCP Server yet, because it [doesn't support Client ID Metadata Documents](https://forum.cursor.com/t/mcp-oauth-cimd-support-plans-and-timelines/148096). Use an API key.

Add this to `.cursor/mcp.json` (this project) or `~/.cursor/mcp.json` (every project):

```json
{
  "mcpServers": {
    "stape-mcp-server": {
      "url": "https://mcp.stape.io/mcp",
      "headers": {
        "Authorization": "${your_stape_api_key}"
      }
    }
  }
}
```

To keep the key out of the file, set `"Authorization": "${env:STAPE_API_KEY}"` and export `STAPE_API_KEY` in your shell profile. Manage the server from **Customize** in Cursor's sidebar.

EU accounts: use `https://mcp.eu.stape.io/mcp` as the URL.

</details>

### Copilot CLI

<details>
<summary>⬇️ Click to expand ⬇️</summary>

Copilot CLI can't sign in to the Stape MCP Server yet. Use an API key:

```bash
copilot mcp add --transport http stape-mcp-server https://mcp.stape.io/mcp \
  --header "Authorization: ${your_stape_api_key}"
```

This writes the server entry into `~/.copilot/mcp-config.json`, and it's available right away. Run `copilot mcp get stape-mcp-server` to confirm it connected. Inside an interactive session, `/mcp add` does the same through a form. See [GitHub's docs](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers#using-the-copilot-mcp-add-subcommand) for more.

EU accounts: use `https://mcp.eu.stape.io/mcp` as the URL.

</details>

### Lovable

<details>
<summary>⬇️ Click to expand ⬇️</summary>

Use an API key:

1. In Lovable, go to **Connectors**, select **+** in the top right, then choose **MCP server**.
2. Set **Server name** to `Stape` and **Server URL** to `https://mcp.stape.io/mcp`.
3. Under authentication, choose **Bearer token or API key** (not the default OAuth) and paste your Stape API key.
4. Select **Add server**.

The connection is personal (teammates add their own) and works in the project chat and Chats, not in your published app. See [Lovable's docs](https://docs.lovable.dev/integrations/custom-mcp) for more.

EU accounts: use `https://mcp.eu.stape.io/mcp` as the URL.

</details>

### Other MCP clients

<details>
<summary>⬇️ Click to expand ⬇️</summary>

**Sign in**

Point the client at `https://mcp.stape.io/mcp` with no headers. If it supports remote HTTP MCP servers and Client ID Metadata Documents, it opens the Stape login page.

**API key**

If the client supports custom headers, send an `Authorization` header with your Stape API key, as in the [Cursor](#cursor) config. Otherwise, use [`mcp-remote`](https://github.com/geelen/mcp-remote#readme), a bridge from local clients to remote MCP servers that needs [Node.js](#prerequisites):

```json
{
  "mcpServers": {
    "stape-mcp-server": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.stape.io/mcp",
        "--header",
        "Authorization: ${your_stape_api_key}"
      ]
    }
  }
}
```

EU accounts: use `https://mcp.eu.stape.io/mcp` as the URL.

</details>

## EU Endpoint Support

EU accounts have their own server, `https://mcp.eu.stape.io/mcp`. It always works with the EU region, for sign-in and for API keys.

> **Deprecated:** the `X-Stape-Region: EU` header and the `?region=eu` parameter on `mcp.stape.io`. They still work with an API key, but not with sign-in. To switch, change the URL to `https://mcp.eu.stape.io/mcp` and remove the header or the parameter. Your API key stays the same.

An EU API key sent to `mcp.stape.io` without them is rejected with `401 Unauthorized`.

## Available tools

Each tool takes an `action` parameter selecting the operation (`list`, `get`, `create`, `update`, `delete`, …). Some destructive actions, such as deletes, additionally require `confirm: true`.

Tools that would mix reads with writes are split into a `_read` tool (safe,
read-only actions) and a `_write` tool (actions that create, change, charge or
delete), so a client can allow the reads without also allowing the writes.
Two write tools still include an action that may only check or compute
something: `stape_container_domains_write` (`validate`) and
`stape_container_lifecycle` (`generate_custom_loader`).
On `https://mcp.stape.io/mcp`, every tool has a `title` and sets all four MCP
annotation hints: `readOnlyHint`, `destructiveHint` (`true` for any write that
isn't purely additive), `idempotentHint`, and `openWorldHint` (`true` only for
tools whose call makes Stape read public web content or act in one of your
other accounts: Stape Score scans and their results, the Setup Wizard,
container connections, and log export; billing, including Paddle payments,
goes through your Stape account and stays `false`). The retired
`mcp.stape.ai` host is different: from 2026-12-01 its tools only return a
notice to move to `mcp.stape.io`, and are all marked read-only.

| Area | Tools |
| --- | --- |
| Containers | `stape_container_read`, `stape_container_write`, `stape_container_lifecycle`, `stape_container_domains_read`, `stape_container_domains_write`, `stape_container_schedules_read`, `stape_container_schedules_write`, `stape_container_power_ups_read`, `stape_container_power_ups_write`, `stape_container_proxy_files_read`, `stape_container_proxy_files_write`, `stape_container_connections_read`, `stape_container_connections_write`, `stape_container_resources_read`, `stape_container_resources_write` |
| Setup Wizard | `stape_setup_wizard_read`, `stape_setup_wizard_write` — run the guided setup of a new sGTM container one step at a time (website scan, business type, platform, destinations and tracking IDs, tagging server URL, consent banner, DNS verification, platform app). Both modes of the app: automatic (the user signs in with Google once in the Stape app, from the link the mode step gives; the tools then create or pick the web and server GTM containers and Stape imports the tags into them, unpublished) and manual (the GTM container templates are downloaded in the Stape app, from the link the template step gives) |
| Monitoring & logs | `stape_container_monitoring_read`, `stape_container_monitoring_write`, `stape_container_monitoring_logs`, `stape_container_logs_read`, `stape_container_logs_write`, `stape_container_analytics_read`, `stape_container_analytics_write`, `stape_container_statistics` |
| Billing | `stape_billing_read`, `stape_billing_write`, `stape_consolidated_invoicing_read`, `stape_consolidated_invoicing_write`, `stape_invoices`, `stape_payment_links_read`, `stape_payment_links_write`, `stape_subscriptions`, `stape_container_subscription_read`, `stape_container_subscription_write`, `stape_container_paddle_read`, `stape_container_paddle_write` |
| Account & access | `stape_account_read`, `stape_account_write`, `stape_users_read`, `stape_users_write`, `stape_user_api_keys_read`, `stape_user_api_keys_write`, `stape_company_read`, `stape_company_write`, `stape_share_access_read`, `stape_share_access_write` |
| Partners | `stape_partner_read`, `stape_partner_write`, `stape_partner_payouts_read`, `stape_partner_payouts_write` |
| Stape Score | `stape_score_report_read`, `stape_score_report_write` — scan a website's tracking setup with Stape Score (create a scan, fetch results) |
| Reference data | `stape_container_resource`, `stape_domains_resource`, `stape_gateway_resource`, `stape_logs_resource`, `stape_monitoring_resource`, `stape_billing_resource`, `stape_partner_resource`, `stape_products`, `stape_calculator` |

## Troubleshooting

**MCP Server Name Length Limit**

Some MCP clients (like Cursor AI) have a 60-character limit for the combined MCP server name + tool name length. If you use a longer server name in your configuration (e.g., `stape-mcp-server-your-additional-long-name`), some tools may be filtered out.

To avoid this issue:
- Use shorter server names in your MCP configuration (e.g., `stape-mcp-server`)

**Clearing MCP Cache**

[mcp-remote](https://github.com/geelen/mcp-remote#readme) stores all the credential information inside `~/.mcp-auth` (or wherever your `MCP_REMOTE_CONFIG_DIR` points to). If you're having persistent issues, clear it and restart your MCP client:

```
rm -rf ~/.mcp-auth
```

## Useful resources

- [Step-by-step guide: Stape MCP Server configuration](https://stape.io/blog/stape-mcp-server-configuration)
