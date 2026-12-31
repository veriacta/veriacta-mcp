# VeriActa: EU and national law for AI assistants

<!--
  Generated from the VeriActa MCP server's tool table and published with each
  release of its registry listing. Changes made here are overwritten.
-->

Official EU and national law for AI assistants: cited provisions as in force on any date.

VeriActa is an MCP server and legislation API that gives AI assistants and AI agents the official text of EU law and the law of 23 European countries. Connect it to Claude, ChatGPT or any AI assistant that supports MCP connectors, ask a tax or legal question, and the answer quotes the provisions in force on the date you mean, in full, with citation and link to the official source.

Sources: EU law from EUR-Lex, Polish law from the Dziennik Ustaw (ISAP), Spanish law from the BOE, German federal law from Gesetze im Internet, Danish law from Retsinformation, Dutch law from wetten.overheid.nl, Irish law from the Law Reform Commission's Revised Acts, Finnish law from Finlex, French law from Légifrance, Swedish law from Riksdagen's open data, Italian law from Normattiva, Czech law from e-Sbírka, Estonian law from Riigi Teataja, Slovak law from Slov-Lex, Luxembourg law from Legilux, Lithuanian law from the Register of Legal Acts (TAR), United Kingdom law from legislation.gov.uk, Swiss law from Fedlex, Norwegian law from Lovdata, Austrian law from RIS, Romanian law from the Portal Legislativ, Icelandic law from Althingi's Lagasafn, Flemish law from the Vlaamse Codex and Portuguese tax law from the Portal das Finanças. Ask about today or a past date: a date not covered is flagged, never guessed. Compare puts an EU article next to the national provisions that carry it. Judgments of the CJEU and of the courts of 16 countries come linked to the provisions they apply.

For Poland it also finds PKD activity and PKWiU product codes, reads official guidance (ZUS, Ministry of Finance, eureka tax rulings), and checks companies: VAT status, white-list accounts, KRS entry and representatives. Companies in 24 more countries too.

Nine read-only tools, with the country as a parameter. Developers get the same law from the REST API (`/v1/law`). Sign in with OAuth or an API key; a new account gets 200 free credits. VeriActa gives legal information from official sources, not legal advice.

## Countries

