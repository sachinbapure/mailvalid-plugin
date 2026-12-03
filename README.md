# MailValid plugin

<img src="logo.png" width="96" alt="MailValid logo">
Email verification for AI agents. Check single addresses or whole lists for syntax, MX records, SMTP mailbox, catch-all, disposable and role-based addresses, so your agent only sends to emails that deliver.

This plugin connects to MailValid's hosted MCP server (`https://mailvalid.io/chatgpt/mcp/`, streamable HTTP) and adds a `verify-emails` skill. It follows the [Agent Plugins](https://agent-plugins.org) format.

## Tools

| Tool | What it does |
|---|---|
| `verify_email` | Verify one address (1 credit; unknown results are free) |
| `submit_bulk_verification` | Queue a list for verification |
| `get_bulk_job` | Status and results of a bulk job |
| `list_bulk_jobs` | Your recent bulk jobs |
| `cancel_bulk_job` | Cancel a job and release reserved credits |
| `preview_email_file` / `verify_email_file` | Verify an attached CSV or text file |
| `download_bulk_results` | Export job results as CSV or JSON |
| `get_credit_balance` | Remaining credits and usage |
| `get_profile` | Your MailValid account |

## Authentication

Sign in with OAuth. After installing, choose **Sign in** on the MailValid server and log in to your MailValid account (or create one free, 100 credits, no card). No API key to copy and nothing secret in these files.

## Pricing

Free to start with 100 credits. Pay-as-you-go packs from $19 for 5,000 checks, credits never expire. Details: https://mailvalid.io/pricing

## Support

sachin@mailvalid.io · https://mailvalid.io/docs

## Install

- **Rakazo:** Integrations → + → From GitHub → `https://github.com/sachinbapure/mailvalid-plugin`
- **Gemini CLI:** `gemini extensions install https://github.com/sachinbapure/mailvalid-plugin`, then `/mcp auth mailvalid` to sign in
- **Cursor, Codex and other Agent Plugins apps:** add this repo as a plugin source
- **Cline:** see [llms-install.md](llms-install.md) (remote server `https://mailvalid.io/mcp/` with your `X-API-Key`)
- **Any MCP client:** add the remote server `https://mailvalid.io/chatgpt/mcp/` (OAuth sign-in), or `https://mailvalid.io/mcp/` with an `X-API-Key` header
