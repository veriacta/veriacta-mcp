---
name: veriacta
description: "Answer questions about the law of European countries and of the EU (today Poland, Spain, Germany, Denmark, the Netherlands, Ireland, Finland, France, Sweden, Italy, Czechia, Estonia, Slovakia, Luxembourg, Lithuania, the United Kingdom, Switzerland, Norway, Austria, Romania, Iceland, Belgium, Portugal and EU law) from the official text in force on a date, quoted and cited: tax, VAT, accounting, labour, social insurance, company law. For Hungary and Bulgaria, whose law is not held yet: company check, activity codes, due dates and yearly figures. Also classify a business activity or a product or service (Poland: PKD, PKWiU), read official tax and social insurance guides, and check a company in the public registers. Use when an answer rests on a provision, a rate, a threshold, a deadline or a register entry. Works through the VeriActa MCP tools."
when_to_use: "Triggers on requests like \"what is the VAT rate for…\", \"what does art. 113 of the VAT act say\", \"jaki jest limit zwolnienia z VAT\", \"ile wynosi składka ZUS\", \"jaki kod PKD dla…\", \"symbol PKWiU dla…\", \"sprawdź kontrahenta po NIP\", \"is this company an active VAT payer\", \"jak wypełnić JPK_V7\", \"cuál es el tipo general del IVA\", \"what does Article 98 of the VAT Directive allow\", \"was regelt § 12 Abs. 2 UStG\", or \"compare the VAT small-business limit in Poland and Spain\"."
---

Use VeriActa's MCP tools (the `veriacta` MCP server) to answer from the law as published: official legislation
and public registers of European countries, read from their government sources. The tools only read. Every
answered call spends credits from the user's VeriActa account, and each result reports what it cost.

## One-time setup

Check whether the connection already exists: VeriActa's tools (`law_lookup`, `jurisdictions` and the others) on a
server named after VeriActa, such as `mcp__veriacta__law_lookup` in Claude Code or the server `veriacta_veriacta`
that the Antigravity plugin adds. If they are there, skip this section.

If they are not, connect the MCP server at `https://veriacta.ai/mcp`. There are two ways in, and the first is better:

**Sign in through the browser (preferred).** VeriActa runs a standard OAuth 2.1 authorization server with dynamic
client registration, so an OAuth-capable MCP host needs nothing but the URL. Add it as a remote MCP server and the
host opens a browser to sign in or create a free account. Nothing to copy, and the connection can be removed on
the account page.

```bash
your-mcp-host mcp add --transport http veriacta https://veriacta.ai/mcp
```

**An API key.** For a host without OAuth: the user creates a key at https://veriacta.ai/account and sets it in
the environment as `VERIACTA_API_KEY`; the host sends it as `Authorization: Bearer <key>` (or in `X-API-Key`).
Never ask the user to paste a key into the conversation, and never write one into a file you commit.
Steps for each assistant: https://veriacta.ai/connect

## Countries

Every tool takes the country as `jurisdiction` (an ISO code). There is one set of tools however many countries
are live; what is particular to a country comes from `jurisdictions`.

