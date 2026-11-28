<p align="center">
  <img src="assets/logo.png" alt="Aarven" width="120">
</p>

<h1 align="center">Aarven MCP Server</h1>

<p align="center">
  <b>Swiss accounting for AI assistants</b> – balance sheet, income statement, Swiss VAT, draft bookings,
  receipts and bank reconciliation for Swiss SMEs and fiduciaries.<br>
  <a href="https://aarven.ch">aarven.ch</a> ·
  <a href="https://aarven.ch/mcp-server">Documentation</a> ·
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=ch.aarven/aarven">Official MCP Registry</a>
</p>

<p align="center">
  <a href="https://glama.ai/mcp/connectors/ch.aarven/aarven"><img src="https://glama.ai/mcp/connectors/ch.aarven/aarven/badges/score.svg" alt="Aarven MCP connector"></a>
</p>

---

[Aarven](https://aarven.ch) is a Swiss double-entry accounting system (CHF, Swiss SME chart of accounts,
VAT/MWST with effective method or net tax rate / Saldosteuersatz) for small businesses, founders and
fiduciary offices (Treuhänder). Its **hosted MCP server** lets Claude, ChatGPT, Cursor, VS Code, Gemini
and other MCP clients work directly with your books.

| | |
|---|---|
| **Endpoint** | `https://aarven.ch/mcp` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.1 (dynamic client registration and client ID metadata documents) – you sign in with your Aarven account |
| **Registry name** | `ch.aarven/aarven` |
| **Hosting** | Hosted by Aarven, nothing to install or run locally |
| **Account** | Free Aarven account: [aarven.ch/Account/Register](https://aarven.ch/Account/Register) |

> This repository contains configuration files, client plugins and documentation for connecting to the
> hosted Aarven MCP server. It does not contain the Aarven application itself.

## Connect

### Claude (claude.ai, Desktop, Mobile)
Aarven is listed in the Claude connector directory: **Settings → Connectors → Browse connectors → Aarven**.
Alternatively add a custom connector with the URL `https://aarven.ch/mcp`.

### Claude Code
```bash
claude mcp add --transport http aarven https://aarven.ch/mcp
```
Then run `/mcp`, choose *aarven* and *Authenticate*. A ready-made plugin is in [`claude-plugin/`](claude-plugin).

### ChatGPT / Codex
In the ChatGPT desktop app: **Plugins → create plugin** with the MCP URL `https://aarven.ch/mcp`
(or developer mode on chatgpt.com). The plugin manifest is in [`openai-plugin/`](openai-plugin).

### Cursor
`~/.cursor/mcp.json` – see [`examples/cursor.json`](examples/cursor.json):
```json
{ "mcpServers": { "aarven": { "url": "https://aarven.ch/mcp" } } }
```

### VS Code (GitHub Copilot)
`.vscode/mcp.json` – see [`examples/vscode.json`](examples/vscode.json):
```json
{ "servers": { "aarven": { "type": "http", "url": "https://aarven.ch/mcp" } } }
```

### Gemini CLI
Extension in [`gemini-cli-extension/`](gemini-cli-extension), or in `~/.gemini/settings.json`:
```json
{ "mcpServers": { "aarven": { "httpUrl": "https://aarven.ch/mcp" } } }
```

### Other clients
Any MCP client with Streamable HTTP and OAuth support works with `https://aarven.ch/mcp`.
For automation without a chat client there is also a [REST API](https://aarven.ch/Api),
a [Zapier app](https://zapier.com/apps/aarven/integrations) and an
[n8n community node](https://www.npmjs.com/package/n8n-nodes-aarven).

## What you can ask

- *"What is our bank balance today?"*
- *"Show me the balance sheet as of 30 September 2026."*
- *"How did revenue and profit develop per month this year?"*
- *"Prepare the VAT return for the third quarter and explain the amount due."*
- *"Check my books for this year. What is missing?"*
- *"Book this receipt: office supplies CHF 64.80 incl. 8.1 % VAT, paid in cash."*
- *"Here is the bank statement for October – reconcile it."*
- *"Create an invoice for 10 hours consulting at CHF 120 for Muster AG."*
- *"What deadlines are coming up?"*

## Tools

**Reports and analysis** (read-only)

| Tool | Purpose |
|---|---|
| `get_balance_sheet` | Balance sheet as of any date |
| `get_income_statement` | Income statement for any period |
| `get_balances` | Account balances over time (months, quarters, fiscal years) |
| `get_account_journal` | Transactions of one account |
| `get_vat_return` | Swiss VAT return, effective method |
| `get_saldosteuersatz_return` | Swiss VAT return, net tax rate method |
| `get_accounting_check` | Checks for a period: open drafts, missing receipts, unbooked bank items, VAT accounts |
| `get_year_review` | Full year-end review with all check points |
| `get_deadlines` | VAT returns, withholding tax, shareholders' meeting, tax return |

**Books and master data** (read-only)

| Tool | Purpose |
|---|---|
| `list_companies` | Companies of the connection (one company or all clients of a fiduciary) |
| `get_company` | Company data, VAT status and the company's own bookkeeping habits |
| `get_accounts` | Chart of accounts |
| `get_tax_codes` | VAT codes |
| `list_bookings` / `get_booking` | Bookings and their lines |
| `search_receipts` | Full-text search in the receipt archive |
| `get_bank_reconciliation` | Imported bank movements and their matching status |
| `get_setup_options` | Options for setting up a new company |

**Writing** (only with the corresponding permission, see below)

| Tool | Purpose |
|---|---|
| `propose_booking` | Create a booking as a **draft** |
| `get_receipt_upload_link` | One-time link to attach a receipt file to a draft |
| `create_invoice` | Customer invoice with Swiss QR payment slip (booked as draft) |
| `import_bank_statement` | Import the movements of a bank statement |
| `propose_bank_booking` | Book a bank movement as a draft, linked to the movement |
| `release_booking` | Post a draft definitively – only when the user asks for it |
| `setup_company` | Set up a new, empty company (chart of accounts, VAT) |
| `set_prior_year_figures` | Record prior-year figures from the previous system |
| `open_fiscal_year` / `close_fiscal_year` | Open the next fiscal year / year-end closing |

## Security and privacy

- **You decide the access.** When connecting you choose the company and whether the assistant may
  only read, or also create and post bookings. Which tools are available also depends on your role in
  the company (e.g. a "Kontierer" can only create drafts).
- **Drafts first.** Bookings and invoices are created as drafts; a draft is posted only when you ask for it.
- **No money movement.** Aarven makes no payments or transfers and has no tool to delete posted bookings.
- **Revocable.** Every connection can be revoked at any time in Aarven under *Settings → API access*.
- Data is processed by Aarven (itstep GmbH, Switzerland). See the [privacy policy](https://aarven.ch/Privacy)
  and [terms](https://aarven.ch/AGB). Your AI assistant's provider processes the conversation under its own terms.

Aarven does not replace professional tax or legal advice.

## Support

- Documentation: [aarven.ch/mcp-server](https://aarven.ch/mcp-server)
- E-mail: [info@aarven.ch](mailto:info@aarven.ch)
- Issues with the configuration files in this repository: GitHub issues

---

### Deutsch

Aarven ist die KI-Buchhaltung für die Schweiz. Der MCP-Server `https://aarven.ch/mcp` verbindet Claude,
ChatGPT & Co. mit Ihrer Buchhaltung: Bilanz, Erfolgsrechnung, MWST-Abrechnung, Buchungsentwürfe,
Belege und Bankabgleich – Anmeldung per OAuth mit Ihrem Aarven-Konto. Anleitung:
[aarven.ch/mcp-server](https://aarven.ch/mcp-server).

Aarven® is a registered trademark of itstep GmbH, Wädenswil, Switzerland.
