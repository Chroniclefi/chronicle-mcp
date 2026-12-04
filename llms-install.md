# Installing Chronicle for an AI agent

Chronicle is a remote MCP server. There is nothing to clone, build or run locally.

1. Add this server to the MCP settings file:

```json
{
  "mcpServers": {
    "chronicle": {
      "type": "streamableHttp",
      "url": "https://connect.chronicle.fi/mcp"
    }
  }
}
```

2. The first tool call opens a Chronicle sign-in in the browser (OAuth). The user signs in or creates a free account at https://connect.chronicle.fi; no API key is pasted into the config.

3. Test it by calling `search_products` with `{"query": "notion"}`, then `get_pricing` for the product it returns.

Tools: search_products, get_pricing, compare_products, find_alternatives, category_overview, price_history, ai_model_price.
