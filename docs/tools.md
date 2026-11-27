# Tools

A snapshot of the server's `tools/list` answer (protocol 2025-06-18). The live server is authoritative:

```bash
curl -s -X POST https://konverter-pro.de/api/v1/mcp \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

| Tool | Title | Kind |
|---|---|---|
| [`upload_statements`](#upload_statements) | Upload bank statements or payment reports | writes |
| [`get_job_status`](#get_job_status) | Job status and checks | read-only |
| [`list_open_questions`](#list_open_questions) | Open account questions | read-only |
| [`answer_questions`](#answer_questions) | Answer account questions | writes |
| [`get_preview`](#get_preview) | Preview file | writes |
| [`get_price_quote`](#get_price_quote) | Price quote | read-only |
| [`create_payment_link`](#create_payment_link) | Payment link | writes |
| [`download_result`](#download_result) | Download the final file | writes |

## upload_statements

**Upload bank statements or payment reports**

Single Orders are for businesses only (§ 14 BGB), no sale to consumers (§ 13 BGB). Consumers use a user account. Before the first upload, show your user the privacy notice: https://konverter-pro.de/de/datenschutz#ki-agenten (English: https://konverter-pro.de/en/datenschutz#ai-agents). Start a conversion job (or add files to one with job_token): German bank statements (PDF, CSV, MT940, camt.053/052 XML, photos) or payment-provider reports (PayPal, SumUp, Stripe, Amazon, Shopify ...) to DATEV (default), Lexware or MT940. Pass each file as content_base64 or a public https url (Konverter Pro's server then fetches it). Returns a job_token for all further tools. Without a KP API key the job is anonymous, a Single Order: a new job needs buyer_is_business and accept_avv (code upload_declaration_required otherwise); free preview, the final files are paid for per payment. It uses no AI unless allow_ai is true (see allow_ai: only after your user's explicit consent), so photos need allow_ai, and scans unless Konverter Pro's own text recognition finds bookings in them. job_token with allow_ai and no files only changes the AI consent. An anonymous job expires 7 days after creation; its files and data are then deleted, usually within one more day. With an API key the job belongs to the customer's account, whose AI settings and retention apply.

Annotations: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: false`, `openWorldHint: true`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `files` | array of object | no | Not needed to change only the AI consent (job_token and allow_ai). Fields: `filename`, `content_base64`, `url`. |
| `job_token` | string | no | Add files to this existing job. |
| `target_format` | `datev` \| `lexware` \| `mt940` | no | Default: `"datev"`. |
| `chart` | `SKR03` \| `SKR04` | no | Chart of accounts of a new anonymous job (default SKR03). Ask the user if unsure. |
| `datev` | object | no | DATEV header data from the user's tax office. Required for DATEV files of anonymous jobs: berater_nummer (4-7 digits) and mandanten_nummer (1-5 digits). Optional fiscal_year_start (YYYY-MM-DD, first day of a month; default 1 January of the first booking's year). Fields: `berater_nummer`, `mandanten_nummer`, `fiscal_year_start`. |
| `client_number` | string | no | API key only: the Mandantennummer of the profile to use. |
| `force_duplicate` | boolean | no | Read a file again that was uploaded before. |
| `allow_ai` | boolean | no | For anonymous jobs (created without an API key): allow Konverter Pro to use AI (Microsoft Azure OpenAI in the EU) for this job: reading photos, scans and PDF pages, including PDFs with text whose layout Konverter Pro's own readers cannot read fully or need to check (the pages are sent as images or text); recovering missing booking details and proposing accounts (booking texts and amounts are sent). Set it to true ONLY after your user has explicitly agreed that Konverter Pro may send the file content to Microsoft Azure OpenAI in the EU for reading and categorisation (privacy notice: https://konverter-pro.de/de/datenschutz#ki-agenten, English: https://konverter-pro.de/en/datenschutz#ai-agents). The content can reveal special categories of personal data, such as health, religion or union membership; the consent covers these too. Without it (default) the files are read only by Konverter Pro's own software on a server it operates in Germany; photos then cannot be read (status ai_consent_required), and scans only if its own text recognition finds bookings in them. The consent is stored with the job (time, purposes, this text's version) and applies to the job's files read after it; false on a later call (with job_token, no file needed) withdraws it for the files read after that call. Not used for jobs created with an API key: the account's AI settings apply. Default: `false`. |
| `buyer_is_business` | boolean | no | Required for a new job without an API key: true only if your user confirmed acting as a business (§ 14 BGB), not as a consumer. |
| `accept_avv` | string | no | Required for a new job without an API key: 2026-11-25, the version of the data processing agreement (AVV, Art. 28 GDPR), only after your user accepted it: https://konverter-pro.de/de/avv (English: https://konverter-pro.de/en/avv). |
| `language` | `de` \| `en` | no | Language of messages (default de). |

## get_job_status

**Job status and checks**

Per file: processing state, KP's checks (pages and bookings read, balance check, all records read), readiness for the target format with blockers, open questions and the next step. Poll every few seconds until every file is read.

Annotations: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `job_token` | string | yes | The job_token returned by upload_statements. |
| `language` | `de` \| `en` | no | Language of messages (default de). |

## list_open_questions

**Open account questions**

Bookings KP could not assign to an account with certainty, grouped like KP's review (by booking type, counterparty or single booking), each with KP's proposal, count, total and examples. Answer them with answer_questions.

Annotations: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `job_token` | string | yes | The job_token returned by upload_statements. |
| `file_id` | string | no | A file_id from get_job_status; optional when the job has one file. |
| `language` | `de` \| `en` | no | Language of messages (default de). |

## answer_questions

**Answer account questions**

Assign an account (4-8 digits, the user's chart) to whole question groups. For a booking type the answer is stored as a rule for later files unless remember=false: within this job for anonymous jobs, for the client profile's future files with an API key. A revenue account on a group with direction expense (money out) is only usual for refunds or credit notes: ask your user before answering, then pass acknowledge_revenue_on_money_out=true. Without it the answer is applied with a warning in the result (code revenue_on_money_out); an answered question cannot be answered again here. With an API key, corrections are made in the review on konverter-pro.de; in a job without an account they are not possible: upload the file with an API key or use an account.

Annotations: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: false`, `openWorldHint: false`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `job_token` | string | yes | The job_token returned by upload_statements. |
| `answers` | array of object | yes | Fields: `question_id`, `account`, `remember`, `acknowledge_revenue_on_money_out`. |
| `language` | `de` \| `en` | no | Language of messages (default de). |

## get_preview

**Preview file**

A preview of the output. In a job without an API key it is free and covers an unpaid file's first 5 pages with bookings or first 125 bookings (all bookings of a smaller file; PDF bookings without a page are left out). Its file name marks it as not for bookkeeping; it serves only to check the result. With an API key it runs the export: the first export of a final file uses up the plan's units. Returns a download link valid for 1 hour, at most until the job ends.

Annotations: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: false`, `openWorldHint: false`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `job_token` | string | yes | The job_token returned by upload_statements. |
| `file_id` | string | no | A file_id from get_job_status; optional when the job has one file. |
| `format` | `datev` \| `lexware` \| `mt940` | no | Output format; default: the job's target_format. |
| `datev` | object | no | DATEV header data from the user's tax office. Required for DATEV files of anonymous jobs: berater_nummer (4-7 digits) and mandanten_nummer (1-5 digits). Optional fiscal_year_start (YYYY-MM-DD, first day of a month; default 1 January of the first booking's year). Fields: `berater_nummer`, `mandanten_nummer`, `fiscal_year_start`. |
| `account_iban` | string | no | MT940 only: IBAN of the statement's account. |
| `opening_balance` | string | no | MT940 only: balance before the first booking, e.g. 1234.56; omit when the statement shows it. |
| `closing_balance` | string | no | MT940 only: balance after the last booking; with opening_balance KP checks a statement without balances for completeness. |
| `language` | `de` \| `en` | no | Language of messages (default de). |

## get_price_quote

**Price quote**

Single Orders are for businesses only (§ 14 BGB), no sale to consumers (§ 13 BGB). Consumers use a user account. The price of the job's ready, unpaid files: units (1 page with bookings, or 25 bookings) x unit price, with a minimum per payment, net plus VAT. With a KP API key the customer's plan pays instead.

Annotations: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `job_token` | string | yes | The job_token returned by upload_statements. |
| `language` | `de` \| `en` | no | Language of messages (default de). |

## create_payment_link

**Payment link**

Single Orders are for businesses only (§ 14 BGB), no sale to consumers (§ 13 BGB). Consumers use a user account. A Stripe payment page for the quoted files (card, invoice with VAT). Show the link to your user; once paid, download_result releases the final files. A new link replaces the previous one.

Annotations: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: false`, `openWorldHint: true`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `job_token` | string | yes | The job_token returned by upload_statements. |
| `language` | `de` \| `en` | no | Language of messages (default de). |

## download_result

**Download the final file**

The final file (DATEV Buchungsstapel, Lexware CSV or MT940) once it is ready and paid (or covered by the API key's plan). Returns download links valid for 1 hour, at most until the job ends, and KP's check report. DATEV needs datev.berater_nummer and datev.mandanten_nummer for anonymous jobs; MT940 needs account_iban.

Annotations: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: false`, `openWorldHint: false`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `job_token` | string | yes | The job_token returned by upload_statements. |
| `file_id` | string | no | A file_id from get_job_status; optional when the job has one file. |
| `format` | `datev` \| `lexware` \| `mt940` | no | Output format; default: the job's target_format. |
| `datev` | object | no | DATEV header data from the user's tax office. Required for DATEV files of anonymous jobs: berater_nummer (4-7 digits) and mandanten_nummer (1-5 digits). Optional fiscal_year_start (YYYY-MM-DD, first day of a month; default 1 January of the first booking's year). Fields: `berater_nummer`, `mandanten_nummer`, `fiscal_year_start`. |
| `account_iban` | string | no | MT940 only: IBAN of the statement's account. |
| `opening_balance` | string | no | MT940 only: balance before the first booking, e.g. 1234.56; omit when the statement shows it. |
| `closing_balance` | string | no | MT940 only: balance after the last booking; with opening_balance KP checks a statement without balances for completeness. |
| `language` | `de` \| `en` | no | Language of messages (default de). |
