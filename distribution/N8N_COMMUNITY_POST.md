# [Workflow Template] 3-Stage German/DACH B2B Lead-to-KYB Pipeline (Directory Scraper -> § 5 DDG Impressum -> Official Handelsregister Audit)

Hey n8n community! 👋

If you've ever tried building automated B2B lead generation or sales workflows for Germany, Austria, or Switzerland (DACH), you know the pain:
- **Obfuscated contact data:** German business directories heavily obfuscate emails (`[at]`, JavaScript, CSS trickery) and encode external website links.
- **Strict legal requirements (§ 5 DDG / GDPR):** German corporate websites are legally mandated to publish an **Impressum** (Legal Notice) listing statutory representatives (Geschäftsführer / Vorstand), VAT IDs (USt-IdNr.), and commercial register numbers (HRB). Yet generic scrapers miss these pages or get blocked by bot walls.
- **Entity Ambiguity & Solvency Risk:** Matching a trade or craft business to its legal entity in the German Commercial Register (*Handelsregister*) and verifying it's not undergoing insolvency proceedings (*Insolvenzbekanntmachungen*) usually requires manual verification.

We built and open-sourced a fully automated **3-Stage Lead-to-KYB n8n Workflow** that handles the complete enrichment chain without spinning up heavy headless browsers.

---

## ⚡ The 3-Stage Pipeline Architecture

```mermaid
flowchart LR
    A["Trigger\n(Manual / Schedule / Webhook)"] --> B["Stage 1: Apify B2B Directory\n(11880 & Gelbe Seiten)"]
    B --> C["Stage 2: Apify Impressum Enricher\n(§ 5 DDG & CEO Extraction)"]
    C --> D["Stage 3: Apify KYB Audit\n(Handelsregister + Insolvency)"]
    D --> E["Normalized B2B Output\n(Ready for HubSpot/Postgres)"]
```

1. **Stage 1: High-Intent B2B Lead Extraction** (`german-b2b-leads-directory-scraper`)
   - Queries German business directories (11880 & Gelbe Seiten) via reverse-engineered JSON endpoints.
   - Extracts company names, categories (e.g. *Elektroinstallation*, *Photovoltaik*, *Maschinenbau*), E.164 normalized phone numbers (`+49 ...`), addresses, and verified corporate domains.
2. **Stage 2: § 5 DDG Legal Notice & Contact Enrichment** (`german-impressum-b2b-lead-enricher`)
   - Automatically crawls the root domain, discovers the Impressum/Contact page, and de-obfuscates masked emails.
   - Extracts statutory managing directors (*Geschäftsführer*), registration court (*Amtsgericht*), HRB number, and VAT ID (*USt-IdNr.*).
3. **Stage 3: Official Commercial Register & Insolvency Audit** (`german-company-kyb-insolvency-scraper`)
   - Queries the official German register database (XJustiz 3.5.1 standard) and national insolvency registers.
   - Returns verified legal company name, share capital (*Stammkapital*), registered officers, and live insolvency status (`SOLVENT` vs `INSOLVENCY_PROCEEDING`).

---

## 📦 Ready-to-Use Workflow File & Native n8n Community Node

* **Native n8n Community Node (v1.0.5):** Install `n8n-nodes-german-b2b` directly via **Settings → Community Nodes** or `npm install n8n-nodes-german-b2b` ([npm package](https://www.npmjs.com/package/n8n-nodes-german-b2b)).
* **Importable Workflow JSON (GitHub):** 👉 **[Download Workflow JSON (GitHub)](https://github.com/andregrunert-ctrl/german-b2b-data-suite/blob/main/workflows/n8n_dach_b2b_lead_to_kyb_pipeline.json)** *(Local file: `workflows/n8n_dach_b2b_lead_to_kyb_pipeline.json`)*
* **Python MCP Server (for AI Agent Nodes / Claude / Cursor):** `pip install german-b2b-mcp` (v0.1.1) or `uvx german-b2b-mcp`.

### How to Import & Run in 2 Minutes:
1. Create a free Apify account (**$5/month free Starter credits** — enough for up to 200 KYB audits, 1,000 Impressum enrichments, or 625 directory leads per month free) at [**Apify Console > Integrations**](https://console.apify.com/account/integrations) and copy your `APIFY_TOKEN`.
2. In your n8n workspace, either install `n8n-nodes-german-b2b` (Community Nodes) or click **Add Workflow** -> **Import from File / URL** and select `n8n_dach_b2b_lead_to_kyb_pipeline.json`.
3. Configure your target search parameters in Node 1:
   ```json
   {
     "search_terms": ["Elektroinstallation", "Photovoltaik"],
     "locations": ["München", "Nürnberg"],
     "max_items": 10,
     "require_website": true,
     "require_phone": true
   }
   ```
4. Click **Test Step** or **Execute Workflow**.

---

## 💡 Why Zero-Playwright / Pure-Protocol Matters in n8n

Running Puppeteer or Playwright in self-hosted n8n containers often causes memory spikes (1-2 GB RAM per instance) and frequent container restarts.

These Apify actors use pure HTTP protocol scraping and lightweight streaming parsers:
- **Execution Speed:** 50 enriched leads processed in ~3.8 seconds.
- **Resource Footprint:** Negligible RAM usage on your n8n worker.
- **Cost Transparency:** Powered by Apify Pay-Per-Event (PPE) pricing (`$0.008` lead + `$0.005` Impressum + `$0.025` KYB = **~$0.038 USD total** per fully verified, KYB-audited B2B record, with **$5/month free credits** to start).

---

## 🔗 Resources, Live Demos & Open-Source Repository

- 🐙 **Showcase Repo:** [github.com/andregrunert-ctrl/german-b2b-data-suite](https://github.com/andregrunert-ctrl/german-b2b-data-suite) (includes Curl, Node.js, Python MCP `german-b2b-mcp`, Make.com blueprint, and live dataset samples)
- 🎯 **1-Click Public Store Demo Tasks (Test in Browser):**
  - [German Crafts, Solar & Construction Lead Finder](https://apify.com/agrunert/german-b2b-leads-directory-scraper/examples/german-crafts-trades-lead-finder)
  - [German B2B Impressum, CEO & Contact Extractor](https://apify.com/agrunert/german-impressum-b2b-lead-enricher/examples/german-b2b-impressum-contact-extractor)
  - [Complete German KYB Audit (Handelsregister + Insolvency)](https://apify.com/agrunert/german-company-kyb-insolvency-scraper/examples/full-kyb-audit)
  - [German IT, Software & AI Public Tenders Monitor](https://apify.com/agrunert/german-public-tenders-vergabe-scraper/examples/german-it-software-public-tenders)
  - [German Foreclosure Real Estate Finder (ZVG-Portal)](https://apify.com/agrunert/german-real-estate-foreclosure-zvg-scraper/examples/german-foreclosures-sample-search)
  - [Generate ZUGFeRD / Factur-X Invoice Sample](https://apify.com/agrunert/german-e-invoice-zugferd-xrechnung-suite/examples/generate-german-e-invoice-sample)
- 🛒 **All 6 Apify Store Actors:** [apify.com/AGrunert](https://apify.com/AGrunert)
  - [German B2B Leads Directory Scraper](https://apify.com/agrunert/german-b2b-leads-directory-scraper)
  - [German Impressum & Contact Enricher (§ 5 DDG)](https://apify.com/agrunert/german-impressum-b2b-lead-enricher)
  - [German Company KYB & Insolvency Scraper](https://apify.com/agrunert/german-company-kyb-insolvency-scraper)

Feel free to test it out and let me know your thoughts or edge cases! Happy automating! 🚀
