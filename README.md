# MailValid plugin

Email verification for AI agents. Check single addresses or whole lists for syntax, MX records, SMTP mailbox, catch-all, disposable and role-based addresses, so your agent only sends to emails that deliver.

This plugin connects to MailValid's hosted MCP server (`https://mailvalid.io/mcp/`, streamable HTTP) and adds a `verify-emails` skill. It follows the [Agent Plugins](https://agent-plugins.org) format.

## Tools

| Tool | What it does |
|---|---|
| `verify_email` | Verify one address (1 credit; unknown results are free) |
| `submit_bulk_verification` | Queue a list for verification |
| `get_bulk_job` | Status and results of a bulk job |
| `list_bulk_jobs` | Your recent bulk jobs |
| `cancel_bulk_job` | Cancel a job and release reserved credits |
| `get_credit_balance` | Remaining credits and usage |

## Authentication

The server uses an API key in the `X-API-Key` header.

1. Sign up free at https://mailvalid.io/register (100 credits, no card).
2. Create a key at https://mailvalid.io/dashboard/api-keys.
3. In your agent app, edit the installed MailValid MCP server, open **Advanced**, and set header name `X-API-Key` with your key as the value.

Never put your key in these plugin files.

## Pricing

Free to start with 100 credits. Pay-as-you-go packs from $19 for 5,000 checks, credits never expire. Details: https://mailvalid.io/pricing

## Support

sachin@mailvalid.io · https://mailvalid.io/docs