- **PL** Poland: law, classifications PKD and PKWiU and KSEF and JPK_V7, official guidance, tax forms, payment codes and due dates, company registers (nip, krs, regon, kw), local and regional tax rates (NIERUCHOMOSCI, ROLNY, LESNY) and national figures of the year, obligations under the statutes. Ask in Polish, in the words of the statute; name the act in `act` (for example "ustawa o VAT"); `action` resolve identifies an act by its name or Dz.U. reference, act gives its data, consolidated text, amending acts and outline.
- **ES** Spain: law, classifications CNAE and VERIFACTU and SII and FACTURAE and TICKETBAI, official guidance, tax forms, payment codes and due dates, company registers (vat, name), local and regional tax rates (IRPF, ITP, AJD, ISD, IP, IS, IVA, IBI, IVTM, ICIO, IAE) and national figures of the year. Ask in Spanish, in the words of the law; name the act in `act` (LIVA, LIRPF, "Ley 35/2006", "Código Civil" or CC, LEC); `action` search, then provision with the `path` it returned, or provision with the article as cited ("artículo 1124").
- **EU** European Union: law, classifications NACE, official guidance, tax forms, payment codes and due dates, company registers (vat, eori, lei, register, name), VAT rates of every member state and national figures of the year. Ask in English, in the words of the act; name the act in `act` ("VAT Directive", "2006/112/EC", CELEX "32006L0112", "GDPR"); `action` search, then provision with the `path` it returned; `action` compare with `compare_with` for the national provisions that carry it.
- **DE** Germany: law, classifications WZ, official guidance, tax forms, payment codes and due dates, company registers (vat, register, name), local and regional tax rates (GrESt, KiSt, GewSt, GrSt) and national figures of the year. Ask in German, in the words of the statute; name the act in `act` by its abbreviation (UStG, EStG, AO, HGB, BGB), a Land's act with its Land ("BayBO", "Bauordnung Sachsen"); `path` as German citations write it ("§ 12 Abs. 2 Nr. 1"); `action` search, then provision with the `path` it returned.
- **DK** Denmark: law, classifications DB, official guidance, tax forms, payment codes and due dates, company registers (cvr, vat), local and regional tax rates (KOMMUNESKAT, GRUNDSKYLD) and national figures of the year. Ask in Danish, in the words of the statute; name the act in `act` by its popular title (momsloven, ligningsloven, selskabsloven) or abbreviation (ML, LL, SEL, ÅRL); `path` as Danish citations write it ("§ 48, stk. 1, nr. 2", "§ 6, stk. 1, 3. pkt.", "bilag 1, nr. 8"); `action` search, then provision with the `path` it returned; read `amendments` for acts not consolidated yet.
- **NL** Netherlands: law, classifications SBI, official guidance, tax forms, payment codes and due dates, company registers (vat, kvk), local and regional tax rates (OZB, WATERSCHAP, OPCENTEN) and national figures of the year. Ask in Dutch, in the words of the statute; name the act in `act` by its citeertitel or abbreviation (Wet OB 1968, AWR, Wet IB 2001, Wet LB 1964, Boek 2 BW); `path` as Dutch citations write it ("artikel 9, tweede lid, onderdeel a", "art. 9 lid 2 sub a", "2:394 lid 1 BW", "tweede volzin"); `action` search, then provision with the `path` it returned; read `amendments` for changes enacted for a later day.
- **IE** Ireland: law, classifications NACE, official guidance, tax forms, payment codes and due dates, company registers (register, vat), local and regional tax rates (LPT) and national figures of the year. Ask in English, in the words of the statute; name the act in `act` by its short title or abbreviation (VATCA 2010, CA 2014, OWTA 1997, NMWA 2000, DPA 2018), or a statutory instrument by its number; `path` as Irish citations write it ("section 46(1)(a)", "s. 46(1)(ca)", "paragraph 12 of Schedule 3"); `action` search, then provision with the `path` it returned; read `amendments` for changes not in the Revised Act yet.
- **FI** Finland: law, classifications TOL, official guidance, tax forms, payment codes and due dates, company registers (register, vat), local and regional tax rates (KUNNALLISVERO, KIINTEISTOVERO) and national figures of the year. Ask in Finnish, in the words of the statute; name the act in `act` by its name or abbreviation (AVL, TVL, EVL, VML, OYL, KPL, TSL) or number (1501/1993); `path` as Finnish citations write it ("85 §:n 1 momentin 1 kohta", "85 a §", "13 luvun 2 §", "1 momentin toinen virke"); `action` search, then provision with the `path` it returned; read `pending_versions` for wordings still to come and `amendments` for acts not consolidated yet.
- **FR** France: law, classifications NAF, official guidance, tax forms, payment codes and due dates, company registers (register, vat), local and regional tax rates (TFPB, TFPNB, THRS, TEOM, CFE, DMTO) and national figures of the year. Ask in French, in the words of the code; name the text in `act` by its abbreviation (CGI, CIBS, LPF, C. trav., C. com., CSS, CMF, C. civ., CGCT) or name; `path` as French citations write it ("article 278", "article L. 1234-5", "article 293 B, I bis, B, 1°", "deuxième alinéa de l'article 1240"); `action` search, then provision with the `path` it returned; read `notes` for the NOTA that says how a change applies, and `pending_versions` for wordings still to come.
- **SE** Sweden: law, classifications SNI, official guidance, tax forms, payment codes and due dates, company registers (register, vat), local and regional tax rates (KOMMUNALSKATT) and national figures of the year. Ask in Swedish, in the words of the statute; name the act in `act` by its name or short name (ML, SFL, IL, SAL, BFL, ÅRL, ABL, LAS, MFL) or SFS number (2023:200); `path` as Swedish citations write it ("9 kap. 19 §", "9:19", "9 kap. 19 § andra stycket", "9 kap. 3 § första stycket 1", "första meningen"); `action` search, then provision with the `path` it returned; read `pending_versions` for wordings still to come, `notes` for a § renumbered, and `amendments` for acts the text does not carry yet.
- **IT** Italy: law, classifications ATECO and FATTURAPA, official guidance, tax forms, payment codes and due dates, company registers (vat, register, name), local and regional tax rates (IRPEF, IMU) and national figures of the year. Ask in Italian, in the words of the act; name the act in `act` by its number ("DPR 633/1972", "D.Lgs. 81/2015", "L. 212/2000") or name ("TUIR", "codice civile", "testo unico IVA", "Statuto del contribuente"); `path` as Italian citations write it ("art. 10, comma 1, n. 27-quinquies)", "art. 164, comma 1, lettera b)", "art. 16, primo comma", "art. 2423-bis c.c."); `action` search, then provision with the `path` it returned; read `pending_versions` for wordings still to come, the PROVISION_REPEALED warning for an article's successor from 2027-01-01, and `notes` for the AGGIORNAMENTO notes.
- **CZ** Czechia: law, classifications CZ-NACE, official guidance, tax forms, payment codes and due dates, company registers (register, vat), local and regional tax rates (DAN_Z_NEMOVITOSTI) and national figures of the year. Ask in Czech, in the words of the act; name the act in `act` by its number ("235/2004 Sb.", "zákon č. 262/2006 Sb."), name ("zákoník práce", "občanský zákoník") or short name (ZDPH, ZDP, DŘ, ZÚ, ZOK, NOZ, ZP, InsZ, AZ); `path` as Czech citations write it ("§ 47 odst. 1 písm. b)", "§ 6 odst. 3 písm. b) bod 2", "§ 47a", "příloha č. 3", "věta první"); `action` search, then provision with the `path` it returned; read `pending_versions` for wordings still to come and `source_version` for the amending act.
- **EE** Estonia: law, classifications EMTAK, official guidance, tax forms, payment codes and due dates, company registers (register, vat), local and regional tax rates (MAAMAKS) and national figures of the year. Ask in Estonian, in the words of the act; name the act in `act` by its short name (KMS, TuMS, MKS, SMS, RPS, ÄS, TLS, VÕS, PankrS, RahaPTS) or name ("käibemaksuseadus", "töölepingu seadus", "Value-Added Tax Act"); `path` as Estonian citations write it ("§ 15 lg 1", "§ 15 lõike 2 punkt 1", "§ 19¹ lg 3", "§ 18 punkt 1", "lisa 1"); `action` search, then provision with the `path` it returned; read `pending_versions` for wordings still to come, `source_version` for the amending act and `translation` for the unofficial English text.
- **SK** Slovakia: law, classifications NACE, official guidance, tax forms, payment codes and due dates, company registers (register, vat), national figures of the year. Ask in Slovak, in the words of the act; name the act in `act` by its number ("222/2004 Z. z.", "40/1964 Zb."), short name (ZDPH, ZDP, ObZ, OZ, ZP, ZoÚ) or name ("zákon o dani z pridanej hodnoty", "Zákonník práce", "VAT Act"); `path` as Slovak citations write it ("§ 27 ods. 1", "§ 4 ods. 1 písm. a)", "§ 15 písm. b) bod 1", "§ 68cb", "Čl. 1", "príloha č. 7", "prvá veta"); `action` search, then provision with the `path` it returned; read `pending_versions` for wordings still to come and `source_version` for the version and its amending acts.
- **LU** Luxembourg: law, classifications NACE, tax forms, payment codes and due dates, company registers (vat, register, name), local and regional tax rates (ICC, IMPOT_FONCIER) and national figures of the year. Ask in French, in the words of the act; name the act in `act` by its name ("loi du 10 août 1915 concernant les sociétés commerciales", "Code du travail"), short name (LSC, CT, C. civ., C. comm., RCS, RBE, loi OPC, loi AIFM) or act_id ("loi/1915/08/10/n1", "code/travail"); `path` as Luxembourg citations write it ("article 710-5, paragraphe 1er", "L. 222-9", "L. 121-6, paragraphe 3, alinéa 2", "article 1er, point 5°bis", "annexe I"); `action` search, then provision with the `path` it returned; read `pending_versions` for wordings still to come and `source_version` for the version and the amending act.
- **LT** Lithuania: law, classifications NACE, official guidance, tax forms, payment codes and due dates, company registers (vat, register, name), local and regional tax rates (ZEMES_MOKESTIS) and national figures of the year. Ask in Lithuanian, in the words of the act (diacritics may be left out); name the act in `act` by its number ("IX-751", "XII-2603"), short name (PVMĮ, GPMĮ, PMĮ, MAĮ, CK, DK, ABĮ, JANĮ) or name ("Pridėtinės vertės mokesčio įstatymas", "Darbo kodeksas", "VAT Act"); `path` as Lithuanian citations write it ("19 straipsnio 3 dalis", "19 str. 3 d. 1 p.", "71¹ straipsnis" or "71-1 straipsnis", "CK 6.1 straipsnis", "a papunktis", "1 priedas", "pirmasis sakinys"); a code's approving law's own articles as "law:art:2"; `action` search, then provision with the `path` it returned; read `pending_versions` for wordings still to come and `source_version` for the version and the amending act.
- **GB** United Kingdom: law, classifications SIC, official guidance, tax forms, payment codes and due dates, company registers (register), local and regional tax rates (COUNCIL_TAX, RATES_NI, INCOME_TAX) and national figures of the year. Ask in English, in the words of the statute; `jurisdiction` "GB" or "UK"; name the act in `act` by its short title or abbreviation (VATA 1994, ITEPA 2003, CTA 2010, TCGA 1992, CA 2006, ERA 1996, UK GDPR); `path` as UK citations write it ("section 30(8)", "Sch. 1 para. 1(1)(a)", "Schedule 8, Group 1, item 1", "regulation 13(1)"); `action` search, then provision with the `path` it returned; read `notes` for when a change applies and `amendments` for changes not applied yet.
- **CH** Switzerland: law, classifications NOGA, official guidance, tax forms, payment codes and due dates, company registers (register, vat), local and regional tax rates (STEUERFUSS) and national figures of the year. Ask in German, French or Italian, in the words of the act (the answer comes in the language you write in); name the act in `act` by its short name in any language (MWSTG/LTVA/LIVA, DBG/LIFD, OR/CO, ZGB/CC, AHVG/LAVS) or SR number ("641.20"); `path` as Swiss citations write it ("Art. 25 Abs. 2 Bst. a Ziff. 1", "art. 25, al. 1", "art. 25 cpv. 2 lett. a", "Art. 6bis", "Art. 1 SchlT", "Anhang 1"); `action` search, then provision with the `path` it returned; read `pending_versions` for wordings still to come, `source_version` for the version and the amending act, and `notes` for the Federal Chancellery's footnotes.
- **NO** Norway: law, classifications SN, official guidance, tax forms, payment codes and due dates, company registers (register, vat), local and regional tax rates (EIENDOMSSKATT) and national figures of the year. Ask in Norwegian, in the words of the statute; name the act in `act` by its short title or abbreviation (merverdiavgiftsloven / mval., skatteloven / sktl., arbeidsmiljøloven / aml., aksjeloven / asl., folketrygdloven / ftrl., merverdiavgiftsvedtaket for the VAT rates, skattevedtaket for the income-tax rates) or Lovdata's id ("LOV-2009-06-19-58"); `path` as Norwegian citations write it ("§ 5-1 første ledd", "§ 5-1 (1)", "§ 1-3 første ledd bokstav a", "§ 11 A-1", "artikkel 6 nr. 1"); `action` search, then provision with the `path` it returned; read `amendments` for changes not yet in force and `notes` for Lovdata's footnotes.
- **AT** Austria: law, classifications ÖNACE, official guidance, tax forms, payment codes and due dates, company registers (vat, register, name), local and regional tax rates (WBF, DZ) and national figures of the year. Ask in German, in the words of the statute; name the act in `act` by its abbreviation (UStG, BAO, EStG, ASVG, UGB, ABGB); `path` as Austrian citations write it ("§ 10 Abs. 2 Z 1 lit. a", "Anlage 1 Z 33"); `action` search, then provision with the `path` it returned; read `notes` for the yearly amounts.
- **RO** Romania: law, classifications NACE, tax forms, payment codes and due dates, company registers (vat, register, name), national figures of the year. Ask in Romanian, in the words of the statute; name the act in `act` (Codul fiscal, Codul muncii, Legea 31/1990, OMFP 1802/2014, OUG 120/2021); `path` as Romanian citations write it ("art. 291 alin. (2) lit. a)", "art. 18^1", "pct. 48", in the norms "titlul VII pct. 56", "anexa nr. 1"); `action` search, then provision with the `path` it returned; read `notes` for changes already adopted and transitional rules.
- **HU** Hungary: no law yet, classifications NACE, tax forms, payment codes and due dates, company registers (vat, register, name), national figures of the year. Ask in Hungarian ("áfabevallás", "minimálbér", "mobilalkalmazások fejlesztése").
- **BG** Bulgaria: no law yet, classifications NACE, tax forms, payment codes and due dates, company registers (vat, register, name), national figures of the year. Ask in Bulgarian ("справка-декларация по ДДС", "минимална работна заплата", "разработване на мобилни приложения").
- **IS** Iceland: law, classifications ÍSAT, tax forms, payment codes and due dates, company registers (register, name), national figures of the year. Ask in Icelandic, in the words of the statute; name the act in `act` by its number ("50/1988") or name (virðisaukaskattslög, tekjuskattslög, tryggingagjaldslög, einkahlutafélagalög); `path` as Icelandic citations write it ("14. gr.", "2. mgr. 14. gr.", "57. gr. b", "ákvæði til bráðabirgða XLIX"); `action` search, then provision with the `path` it returned.
- **BE** Belgium: law, classifications NACE, tax forms, payment codes and due dates, company registers (vat, register, name), national figures of the year. Ask in Dutch, in the words of the statute; name the act in `act` (VCF, Vlaamse Codex Wonen, Woninghuurdecreet, Wet overheidsopdrachten, Grondwet); `path` as Belgian citations write it ("artikel 2.9.4.1.1", "art. 5, § 2, tweede lid, 3°"); `action` search, then provision with the `path` it returned. A business activity in French, as classification_lookup has French titles.
- **PT** Portugal: law, classifications NACE, tax forms, payment codes and due dates, company registers (vat, register, name), national figures of the year. Ask in Portuguese, in the words of the statute; name the code in `act` (CIVA, CIRS, CIRC, EBF, CIS, CIMI, CIMT, LGT, CPPT, RGIT); `path` as Portuguese citations write it ("artigo 18.º, n.º 1, alínea a)", "artigo 29.º-A", "verba 2.31 da Lista I"); `action` search, then provision with the `path` it returned; read `notes` for transitional rules.

