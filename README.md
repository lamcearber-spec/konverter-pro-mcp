<p align="center"><img src="assets/logo.png" width="96" alt="Konverter Pro logo"></p>

# Konverter Pro MCP server

Konverter Pro converts German bank statements and payment-provider reports into bookkeeping import files: **DATEV Buchungsstapel (EXTF)**, **Lexware CSV** or **MT940**. This repository describes its hosted MCP server and holds ready-made client configurations. It contains no source code; the service runs at [konverter-pro.de](https://konverter-pro.de).

- **Inputs:** bank statements as PDF (most German banks), CSV, Excel, MT940, camt.053 / camt.052 XML or photos; reports from PayPal, SumUp, Stripe, Amazon, Shopify, Revolut and others.
- **Checks:** for each file, how many pages and bookings were read and, where the statement shows balances, whether they reconcile. The checks reduce errors; they don't replace a review by you or your tax adviser.
- **Accounts:** bookings that can't be assigned with certainty come back as questions with a proposed SKR03 or SKR04 account, and you decide.

## Connection

| | |
|---|---|
| URL | `https://konverter-pro.de/api/v1/mcp` |
| Transport | Streamable HTTP (JSON-RPC, stateless), protocol 2025-06-18 |
| Sign-in | None for Single Orders. Optional: `Authorization: Bearer kp_live_...` with a Konverter Pro API key |
| Official MCP Registry | [`de.konverter-pro/konverter-pro`](https://registry.modelcontextprotocol.io/v0/servers?search=konverter-pro) |
| Server description | [`/.well-known/mcp.json`](https://konverter-pro.de/.well-known/mcp.json), [`llms.txt`](https://konverter-pro.de/llms.txt) |

## Install

**Claude (claude.ai, Desktop):** Settings → Connectors → Add custom connector, URL `https://konverter-pro.de/api/v1/mcp`.

**Claude Code:**

```bash
claude mcp add --transport http konverter-pro https://konverter-pro.de/api/v1/mcp
```

or as a plugin from this repository:

```text
/plugin marketplace add lamcearber-spec/konverter-pro-mcp
/plugin install konverter-pro@konverter-pro
```

**Cursor:** [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=konverter-pro&config=eyJ1cmwiOiJodHRwczovL2tvbnZlcnRlci1wcm8uZGUvYXBpL3YxL21jcCJ9), or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "konverter-pro": {
      "url": "https://konverter-pro.de/api/v1/mcp"
    }
  }
}
```

**VS Code:** `.vscode/mcp.json`:

```json
{
  "servers": {
    "konverter-pro": {
      "type": "http",
      "url": "https://konverter-pro.de/api/v1/mcp"
    }
  }
}
```

**With an API key** (Einstellungen → API & KI-Agenten on konverter-pro.de), add the header, for example in Claude Code:

```bash
claude mcp add --transport http konverter-pro https://konverter-pro.de/api/v1/mcp \
  --header "Authorization: Bearer kp_live_..."
```

## How a job runs

1. `upload_statements`: files as base64 or a public https link; returns a `job_token`.
2. `get_job_status`: poll until every file is read; shows the checks and what is still missing.
3. `list_open_questions` and `answer_questions`: assign accounts to the bookings KP wasn't sure about.
4. `get_preview`: a free preview of the result (Single Orders).
5. `get_price_quote`, then `create_payment_link`: a Stripe page that you open and pay yourself.
6. `download_result`: the final DATEV, Lexware or MT940 file and the check report.

All eight tools with their parameters: [docs/tools.md](docs/tools.md).

## Access and price

- **Single Orders (no API key, no sign-up) are for businesses only** (§ 14 BGB). Consumers use a user account. The first upload of a new job carries `buyer_is_business: true` and `accept_avv` with the current version of the [data processing agreement](https://konverter-pro.de/en/avv); the version is named in the tool description and in `llms.txt`.
- A free preview covers the first 5 pages with bookings or the first 125 bookings. The final files cost EUR 0.05 per unit (one page with bookings, or 25 bookings of a CSV-type file), at least EUR 1.00 per payment, plus VAT. Payment is by card on a Stripe page; Stripe issues the invoice. Current prices: [llms.txt](https://konverter-pro.de/llms.txt).
- **With an API key**, the account's plan, client profiles, remembered rules and AI settings apply, and no payment link is needed.

## Data and AI

- Single Orders use **no AI** unless the client passes `allow_ai: true`, which it may do only after you agreed that the file content is sent to Microsoft Azure OpenAI in the EU for reading and categorisation. Without it, files are read only by Konverter Pro's own software on a server in Germany; photos then can't be read.
- An anonymous job expires 7 days after it was created; its files and data are then deleted, usually within one more day.
- [Privacy policy](https://konverter-pro.de/en/datenschutz#ai-agents) · [Terms (AGB)](https://konverter-pro.de/en/agb) · [Data processing agreement](https://konverter-pro.de/en/avv) · [Imprint](https://konverter-pro.de/de/impressum)

## Support

Email [support@konverter-pro.de](mailto:support@konverter-pro.de) (German or English). Issues in this repository are welcome for configuration or listing problems; please don't post statements, files or account details in them.

## Auf Deutsch

Konverter Pro wandelt Kontoauszüge (PDF, CSV, MT940, camt.053) und Berichte von PayPal, Stripe, SumUp oder Shopify in geprüfte DATEV-, Lexware- oder MT940-Dateien um. Der MCP-Server läuft unter `https://konverter-pro.de/api/v1/mcp`. Einzelaufträge ohne Konto sind nur für Unternehmen, mit kostenloser Vorschau und Bezahlung pro Auftrag. Mit einem API-Schlüssel gilt der Tarif Ihres Kontos. Fragen an [support@konverter-pro.de](mailto:support@konverter-pro.de).

## About this repository

It holds the configuration and documentation files: `server.json` (the MCP Registry entry), `mcp.json` with `.cursor-plugin/` (Cursor plugin), `.mcp.json` with `.claude-plugin/` (Claude Code plugin) and the logo. The files in this repository are under the [MIT license](LICENSE). The Konverter Pro service itself is proprietary and governed by its [terms](https://konverter-pro.de/en/agb).

Konverter Pro is a product of RADOM UG (haftungsbeschränkt), Frankfurt am Main, Germany.