- **Poland** (`PL`): law, case law, classifications (PKD, PKWiU, KSEF, JPK_V7), official guidance, tax forms, payment codes and due dates, company registers, local and regional tax rates (NIERUCHOMOSCI, ROLNY, LESNY) and national figures of the year, obligations under the statutes
- **Spain** (`ES`): law, case law, classifications (CNAE, VERIFACTU, SII, FACTURAE, TICKETBAI), official guidance, tax forms, payment codes and due dates, company registers, local and regional tax rates (IRPF, ITP, AJD, ISD, IP, IS, IVA, IBI, IVTM, ICIO, IAE) and national figures of the year
- **European Union** (`EU`): law, case law, classifications (NACE), official guidance, tax forms, payment codes and due dates, company registers, VAT rates of every member state and national figures of the year
- **Germany** (`DE`): law, case law, classifications (WZ), official guidance, tax forms, payment codes and due dates, company registers, local and regional tax rates (GrESt, KiSt, GewSt, GrSt) and national figures of the year
- **Denmark** (`DK`): law, case law, classifications (DB), official guidance, tax forms, payment codes and due dates, company registers, local and regional tax rates (KOMMUNESKAT, GRUNDSKYLD) and national figures of the year
- **Netherlands** (`NL`): law, case law, classifications (SBI), official guidance, tax forms, payment codes and due dates, company registers, local and regional tax rates (OZB, WATERSCHAP, OPCENTEN) and national figures of the year
- **Ireland** (`IE`): law, classifications (NACE), official guidance, tax forms, payment codes and due dates, company registers, local and regional tax rates (LPT) and national figures of the year
- **Finland** (`FI`): law, case law, classifications (TOL), official guidance, tax forms, payment codes and due dates, company registers, local and regional tax rates (KUNNALLISVERO, KIINTEISTOVERO) and national figures of the year
- **France** (`FR`): law, case law, classifications (NAF), official guidance, tax forms, payment codes and due dates, company registers, local and regional tax rates (TFPB, TFPNB, THRS, TEOM, CFE, DMTO) and national figures of the year
- **Sweden** (`SE`): law, case law, classifications (SNI), official guidance, tax forms, payment codes and due dates, company registers, local and regional tax rates (KOMMUNALSKATT) and national figures of the year
- **Italy** (`IT`): law, case law, classifications (ATECO, FATTURAPA), official guidance, tax forms, payment codes and due dates, company registers, local and regional tax rates (IRPEF, IMU) and national figures of the year
- **Czechia** (`CZ`): law, case law, classifications (CZ-NACE), official guidance, tax forms, payment codes and due dates, company registers, local and regional tax rates (DAN_Z_NEMOVITOSTI) and national figures of the year
- **Estonia** (`EE`): law, classifications (EMTAK), official guidance, tax forms, payment codes and due dates, company registers, local and regional tax rates (MAAMAKS) and national figures of the year
- **Slovakia** (`SK`): law, case law, classifications (NACE), official guidance, tax forms, payment codes and due dates, company registers, national figures of the year
- **Luxembourg** (`LU`): law, case law, classifications (NACE), tax forms, payment codes and due dates, company registers, local and regional tax rates (ICC, IMPOT_FONCIER) and national figures of the year
- **Lithuania** (`LT`): law, classifications (NACE), official guidance, tax forms, payment codes and due dates, company registers, local and regional tax rates (ZEMES_MOKESTIS) and national figures of the year
- **United Kingdom** (`GB`): law, case law, classifications (SIC), official guidance, tax forms, payment codes and due dates, company registers, local and regional tax rates (COUNCIL_TAX, RATES_NI, INCOME_TAX) and national figures of the year
- **Switzerland** (`CH`): law, classifications (NOGA), official guidance, tax forms, payment codes and due dates, company registers, local and regional tax rates (STEUERFUSS) and national figures of the year
- **Norway** (`NO`): law, case law, classifications (SN), official guidance, tax forms, payment codes and due dates, company registers, local and regional tax rates (EIENDOMSSKATT) and national figures of the year
- **Austria** (`AT`): law, classifications (ÖNACE), official guidance, tax forms, payment codes and due dates, company registers, local and regional tax rates (WBF, DZ) and national figures of the year
- **Romania** (`RO`): law, case law, classifications (NACE), tax forms, payment codes and due dates, company registers, national figures of the year
- **Hungary** (`HU`): no law yet, classifications (NACE), tax forms, payment codes and due dates, company registers, national figures of the year
- **Bulgaria** (`BG`): no law yet, classifications (NACE), tax forms, payment codes and due dates, company registers, national figures of the year
- **Iceland** (`IS`): law, case law, classifications (ÍSAT), tax forms, payment codes and due dates, company registers, national figures of the year
- **Belgium** (`BE`): Flemish law and a few federal acts, classifications (NACE), tax forms, payment codes and due dates, company registers, national figures of the year
- **Portugal** (`PT`): tax codes, classifications (NACE), tax forms, payment codes and due dates, company registers, national figures of the year

There is nothing to install or run on your machine. The server is hosted at `https://veriacta.ai/mcp`, and this repository
holds its listing in the MCP Registry.

## Connect

- **Endpoint:** `https://veriacta.ai/mcp`
- **Transport:** streamable HTTP
- **Sign-in:** OAuth 2.1 with dynamic client registration, or an API key sent as a bearer token

You need a VeriActa account (200 free credits at sign-up): https://veriacta.ai/account

### Claude

VeriActa is a plugin in Claude's directory: the skill plus this server, in one install, for Claude chat, Cowork and
Claude Code. Add it from
https://claude.ai/directory/connectors/veriacta, then sign in or create an account and allow Claude. There is no key to copy.

### Claude Code

A plugin added to your claude.ai account loads in Claude Code by itself when you sign in with that account. Or install
it from this repository:

```
/plugin marketplace add veriacta/veriacta-mcp
/plugin install veriacta@veriacta
```

### ChatGPT and other assistants with connectors

Add a custom connector (or custom MCP server) with the address `https://veriacta.ai/mcp`. The assistant opens a VeriActa page
where you sign in or create an account and allow the app. There is no key to copy, and you can disconnect the app
on your account page.

### VS Code and GitHub Copilot

Add it to `.vscode/mcp.json`:

```json
{
  "servers": {
    "veriacta": {
      "type": "http",
      "url": "https://veriacta.ai/mcp"
    }
  }
}
```