The list grows without new tools. Call `jurisdictions` (free) to see what is live now, and `jurisdictions` with a
country code the first time you work with that country: it returns that country's rules for asking, in its language.
A capability a country does not have answers `NOT_AVAILABLE` and names the countries that do.

## Rules for every answer

- Work out the country first. Call `law_lookup` with its code before every answer that rests on a provision, and
  again for each follow-up question. Do not reuse an earlier result for a new point.
- Write the query in the country's language and in the words of the statute, and name the act when you know it.
- Quote the provision and give its citation in the country's form and the date it was in force.
- Take every rate, threshold, amount and deadline from the returned text, never from memory.
- Read `warnings` first: they say what was not found, what was matched to a different act, and what a newer
  amendment changes. If the result carries `status`, `freshness_warning` or `act_match`, do what it says.
- If the tools return nothing that answers the question, say that the legal basis was not confirmed. Do not fill
  the gap from memory.
- Guidance explains the law and is not the law: confirm the legal basis with `law_lookup`.
- This is legal information, not legal advice. Say so when the user is about to act on it.

## Tools

**`jurisdictions`** (VeriActa: countries and what each offers)

- Returns: The countries that are live and what each offers: law, classifications, official guidance, tax forms and due dates, company registers, local and regional tax rates, case law, obligations. With a country, its notes on how to ask.
- Use for: The first time you work with a country, when you are not sure a country is covered, or when a tool answers NOT_AVAILABLE. It is free.
- Then: Follow the country's notes: the language and terms to search in, how its acts are named and cited.
- Arguments:
  - `jurisdiction`: A country code, to get that country's notes on how to ask each tool.

