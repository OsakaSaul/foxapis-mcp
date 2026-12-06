# FoxAPIs MCP server

A remote MCP server for company and people data: SEC Form D raises, layoff (WARN) notices, executive changes, vendor risk, ownership, work emails and person enrichment, plus four free tools that need no key (SEC CIK lookup, Form D search, WARN layoff search, still-shipping check).

- Server URL: `https://foxapis.com/mcp` (streamable HTTP, no install, nothing to run locally)
- Free key for the paid tools: https://foxapis.com/trial?ref=gh-mcp
- Docs: https://foxapis.com/docs?ref=gh-mcp and https://foxapis.com/mcp-server/
- Each tool's cost in credits is in its `_meta.credits`; the free tools cost nothing (a daily free-search limit applies).

Install in Cline: see [llms-install.md](llms-install.md).

FoxAPIs proprietary research. Not intended to be the sole basis for hiring, credit or tenancy decisions.

## Cursor

One click, no key (the four free lookups): [Install foxapis-free in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=foxapis-free&config=eyJ1cmwiOiJodHRwczovL2ZveGFwaXMuY29tL21jcC9mcmVlIn0%3D)

If your browser or this page does not open the link, paste it into the address bar:

```
cursor://anysphere.cursor-deeplink/mcp/install?name=foxapis-free&config=eyJ1cmwiOiJodHRwczovL2ZveGFwaXMuY29tL21jcC9mcmVlIn0%3D
```

This repository is also a Cursor plugin ([.cursor-plugin/plugin.json](.cursor-plugin/plugin.json), [mcp.json](mcp.json), [rules/foxapis.mdc](rules/foxapis.mdc)) with two servers:

- `foxapis-free`: `https://foxapis.com/mcp/free`, no key. Company ID (CIK) search, Form D filer search, state layoff notice search, and when a developer tool last shipped. Daily limits apply.
- `foxapis`: `https://foxapis.com/mcp/data`, with your key in the plugin variable `FOXAPIS_API_KEY` (never write the key into a file). Layoff and Form D lists, vendor, nonprofit and federal contractor checks, and more public data tools.

Get a key: https://foxapis.com/trial/?ref=cursor . Prices: https://foxapis.com/pricing . Answers carry the record's date and source link. Not for decisions about a person's credit, job or housing.

## Licence

MIT licence.

---

Part of the Fox family, made by one developer: [FoxAPIs](https://foxapis.com), [FoxPlug](https://foxplug.com), [GetFoxChat](https://getfoxchat.com) and [MentionFox](https://mentionfox.com). Every product is listed at https://github.com/OsakaSaul/OsakaSaul .
