# Chronicle MCP

Verified software and AI model prices inside your AI assistant.

Chronicle keeps a dated record of what software costs: every plan, every AI model's API rate, read from the vendor's official pricing page and re-checked on a schedule. This MCP server lets Claude, ChatGPT, Cursor and any other MCP client look those prices up while you work.

- **Remote server:** `https://connect.chronicle.fi/mcp` (Streamable HTTP, OAuth sign-in)
- **Official MCP Registry:** `fi.chronicle/connect`
- **Website:** [chronicle.fi](https://chronicle.fi) · [connect.chronicle.fi](https://connect.chronicle.fi)

## Tools

| Tool | What it does |
|---|---|
| `search_products` | Find software products by name or need |
| `get_pricing` | Current plans and prices for a product, with the date they were checked |
| `compare_products` | Side-by-side plan and price comparison |
| `find_alternatives` | Cheaper or similar products in the same category |
| `category_overview` | Price ranges across a software category |
| `price_history` | How a product's prices changed over time |
| `ai_model_price` | API price per million tokens for an AI model (input, output, cache) |

All tools are read-only.

## Connect

### Claude
Settings → Connectors → search **Chronicle** in the directory, or add a custom connector with the URL `https://connect.chronicle.fi/mcp`.

### Gemini CLI
```bash
gemini extensions install https://github.com/Chroniclefi/chronicle-mcp
```

### Cursor, Windsurf, VS Code and other clients
```json
{
  "mcpServers": {
    "chronicle": {
      "url": "https://connect.chronicle.fi/mcp"
    }
  }
}
```

### Claude Code
Install the plugin (MCP server + a pricing skill):
```
/plugin marketplace add Chroniclefi/chronicle-mcp
/plugin install chronicle@chronicle
```
Or add only the MCP server:
```bash
claude mcp add --transport http chronicle https://connect.chronicle.fi/mcp
```

On first use you sign in with your email; there is no API key to copy.

## Example questions

- "What does Slack cost for a team of 25, billed yearly?"
- "Compare Notion and Confluence pricing."
- "Cheapest alternatives to Zoom with a free plan?"
- "How has Figma's price changed this year?"
- "Price per million tokens for Claude Sonnet vs GPT?"

## Plans

A free plan includes a daily number of lookups. Paid plans with higher limits are listed at [connect.chronicle.fi](https://connect.chronicle.fi).

## Data

Prices come from vendors' official pricing pages and show the date they were last checked. Always confirm on the vendor's site before buying. The price data itself is not published in this repository.

## Support

Open an issue here, or write to super@deal.mail.chronicle.fi.
