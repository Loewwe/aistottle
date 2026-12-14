# aistottle

Checked calculations and fact-checks for Claude and other AI apps.

aistottle is a remote MCP server. It runs each calculation twice in a sandbox and
reports whether the runs matched, applies verified rule libraries for taxes, payroll,
accounting and card fees (US, Kazakhstan, Russia, Uzbekistan, Kyrgyzstan, Tajikistan),
checks claims against sources with quotes and links, and keeps checked results across chats.

## Connect

Server URL: https://aistottle.com/mcp (Streamable HTTP, sign-in with OAuth)

- Claude: Settings → Connectors → add aistottle from the directory, or add a custom
  connector with the URL above.
- Claude Code: `claude mcp add --transport http aistottle https://aistottle.com/mcp`
- Other MCP clients: add the URL above as a remote HTTP server.

## Plans

Free plan: 50 computations and 50 searches a month, no card needed.
Details: https://aistottle.com/pricing

## Links

- Website: https://aistottle.com
- Docs: https://aistottle.com/docs
- Support: https://aistottle.com/contacts
- Privacy: https://aistottle.com/privacy?lang=en

aistottle is a hosted service; this repository holds only its public description.
© Goodauto LLC
