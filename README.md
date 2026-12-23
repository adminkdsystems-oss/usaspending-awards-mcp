# USAspending Federal Contracts & Award Intelligence (MCP)

Search official public U.S. federal contract awards from USAspending.gov into clean, non-PII JSON for GovCon sales teams, market analysts, and AI agents (MCP-ready).

## Key Use Cases
- **GovCon Business Development:** Track recent federal contract awards by keyword, agency, and award amount.
- **Competitor Intelligence:** Monitor which prime contractors are winning awards in your NAICS/keyword space.
- **AI Procurement Agents:** Let Claude, Cursor, or custom agents query live federal spending data.

## Connect via Apify MCP Server (Claude Desktop / Cursor / AI Agents)
Add this Actor to your MCP client using Apify's hosted MCP endpoint:

```json
{
  "mcpServers": {
    "apify-usaspending-awards": {
      "url": "https://mcp.apify.com/?actors=kdsystems/usaspending-awards-mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

## Sample JSON Output
```json
{
  "awardId": "CONT_AWD_80GSFC24C0001",
  "recipientName": "ACME AEROSPACE CORP",
  "awardAmountUsd": 2450000,
  "awardingAgency": "National Aeronautics and Space Administration",
  "startDate": "2026-01-15",
  "description": "Cloud infrastructure and data engineering support",
  "source": "usaspending.gov",
  "fetchedAt": "2026-12-16T15:00:00.000Z"
}
```

## Pricing & Free Trial
- **Pay-Per-Event:** `$0.45` per 1,000 contract awards returned (`$0.00045` per award).
- **Free Trial:** Up to 25 awards per run on Apify's free plan.
