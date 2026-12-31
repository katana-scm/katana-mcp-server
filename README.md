<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://katanamrp.com/wp-content/uploads/2024/02/katana-logo-white.svg">
    <img src="https://katanamrp.com/wp-content/uploads/2024/02/katana-logo3.svg" alt="Katana" width="280">
  </picture>
</p>

# Katana MCP server

The official MCP server for [Katana](https://katanamrp.com), the cloud inventory platform. Connect your AI assistant to your live Katana account to check stock, look up orders, and create or update records from a chat.

**Server URL:** `https://mcp.katanamrp.com`

Katana hosts the server, so there's nothing to install or run. This repository holds the setup instructions and client configuration, not the server's source code.

## Things to try

- "What's due to ship in the next 7 days, and do we have the stock?"
- "Which materials haven't moved in 90 days, and how much cash is tied up in them?"
- "Based on my open sales orders and current stock, what should I make this week and in what order?"
- "Here's a customer's order email. Draft the sales order and read the line items back to me before you create it."

## Before you start

- **Plan:** You need an active Katana account on a plan that includes MCP. Not sure if yours does? Ask [support@katanamrp.com](mailto:support@katanamrp.com).
- **Permission:** Your Katana user needs the [Access to MCP](https://support.katanamrp.com/en/articles/15921679-mcp-access-permission) permission. Account owners have it by default and can turn it on for others.
- **Sign-in:** Use your normal Katana login. **You never need to give this server an API key.**

## Connect

| Client | How to connect |
| --- | --- |
| Claude, including Claude Code | Add [Katana Cloud Inventory](https://claude.com/marketplace/plugins/katana-cloud-inventory) from the Claude Marketplace. [Full guide](https://support.katanamrp.com/en/articles/15518371-how-to-connect-katana-to-claude-mcp) |
| ChatGPT | Add the server URL as a custom plugin. [Full guide](https://support.katanamrp.com/en/articles/15531856-how-to-connect-katana-to-chatgpt) |
| Grok Build (formerly Cursor) | Add [Katana Cloud Inventory](https://cursor.com/marketplace/cursor/katana-cloud-inventory) from the marketplace. |
| Grok | Add [Katana Cloud Inventory](https://grok.com/marketplace/plugins/cursor/katana-cloud-inventory) from the Grok Marketplace _(listing pending)_ |
| Antigravity | Follow the [full guide](https://support.katanamrp.com/en/articles/16734171-how-to-connect-katana-to-antigravity-gemini). |

### Other clients

The server uses Streamable HTTP and OAuth. Many clients accept a configuration like this one, though the exact format varies:

```json
{
  "mcpServers": {
    "katana-cloud-inventory": {
      "type": "http",
      "url": "https://mcp.katanamrp.com"
    }
  }
}
```

## Tools

| Tool | What it does | Changes data |
| --- | --- | --- |
| `api-read` | Reads records from your Katana account | No |
| `api-write` | Creates, updates and deletes records in your Katana account | **Yes** |
| `analytics-query` | Answers questions that span many records, such as totals and trends | No |
| `analytics-tables` | Describes the data available to `analytics-query` | No |
| `get-guide` | Explains how Katana concepts work | No |
| `search-help-center` | Searches Katana's help center | No |
| `list-endpoints`, `search-endpoints`, `get-endpoint` | Look up Katana API endpoints | No |
| `report-feedback` | Sends feedback about the MCP server to Katana | No |

Some tools may not be available on every account.

## Security and your data

- **Your permissions still apply.** The assistant can't see anything your Katana user can't.
- **Writes affect your live account.** Ask the assistant to show you a change before you approve it, then check the result in Katana.
- **Your data goes to the AI provider you chose**, under their terms. Katana sends the data your assistant asks for.
- **Katana records how the server is used.** This can include a short note from your assistant about what you're trying to do, and feedback it sends when something doesn't work.
- **Check the URL.** The official server is `https://mcp.katanamrp.com`.

See Katana's [Terms of Service](https://katanamrp.com/service-terms/) and [Privacy Policy](https://katanamrp.com/privacy-policy/).

### Remove access

Disconnect Katana in your AI client. To stop someone from reconnecting, uncheck **Access to MCP** on their Katana user.

## Support and feedback

- **Need help?** Email [support@katanamrp.com](mailto:support@katanamrp.com).
- **Something missing, broken or confusing? Got an idea?** Ask your assistant to "send this feedback to Katana". It goes to the Katana team, but you won't get a reply, so email us if you need an answer.
- **Found a security issue?** Email [support@katanamrp.com](mailto:support@katanamrp.com). Please don't report it through your assistant.

Please don't post account or business data on GitHub.

## License and trademarks

The contents of this repository are licensed under the [Apache License 2.0](LICENSE), except for the Katana name and logos.

The Katana name and logos, including `assets/logo.png`, are trademarks of Katana Technologies OÜ. They are not licensed under the Apache License and may not be used without permission, except to refer to Katana or to identify this official plugin in its unmodified form.

The license doesn't cover the Katana app or the hosted MCP server. By using the Katana MCP server, you agree to Katana's [Terms of Service](https://katanamrp.com/service-terms/).
