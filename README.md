# Notion: update a page status and download the record

The [Notion integration](https://noca.ai/integrations/notion/) connects Noca to Notion pages. This demo is a public page that resembles the product, using mock data. It does not sign in to a live account.

## What the demo does

[Open the live Notion demo](https://app.noca.ai/s/HX2bNbE). The **Vendor intake** page is a Notion-style database with **Name**, **Status**, and **Owner** columns. It uses fictional records for Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC. Changing a status is designed to download the updated page record.

## Flow

```mermaid
flowchart LR
  list[Vendor intake database] --> change[Change a status]
  change --> file[Download updated record]
```

## Quick start

1. Open the [live demo](https://app.noca.ai/s/HX2bNbE).
2. Change a vendor's status to download its updated page record.
3. To rebuild the demo, paste the prompt below into Noca.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=notion-demo).

## The exact prompt

```text
Create a public page that looks like a Notion database named Vendor intake. Show a table with columns Name, Status, and Owner. Prefill Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC. Changing a status downloads the page record. Do not connect a live Notion account. No login.
```

## How it works

Noca builds the Vendor intake database from fictional records. The demo does not require sign-in or call the Notion API. This repository contains the prompt and links to the published demo and integration documentation.

## FAQ

### Where is the live demo?

Open the live demo linked above to try the Vendor intake database. No Notion account is required.

### Does this demo connect to a live Notion account?

No. It uses three fictional pages so the demo does not need a paid Notion account. Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC are not real customers.

### What should happen when a status changes?

The page should download an updated page record. A dialog with only Done is not enough for this demo.

### Can I run Notion actions from Claude or ChatGPT?

Yes, through the Noca MCP Server once a real Notion connection exists. This connector does not have its own MCP page. Do not paste a workspace URL or a Notion token into this repo.

### Why is there no Notion API script?

A local script would not show the Noca Notion integration. The published page is the demo. A live account can replace the sample pages later.

### How is this different from the Salesforce demo?

The Salesforce demo shows opportunities and stages. This demo shows Notion pages and statuses, using fictional data.

## Related Noca products

- [Notion Integration](https://noca.ai/integrations/notion/)
- [Integration Platform](https://noca.ai/integration-automation/)
- [Noca Flows (Prompt to Flow)](https://noca.ai/prompt-to-flow/)
- [Noca MCP Server](https://noca.ai/mcp/)
- Solution: [All solutions](https://noca.ai/solutions/)
- Customer story: [All customer stories](https://noca.ai/customers/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
