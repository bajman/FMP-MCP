# FMP-MCP

An MCP server (stdio) that exposes [Financial Modeling Prep](https://financialmodelingprep.com/) market data as tools: symbol search, company profile, quotes, historical prices, technical indicators, analyst estimates, news, earnings calendar, TTM ratios and key metrics, DCF valuation and dividends.

## Setup

1. Install dependencies: `npm ci`
2. Copy `.env.example` to `.env` and set `FMP_API_KEY` to your own key, or export it in your shell. The server exits at startup if the variable is missing. Never commit a real key.
3. Run the server: `node server.mjs`

## Client configuration

```json
{
  "mcpServers": {
    "fmp": {
      "command": "node",
      "args": ["/path/to/FMP-MCP/server.mjs"],
      "env": { "FMP_API_KEY": "<your key>" }
    }
  }
}
```

## Files

- `server.mjs`: the maintained server (MCP SDK `McpServer`, zod-typed inputs, trimmed responses).
- `index.js`, `server.js`: earlier prototypes, kept for reference.
