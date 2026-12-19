# Passvela MCP

Compare AI subscriptions in ChatGPT, Claude or Cursor. Ask about monthly prices, check plan restrictions and find guides in English, Russian, Hindi, Simplified Chinese or Traditional Chinese.

[Setup guide](https://passvela.com/en/mcp) · [Official MCP Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.Passvela%2Fpassvela-mcp/versions/latest) · [Passvela catalog](https://passvela.com/en/catalog)

## Connect

Use `https://passvela.com/mcp` as a remote **Streamable HTTP** server. No Passvela account or API key is required. To open the instructions in a browser, use the [setup guide](https://passvela.com/en/mcp), not the server URL.

For Cursor, add this configuration to `.cursor/mcp.json`. If you already have servers configured, merge the `passvela` entry into `mcpServers`.

```json
{
  "mcpServers": {
    "passvela": { "url": "https://passvela.com/mcp" }
  }
}
```

## Try it

- Use Passvela to compare ChatGPT Plus and Claude Pro for one month. Which restrictions should I check before paying?
- Find two Passvela guides on Codex and link to them.

## Read-only tools

| Tool | Purpose |
| --- | --- |
| `search_plans` | Find subscriptions by name, vendor or feature. |
| `compare_plans` | Compare two to four listings. |
| `get_plan_details` | Check term prices, features, restrictions and related guides. |
| `search_guides` | Find articles by topic and language. |
| `get_purchase_link` | Get a product page or a provider link without creating an order. |

Prices are Passvela catalog listings, not live vendor quotes. Check availability and eligibility on the linked page. The tools cannot access customer records, place orders or make payments. Do not send passwords, payment details or session tokens.

This repository contains the workflow that publishes the hosted server’s metadata to the official MCP Registry. It does not contain the server implementation.