Start the server and VS Code opens a browser to sign in. The tools are then available to Copilot Chat in agent mode.

### Cursor

Add it to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "veriacta": {
      "url": "https://veriacta.ai/mcp"
    }
  }
}
```

### Gemini CLI

This repository is also a Gemini CLI extension:

```bash
gemini extensions install https://github.com/veriacta/veriacta-mcp
```

The CLI opens a browser to sign in on the first call.

### Google Antigravity

This repository is also an Antigravity plugin: the skill plus this server, in one install.

```bash
agy plugin install https://github.com/veriacta/veriacta-mcp
```

Antigravity opens a browser to sign in when the server first connects. Or add the server alone to
`~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "veriacta": {
      "serverUrl": "https://veriacta.ai/mcp"
    }
  }
}
```

### Hosts without OAuth

Create an API key at https://veriacta.ai/account and add it in the host's own settings as an `Authorization: Bearer` header
(or `X-API-Key`). Keep the key in an environment variable, not in a file you commit.

### The skill alone

In any host that reads Agent Skills:

```bash
npx skills add veriacta/veriacta-mcp --skill veriacta
```

## Ask it

- What is the VAT exemption limit for small businesses in Poland this year, and which article sets it?
- Which PKD code covers software consulting?
- Is the company with NIP 774-000-14-54 an active VAT payer today, and is this bank account on the white list?
- How do I fill in field K_47 of JPK_V7?
- Compare the general VAT rate in Poland and Spain, with the articles.

## Tools (9)

Every tool only reads: none creates, changes or deletes anything. Every tool takes the country as `jurisdiction`.

- **`jurisdictions`** [read-only]: The countries that are live and what each offers: law, classifications, official guidance, tax forms and due dates, company registers, local and regional tax rates, case law, obligations. With a country, its notes on how to ask.
- **`law_lookup`** [read-only]: Provisions of a country's law in force on a date, in full, with their official citation and source.
- **`classification_lookup`** [read-only]: A country's official activity or product classification: what a code includes and excludes, the codes closest to a description, how a code moves between versions.
- **`guidance_lookup`** [read-only]: Passages from an authority's official guides, handbooks and rulings.
- **`tax_filing_lookup`** [read-only, reads live registers]: A country's tax forms and payment codes and the due dates of a period, from the tax agency's own lists and calendar, with the public holidays that move them.
- **`company_lookup`** [read-only, reads live registers]: A company in a country's public registers on a given day: tax status, register entry and who may represent it, and whether a bank account is registered for it, as far as the country's registers give it (see `jurisdictions`).
- **`tax_rates_lookup`** [read-only]: Local and regional tax rates by place and year: what a region or a municipality sets on income, property, property transfers, business profits, wages, inheritance and wealth, with brackets, reduced rates and their conditions; and, with tax FIGURES, the national figures of a year, each with its period: interest rates, minimum wage, social security, exempt allowances, price indexes. Where the country has it (see `jurisdictions`).
- **`case_law_lookup`** [read-only]: Court judgments that interpret or apply the law, linked to the provisions they concern: case number, date, keywords, operative part and a link to the official text; read gives the grounds by paragraph.
- **`obligations_lookup`** [read-only]: What statutes require of businesses and people: who must do what, by when and how often, each obligation with the words of the provision in force, its citation, the penalties and exceptions that name it, and the day its words change when that is known.

The server also offers a guide (`veriacta://guide`), a guide per country and prompts for the common workflows. Every result carries
its text and the same body as structured content, under a published output schema.

## Where your data goes

Your assistant sends data to one VeriActa endpoint, and to no other service:

- **`https://veriacta.ai/mcp`**, the MCP server this plugin connects. It receives every tool call and its arguments: the
  country, the question or search text, an act name, a classification code, a company identifier.

To answer a call VeriActa reads its own copy of the official legislation; `company_lookup` asks the public company
registers (Poland: the VAT white list, the court register, REGON; the Netherlands: KVK's open data; Denmark: the
published annual reports; the EU's VIES) about the identifier you gave. The text of a
question is sent to AI model providers to search and rank the law. VeriActa does not use your questions to train
models and does not sell data.

What is kept, for how long, and your rights:

- Privacy policy: https://veriacta.ai/privacy
- Terms of service: https://veriacta.ai/terms
- Contact: https://veriacta.ai/contact

VeriActa gives legal information from official sources. It is not legal advice.
