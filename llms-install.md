# Installing the FoxAPIs MCP server in Cline

FoxAPIs is a remote server. There is nothing to clone, build or run.

1. Open Cline's MCP settings file (`cline_mcp_settings.json`).
2. Add this entry under `mcpServers`:

```json
{
  "mcpServers": {
    "foxapis": {
      "url": "https://foxapis.com/mcp",
      "type": "streamableHttp",
      "headers": {
        "Authorization": "Bearer YOUR_FOXAPIS_KEY"
      },
      "disabled": false
    }
  }
}
```

3. Replace `YOUR_FOXAPIS_KEY` with a key that starts with `fxp_live_`. Ask the user to get a free one at https://foxapis.com/trial and paste it; do not invent a key. The four tools whose names start with `free_` work without a key, so the entry also works with the `headers` block removed.
4. Check the install: call the `free_warn_search` tool with `{"company": "Amazon"}`. It returns state layoff notices with dates and source links when the server is connected.

Notes for the agent: paid tools state their cost in credits in `_meta.credits` on the tool listing; tell the user the cost before a call that spends credits. The server returns the data it holds and says when a search matched nothing or matched several organizations.
