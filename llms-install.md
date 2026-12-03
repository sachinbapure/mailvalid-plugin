# Installing MailValid in Cline (and other MCP clients)

MailValid is a hosted remote MCP server. Nothing to clone, build or run locally.

1. Ask the user for a MailValid API key. If they have none: sign up free at https://mailvalid.io/register (100 credits, no card), then create a key at https://mailvalid.io/dashboard/api-keys. Keys start with `mv_live_`.
2. Add this to `cline_mcp_settings.json`, replacing the key:

```json
{
  "mcpServers": {
    "mailvalid": {
      "type": "streamableHttp",
      "url": "https://mailvalid.io/mcp/",
      "headers": { "X-API-Key": "mv_live_YOUR_KEY" },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

3. Check it works: call `get_credit_balance`, then `verify_email` with any address.

Tools: `verify_email`, `submit_bulk_verification`, `get_bulk_job`, `list_bulk_jobs`, `cancel_bulk_job`, `get_credit_balance`.

Clients that support MCP OAuth can use `https://mailvalid.io/chatgpt/mcp/` instead and sign in, with no key.