**`law_lookup`** (VeriActa: law in force, by country)

- Returns: Provisions of a country's law in force on a date, in full, with their official citation and source.
- Use for: Any question that rests on a provision: a rate, a threshold, a deadline, a duty, a definition. Call it again for every follow-up question, with the act named when you know it.
- Then: Quote the provision and cite it. If the answer carries `status`, `freshness_warning`, `act_match` or warnings, do what they say before answering.
- Arguments:
  - `jurisdiction` (required): The country whose law or register is asked about, by its ISO code (EU: the law of the European Union itself).
  - `query`: What to find, in the country's language and in the words of the statute.
  - `act`: The act, when you can tell which one: its name, common abbreviation, official number or id ("ustawa o VAT", "LIVA", "Ley 35/2006", "VAT Directive", "UStG").
  - `path`: One provision to read: the path a search returned or a citation ("art. 113 ust. 1", "artículo 91.Uno", "Article 98(2)", "§ 12 Abs. 2 Nr. 1").
  - `as_of`: The day the wording must be in force on, YYYY-MM-DD. Today when left out.
  - `action`: search (default): provisions that answer the query. provision: the text at `path`. act: an act's data and outline. resolve: identify an act by name. compare (jurisdiction EU): the EU provision at `act` + `path` next…
  - `limit`: How many results a search returns, where the country supports it.
  - `language`: Jurisdiction EU, action provision only: "hu" or "bg" adds the provision's Hungarian or Bulgarian text beside the English one.
  - `url`: Only an exact link to the official text that the user gave.
  - `interpret`: Default false: return the provisions. true only where the country supports applying the law to the facts in the query.
  - `compare_with`: action compare only: the countries to put next to the EU provision, by ISO code (["DE", "ES"]).
  - `national_queries`: action compare only: for each country of compare_with, words of its statute in its language ({"DE": "ermäßigter Steuersatz"}); they sharpen the match.

