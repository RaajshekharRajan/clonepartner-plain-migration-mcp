# Plain migration MCP server (ClonePartner Express)

Move tickets into Plain from Zendesk, Freshdesk, Intercom and 14 more. Free sample first.

This is the hosted MCP server for moving tickets into **Plain** with [ClonePartner Express](https://clonepartner.com/express), a self-serve data migration tool. Add it to Claude, ChatGPT, Cursor or any MCP client, sign in, and ask your assistant to run the migration.

The server is hosted by ClonePartner. There is nothing to install or run on your machine, and no API key.

| | |
|---|---|
| MCP address | `https://plain.clonepartner.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 with PKCE (S256) and dynamic client registration, scope `mcp` |
| Moves in | Tickets |
| Moves from | Zendesk, Freshdesk, Intercom, Help Scout, HubSpot, Salesforce, Front, Gorgias, Zoho Desk, Kustomer, Gladly, Re:amaze, Richpanel, Dixa, eDesk, Trengo, Crisp |
| Pricing | 100 tickets free, then $0.01 a ticket |
| Portal | [plain.clonepartner.com](https://plain.clonepartner.com) |
| Official MCP Registry | `com.clonepartner/plain-migration` |

## How a migration works

1. Add this server to your AI client and sign in to ClonePartner Express.
2. Connect your current platform and your Plain account.
3. Run a free sample. It goes into your real Plain account, so you check it where you will use it.
4. If the sample looks right, move the rest.
5. Re-run before cutover if you need to. Items already paid for are not charged again.

Express only reads from your source. It is hosted in the EU. You can also run the same migration in the browser at the [portal](https://plain.clonepartner.com).

## Add it to your client

**Claude Code**

```bash
claude mcp add --transport http plain-migration https://plain.clonepartner.com/mcp
```

Then run `/mcp` to sign in.

**Claude (web and Desktop).** Open **Customize**, then **Connectors**, then **Add custom connector**. Paste the address and select **Connect**.

**Cursor.** Add this to `~/.cursor/mcp.json`, then select **Authenticate** next to the server:

```json
{
  "mcpServers": {
    "plain-migration": {
      "url": "https://plain.clonepartner.com/mcp"
    }
  }
}
```

**Cline.** Run `cline mcp add plain-migration https://plain.clonepartner.com/mcp --transport streamableHttp --yes`, or add it under **MCP Servers**, then **Remote Servers**, with transport **Streamable HTTP**. See [llms-install.md](llms-install.md).

**Any other client.** Add a remote MCP server with the address above and transport Streamable HTTP. Setup steps for ChatGPT, VS Code, Windsurf, Codex and others are in [clonepartner-express-mcp](https://github.com/RaajshekharRajan/clonepartner-express-mcp/tree/main/clients).

Do not add an `Authorization` header. Your client registers itself and opens a browser window to sign in. If you do not have an account, sign up at [plain.clonepartner.com/signup](https://plain.clonepartner.com/signup).

## Try it

> Move our Zendesk tickets to Plain. Run the free sample first.

## The other ClonePartner Express servers

Express has one server per destination, 15 in all. The full list, with ready-made config files, is in [clonepartner-express-mcp](https://github.com/RaajshekharRajan/clonepartner-express-mcp). Agent skills and a Claude Code plugin are in [clonepartner-express-skills](https://github.com/RaajshekharRajan/clonepartner-express-skills).

## Links

- ClonePartner Express: [clonepartner.com/express](https://clonepartner.com/express)
- FAQ: [plain.clonepartner.com/faq](https://plain.clonepartner.com/faq)
- Support: support@clonepartner.com

## License

[MIT](LICENSE)
