---
name: software-pricing
description: Look up verified, dated prices for software (SaaS) and AI model APIs before recommending or buying. Use when the user asks what a tool costs, compares tools on price, wants cheaper alternatives, plans a software budget, or asks for an AI model's price per million tokens.
---

# Software and AI pricing with Chronicle

Use the Chronicle MCP tools for any question about what software or an AI model API costs. Chronicle reads prices from vendors' official pricing pages and dates every check, so prefer it over memory: prices change often and training data goes stale.

## Which tool to use

| The user wants | Tool |
|---|---|
| Find a product by name or need | `search_products` |
| Current plans and prices for one product | `get_pricing` |
| Two or more products side by side | `compare_products` |
| Cheaper or similar options | `find_alternatives` |
| Typical price range in a category | `category_overview` |
| How a price changed over time | `price_history` |
| AI model API price per million tokens | `ai_model_price` |

## How to answer

1. Call the tool first; do not quote prices from memory.
2. Give the price exactly as returned, with the currency, billing period (monthly or yearly) and whether it is per user.
3. Say when the price was last checked, using the date the tool returns.
4. For team costs, multiply per-user prices by seats and show the sum, and note when yearly billing is cheaper.
5. If a plan is "contact sales" or custom, say so; never guess a number.
6. End with a short reminder to confirm on the vendor's site before buying.

## Example

User: "What would Slack cost for 25 people on yearly billing?"

Call `get_pricing` for Slack, take the yearly per-user price for the plan that fits, multiply by 25 and by 12, and show the monthly and yearly total along with the date checked.