**`classification_lookup`** (VeriActa: activity and product classifications)

- Returns: A country's official activity or product classification: what a code includes and excludes, the codes closest to a description, how a code moves between versions.
- Use for: Choosing the code for a business activity, a product or a service, or checking what a code covers.
- Then: Read what each candidate includes and excludes before naming a code. For a tax rule that depends on the code, call law_lookup.
- Arguments:
  - `jurisdiction` (required): The country whose law or register is asked about, by its ISO code (EU: the law of the European Union itself).
  - `system` (required): The classification: PKD (Polish business activities), PKWiU (Polish goods and services), CNAE (Spanish business activities), ATECO (Italian business activities), WZ (German), NAF (French), SIC (UK), SBI (Dutch),…
  - `query` (required): Codes of the system, a concrete description of the activity, product or service to classify (what exactly, for whom), or a question about the classification's rules.
  - `mode`: auto (default): codes in the query give their details, anything else is a search. search: candidates for a description. rules: the classification's rules.
  - `version`: The version of the codes in the query, when you know it (PKD: 2025 or 2007; PKWiU: 2015 or 2025; CNAE: 2025 or 2009; ATECO: 2025 or 2022; WZ, NAF, SBI, ÖNACE, TOL, CZ-NACE, NOGA, EMTAK, NACE: 2025 or 2008 (2008 is…
  - `limit`: Candidates a search returns (1 to 10, default 5).

**`guidance_lookup`** (VeriActa: official guides and rulings)

- Returns: Passages from an authority's official guides, handbooks and rulings.
- Use for: How an authority says to fill in a form or a field, or how it applies a rule. Search first, then read the document and page.
- Then: Cite the document and page. Guidance explains the law and is not the law: confirm the legal basis with law_lookup.
- Arguments:
  - `jurisdiction` (required): The country whose law or register is asked about, by its ISO code (EU: the law of the European Union itself).
  - `query`: The issue or the name of a form field, in the words of the document.
  - `issuer`: Whose documents to search, where the country has several (Poland: ZUS, MF, KE).
  - `document`: A document id from an earlier result, to read it (with `page`) or to search in it (with `query`).
  - `page`: The page of `document` to read (France: the BOFiP paragraph number, § 1, 10, 20…).
  - `source`: A named collection, where the country has more than one (Poland: "eureka" for individual tax rulings, default the guides; Spain: "manuales" or "modelos"; Italy: "circolari", "risoluzioni", "interpelli" or "garante"…
  - `limit`: Passages a search returns (1 to 10, default 5).

**`tax_filing_lookup`** (VeriActa: tax forms, payment codes and due dates)

- Returns: A country's tax forms and payment codes and the due dates of a period, from the tax agency's own lists and calendar, with the public holidays that move them.
- Use for: When something is due, which form or payment code a tax takes, or what a code on a payment form means. Give the taxpayer's region where regional holidays count.
- Then: Say which taxpayer each due date is for, and pass on what the warnings say the calendar leaves out. For the provision behind a due date, call law_lookup.
- Arguments:
  - `jurisdiction` (required): The country whose law or register is asked about, by its ISO code (EU: the law of the European Union itself).
  - `query`: Form numbers or payment codes ("modelo 303", "codice tributo 1040", "JPK_V7M", "UVA"), or what is to be declared or paid, in the country's language; a Polish NIP gives its tax microaccount.
  - `kind`: auto (default): the codes in the query with their due dates; a description gives the closest codes and due dates. codes: only what a form or code is. deadlines: only due dates. holidays: the public holidays of the…
  - `from`: The first day of the period, YYYY-MM-DD. Today when left out.
  - `to`: The last day of the period, YYYY-MM-DD. Left out: 45 days from `from`, or about a year when the query names a code.
  - `region`: Where the taxpayer is, when regional holidays move due dates (Spain: the comunidad autónoma, province or island, "Andalucía", "ES-MD", "Tenerife"; the United Kingdom: England, Wales, Scotland or Northern Ireland;…
  - `limit`: Due dates returned (1 to 50, default 20).

**`company_lookup`** (VeriActa: company registers)

- Returns: A company in a country's public registers on a given day: tax status, register entry and who may represent it, and whether a bank account is registered for it, as far as the country's registers give it (see `jurisdictions`).
- Use for: Checking a counterparty before a payment or a contract, by its tax or register number.
- Then: Say which register and day each fact comes from. A service that did not answer is not a negative result.
- Arguments:
  - `jurisdiction` (required): The country whose law or register is asked about, by its ISO code (EU: the law of the European Union itself).
  - `id` (required): The company's number: a tax number or a register number (Poland: NIP, KRS or REGON, or a land register number "WA4M/00012345/6" to check; the Netherlands: btw-id or KVK number; Denmark: CVR number; elsewhere the VAT…
  - `id_type`: Which number `id` is, when you know: nip, krs or regon for Poland (kw: a Polish land register number, checked for its form and court), vat (btw-id) or kvk for the Netherlands, cvr or vat for Denmark, vat or register…
  - `name`: Spain: the company's name as the invoice shows it, with its legal form ("TELEFONICA SA"), next to the NIF in `id`. The result says whether it is the name behind the NIF, and gives the company's register entries,…
  - `date`: The day to check the status and bank accounts on, YYYY-MM-DD. Today when left out.
  - `account`: A bank account to check: the result's `account_check` says whether it is registered for the company on `date` (Poland: the VAT white list; spaces and PL are fine).
  - `list_accounts`: true lists every bank account registered for the company.
  - `list_officers`: Spain: true gives the names of the company's directors and liquidators.

**`tax_rates_lookup`** (VeriActa: local tax rates and national figures of the year)

- Returns: Local and regional tax rates by place and year: what a region or a municipality sets on income, property, property transfers, business profits, wages, inheritance and wealth, with brackets, reduced rates and their conditions; and, with tax FIGURES, the national figures of a year, each with its period: interest rates, minimum wage, social security, exempt allowances, price indexes. Where the country has it (see `jurisdictions`).
- Use for: Any amount that depends on where the person lives or the property is: a payslip, a tax return, a home purchase, an inheritance. And any figure set anew each year: interest on a late invoice or tax, contributions, a rent update. Give the facts in `query`.
- Then: Read the warnings, take the rate whose conditions fit the case and name the resolution or article behind it. For the national rules around it, call law_lookup.
- Arguments:
  - `jurisdiction` (required): The country whose law or register is asked about, by its ISO code (EU: the law of the European Union itself).
  - `tax` (required): Italy: IRPEF (addizionale comunale and regionale) or IMU. Spain: IRPF (the community's scale and deductions), ITP (property transfers), AJD (notarial documents), ISD (inheritance and gifts) or IP (wealth tax); by…
  - `place`: Whose rates (needed for every tax but FIGURES): in Italy the comune by its Italian name, with the province when several share it ("Castro (BG)"), or its codice catastale, or for IRPEF a region; in Spain the…
  - `year`: The tax year. The current one when left out; `jurisdictions` says which years are held. FIGURES: next year's figures too, once they are published.
  - `query`: The case, in the country's language: the property and its use, the buyer's or heir's situation, the value.

**`case_law_lookup`** (VeriActa: court judgments next to the law)

- Returns: Court judgments that interpret or apply the law, linked to the provisions they concern: case number, date, keywords, operative part and a link to the official text; read gives the grounds by paragraph.
- Use for: How the courts read a provision, whether a judgment settled a point, or a judgment someone cites by its number. Where a country has case law (see `jurisdictions`).
- Then: Quote the operative part or the paragraphs you rely on with the case number and date. A judgment is not the law: confirm the provision's wording on the relevant date with law_lookup.
- Arguments:
  - `jurisdiction` (required): Whose courts: an ISO country code, or EU for the Court of Justice of the European Union.
  - `action`: search: judgments that answer `query`. read: the text of `document` (or of the judgment `reference` names). by_reference: the judgment `reference` names. citing_provision: judgments on `act` (and `path`).
  - `query`: The question or point, in the court's words; with read, the point to find in the judgment; with citing_provision, ranks the judgments by it.
  - `reference`: A case number ("C-232/24", "STC 182/2021", "Cass. n. 28561/2026", "SK 110/20", "VI R 7/22", "HFD 2018 ref. 72"), an ECLI ("ECLI:EU:C:2025:820"), a CELEX number or a link to the judgment.
  - `document`: A judgment's id from an earlier result, to read it (or give `reference` with read).
  - `page`: The page of the judgment's grounds to read (about 20,000 characters each).
  - `language`: The language to read the judgment in, where the court publishes several (EU: any of the 24, en by default).
  - `act`: The act whose provision the judgments apply, as law_lookup takes it ("VAT Directive", "32006L0112").
  - `path`: The provision, as the act is cited ("Article 90(1)") or a path from law_lookup ("art:90/par:1").
  - `court`: Only this court (EU: CJ for the Court of Justice, GC for the General Court; FR: CASS, CE, CC for the Conseil constitutionnel, TC, CAA, TA; ES: TC, TS; IT: COST, CASS; PL: TK, NSA; DE: BVerfG, BFH, BGH, BAG, BSG,…
  - `from`: Only judgments delivered on or after this day, YYYY-MM-DD.
  - `to`: Only judgments delivered on or before this day, YYYY-MM-DD.
  - `limit`: How many judgments to return (1 to 10, default 5).

**`obligations_lookup`** (VeriActa: who must do what, by when)

- Returns: What statutes require of businesses and people: who must do what, by when and how often, each obligation with the words of the provision in force, its citation, the penalties and exceptions that name it, and the day its words change when that is known.
- Use for: What a VAT payer files every month, what an employer owes under an act, or what a published amendment changes in someone's duties. Ask by act, topic, addressee, kind or how often. Where a country has it (see `jurisdictions`).
- Then: Rely on `quote`: `what` is a short description of it. Where no deadline is given, read the quote before saying there is none. For the due dates of a period call tax_filing_lookup, for the rest of the act law_lookup.
- Arguments:
  - `jurisdiction` (required): Whose law: an ISO country code.
  - `act`: Only this act, by any name law_lookup takes ("ustawa o VAT", "Kodeks pracy") or its act_id ("DU/2004/535").
  - `topic`: Only acts on this topic. companies: also trade and consumers; environment: also buildings, fire safety and machines.
  - `who`: Only obligations of: taxpayer (podatnik), remitter (płatnik podatku), contribution_payer (płatnik składek), employer (pracodawca), employee (pracownik), insured (ubezpieczony), company (spółka lub jej wspólnik),…
  - `kind`: Only this kind of obligation. returns: returns and declarations to an office; information: telling an office or a person something else; documents: what must be handed over or kept.
  - `every`: Only this often. event: each time something happens; always: a standing duty; request: when an office or a person asks.
  - `with_deadline`: true: only obligations whose time limit was read.
  - `changing`: true: only obligations whose words change or end on a day already known (`changes_on`).
  - `page`: The next page, when `pages` is more than 1.
  - `limit`: Obligations a page (1 to 50, default 10).

## Common workflows

**A tax or legal question.** `law_lookup` with the country's code, the question in its language and, when you know
it, the act (`act`). Read the warnings, quote the provisions that answer, cite them.

**The rate for a product or service.** `classification_lookup` with the product classification (Poland: `PKWiU`)
and the description. Check what the candidates include and exclude and which version applies. Then `law_lookup`
for the provision or annex that names that code.

**The activity code of a business.** `classification_lookup` with the activity classification (Poland: `PKD`) and
what the business does. Compare what the candidates include and exclude.

**A code on an electronic invoice.** `law_lookup` first when the VAT treatment is open, then `classification_lookup`
with the e-invoicing system (Italy: `FATTURAPA`; Spain: `VERIFACTU`, `SII`, `FACTURAE` or, in the Basque Country, `TICKETBAI`;
Poland: `KSEF`, or `JPK_V7` for the VAT register file) and the field with the case,
the code or the error number.

**Checking a counterparty.** `company_lookup` with the company's number and the day of the payment or contract.
Report the tax status, whether the bank account is registered, and who may sign. For what follows from a missing
account or status, `law_lookup`.

**How to fill in a form or a field.** `guidance_lookup` with the form and the field (for example `JPK_V7 K_47`),
read the page it points to, then confirm the legal basis with `law_lookup`.

**What is due and when.** `tax_filing_lookup` with the period, the form or payment code when you know it, and the
taxpayer's region (Spain, Germany). Report the due dates that fit the taxpayer and what the warnings say is left out.

**What someone must do.** `obligations_lookup` (Poland) with the act or the topic and, when you know it, the addressee
(`taxpayer`, `remitter`, `employer`) and how often. Quote each obligation with its citation. `tax_filing_lookup` gives
the due dates of the period in question.

**A tax that depends on the place.** `tax_rates_lookup` with the tax, the comune (Italy), the autonomous community
(Spain), the Land (Germany, Austria), the council (United Kingdom, Ireland), the cadastral area (Czechia) or the municipality
(elsewhere) and the facts of the case. Then `law_lookup` for the national rules around the rate. A taxpayer of Álava, Gipuzkoa or Navarra has that territory's own law in place of the
State's (`act`: "IRPF de Álava").

**A figure that changes every year.** `tax_rates_lookup` with `tax: "FIGURES"`, the year and the
figure's name: legal and late-payment interest, minimum wage, social security bases and rates, exempt allowances,
price indexes (Spain, Italy). Take the period that covers the day of the facts.

**Reading one provision.** `law_lookup` with `path` (the path a search returned, or a citation) and the act.

**Two countries compared.** `law_lookup` once per country, each in its own language and for the same date. Set
the quoted provisions side by side with both citations.

## Notes that save a call

- Name the act when you know it (`act: "ustawa o VAT"`, `act: "LIVA"`): a scoped question is answered better.
- A date in the question matters: pass it as `as_of`, or the answer is the law as it stands today.
- `company_lookup`: a service that did not answer is not a negative result.
- `classification_lookup` candidates are the closest matches even when none fits. A high score does not confirm
  a classification.
- Wrong arguments come back as `INVALID_ARGUMENTS` with every problem and a hint. Fix them all and call once more.
- The server also offers prompts for these workflows (`answer_with_citations`, `classify_activity`, `classify_product`, `check_counterparty`, `compare_countries`), the
  resource `veriacta://guide` and one per country (`veriacta://guide/PL`).
