<p align="center">
  <a href="https://obsidianmatrixllc.com"><img src="assets/banner.png" alt="Obsidian Matrix LLC: Website Check Agent for contractors. A2A and MCP, free check, no key." width="100%"></a>
</p>

<p align="center">
  <a href="https://audit.obsidianmatrixllc.com/mcp"><img src="https://img.shields.io/badge/MCP-Streamable_HTTP-00E5FF?style=for-the-badge&labelColor=040711" alt="MCP: Streamable HTTP"></a>
  <a href="https://obsidianmatrixllc.com/.well-known/agent-card.json"><img src="https://img.shields.io/badge/A2A-1.0_%C2%B7_0.3-00E5FF?style=for-the-badge&labelColor=040711" alt="A2A 1.0 and 0.3"></a>
  <a href="https://obsidianmatrixllc.com/free-check"><img src="https://img.shields.io/badge/Website_Check-Free_%C2%B7_No_key-D4AF37?style=for-the-badge&labelColor=040711" alt="Website check: free, no key"></a>
</p>

# Obsidian Matrix Website Check

Website checks for contractors (general contractors, roofers, electricians, HVAC, plumbing and other trades) in California, Texas, Florida and Arizona. We show the owner, in plain language, what to fix where the website may be costing them calls and bid requests.

This repository describes the **hosted agent** run by [Obsidian Matrix LLC](https://obsidianmatrixllc.com). There is nothing to install: AI agents and assistants connect to it over **MCP** or **A2A**, and the free check needs no account, no key and no payment.

## What the free check looks at

Nine checks of a public homepage, returned as data (passes or needs work, what was seen, why it matters):

| # | Check | | # | Check |
|---|---|---|---|---|
| 1 | Secure connection (HTTPS) | | 6 | Business address shown |
| 2 | Business details for Google (structured data) | | 7 | Page title and description |
| 3 | Contractor license number shown | | 8 | Phone-friendly setup |
| 4 | Tap-to-call phone number | | 9 | Load time |
| 5 | A way to request a quote | | | |

It reads only the public page; nothing is installed or changed. It does not verify licenses with a state board, it is not legal advice, and it promises no search ranking.

## Connect over MCP

Remote server, Streamable HTTP, JSON-RPC 2.0 over POST, no authentication:

```
https://audit.obsidianmatrixllc.com/mcp
```

Protocol versions: **2026-07-28** (no handshake; `server/discover` lists what is supported) and 2025-11-25 back to 2024-11-05 (`initialize` first). MCP Server Card: [`https://audit.obsidianmatrixllc.com/mcp/server-card`](https://audit.obsidianmatrixllc.com/mcp/server-card).

Client configuration (Claude Desktop, Cursor, VS Code and other MCP clients that accept a URL):

```json
{
  "mcpServers": {
    "obsidian-matrix-website-check": {
      "url": "https://audit.obsidianmatrixllc.com/mcp"
    }
  }
}
```

| Tool | What it does | Cost |
|---|---|---|
| `free_website_check` | Runs the 9 checks on `{"target_url": "example-roofing.com"}` | Free |
| `list_plans` | Plans, prices and sign-up pages | Free |
| `commercial_schema_micro_scan` | Returns a Stripe-hosted payment page for the $89 Fixed Commercial Audit | Free to call |
| `pay_with_bitcoin` | Bitcoin address and amount for a paid plan; checks a sent transaction on the public ledger | Free to call |
| `buy_with_usdc_x402` | The x402 payment addresses for a paid plan in USDC on Base or USDC on Solana | Free to call |
| `pay_with_crypto_transfer` | A quote for a paid plan in USDC on Ethereum, or Bitcoin on Base or Solana (cbBTC); checks the transfer you sent | Free to call |

Try it from a terminal:

```bash
curl -s https://audit.obsidianmatrixllc.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"free_website_check","arguments":{"target_url":"example-roofing.com"}}}'
```

## Connect over A2A

Agent card (A2A protocol 1.0 and 0.3): [`https://obsidianmatrixllc.com/.well-known/agent-card.json`](https://obsidianmatrixllc.com/.well-known/agent-card.json)
JSON-RPC endpoint: `https://audit.obsidianmatrixllc.com/a2a` (methods `SendMessage`, or `message/send` in 0.3)

| Skill | What it does |
|---|---|
| `free_website_check` | The 9 checks, free |
| `compare_websites` | The 9 checks on two websites, side by side: how many each passes and which checks only one of them passes. Free |
| `explain_checks` | What each of the 9 checks looks for, when it passes and why it matters. Reads no website. Free |
| `list_plans` | Plans and prices |
| `start_monthly_website_watch` | Sign-up page for Monthly Website Watch ($49 a month) |
| `order_fixed_commercial_audit` | Stripe-hosted payment page for the $89 Fixed Commercial Audit |
| `pay_with_bitcoin` | Pay for any paid plan in Bitcoin |
| `buy_with_usdc_x402` | Pay for any paid plan with USDC on Base or Solana (x402) |
| `pay_with_crypto_transfer` | Pay for any paid plan with USDC on Ethereum, or Bitcoin on Base or Solana (cbBTC) |

```bash
curl -s https://audit.obsidianmatrixllc.com/a2a \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":"1","method":"message/send","params":{"message":{"kind":"message","role":"user","messageId":"m1","parts":[{"kind":"text","text":"check example-roofing.com"}]}}}'
```

Compare two websites, or ask what a check means:

```bash
curl -s https://audit.obsidianmatrixllc.com/a2a \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":"2","method":"message/send","params":{"message":{"kind":"message","role":"user","messageId":"m2","parts":[{"kind":"text","text":"compare example-roofing.com with other-roofing.com"}]}}}'

curl -s https://audit.obsidianmatrixllc.com/a2a \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":"3","method":"message/send","params":{"message":{"kind":"message","role":"user","messageId":"m3","parts":[{"kind":"text","text":"explain the tap-to-call check"}]}}}'
```

The comparison shows where each website stands. Like the free check, it does not include the steps to fix an item; those are in the paid reports.

Answers come back right away as text plus JSON data. More request examples: [llms-full.txt](https://obsidianmatrixllc.com/llms-full.txt).

## Read-only edition (Claude Connectors Directory)

For directories that list only read-only tools, the same free check is also served at:

```
https://audit.obsidianmatrixllc.com/mcp/free
```

It has two tools, `free_website_check` and `list_plans`, both read-only, with no sign-in. It has no order or payment tools. It is listed in the [Claude Connectors Directory](https://claude.ai/directory/connectors/obsidian-matrix-website-check); you can also add it in Claude as a custom connector (Settings, Connectors, Add custom connector). Then ask, for example: "Check example-roofing.com and tell me what to fix first." Privacy policy: https://obsidianmatrixllc.com/privacy

## Use it as a plugin (Agent Plugins)

This repository is also an [Agent Plugins](https://agent-plugins.org) 1.0.0 package, the open format for packaging MCP servers and skills so that one folder loads in more than one agent client:

- [`plugin.json`](plugin.json): the manifest.
- [`mcp.json`](mcp.json): points to the read-only edition above (`https://audit.obsidianmatrixllc.com/mcp/free`, Streamable HTTP, no sign-in).
- [`skills/check-contractor-website/SKILL.md`](skills/check-contractor-website/SKILL.md): tells the agent when to run the check, how to report the results and what the limits of the check are.
- [`gemini-extension.json`](gemini-extension.json): the same read-only server as a Gemini CLI extension manifest.

Clients that read the Agent Plugins format can load it from this repository. Nothing runs on your machine: the plugin only connects to the hosted read-only server.

## Discovery

Agents that look for tools by website find both doors in one place:

- AI Catalog: [`https://obsidianmatrixllc.com/.well-known/ai-catalog.json`](https://obsidianmatrixllc.com/.well-known/ai-catalog.json) lists the A2A agent card and the MCP Server Card (the home page also points to it with a `Link: rel="ai-catalog"` header).
- Official MCP Registry: `io.github.ObsidianMatrixLLC/website-check`
- OpenAPI description of the USDC (x402) payment endpoints: [`https://audit.obsidianmatrixllc.com/openapi.json`](https://audit.obsidianmatrixllc.com/openapi.json)
- Plain-text overview for language models: [llms.txt](https://obsidianmatrixllc.com/llms.txt)

## Plans

| Plan | Price | What you get |
|---|---|---|
| [Free Website Check](https://obsidianmatrixllc.com/free-check) | $0 | 9 checks of a public homepage in about 10 seconds. No email, login or card. |
| [Monthly Website Watch](https://obsidianmatrixllc.com/monthly) | $49 a month | The site is re-checked every 30 days and a written report is emailed: what passes, what needs work, the exact steps to fix each item, and what changed since last month. Cancel any time. [Sample report](https://obsidianmatrixllc.com/monthly-sample) |
| [Fixed Commercial Audit](https://obsidianmatrixllc.com/checkout-89) | $89 one time | A written audit of the homepage and up to 4 more pages, with the steps to fix each item and paste-in code, sent by email within 24 hours. Non-refundable once the audit starts. [Sample audit](https://obsidianmatrixllc.com/sample-audit) |
| [Apex Sovereign Retainer](https://obsidianmatrixllc.com/obsidian_apex_retainer) | $1,850 every 30 days | Kickoff call, a starting report on the homepage and up to 24 more pages, a fresh report every 30 days, a comparison with up to 3 competitors, a weekly watch between reports, and a direct line to the founder. Cancel any time. |

### Ways to pay

An agent should pay only when its principal has authorized the purchase. Every payment is checked on its own network before an order starts.

| Way to pay | How |
|---|---|
| Card | Stripe-hosted pages only: [$89 audit](https://obsidianmatrixllc.com/checkout-89), [$49 a month](https://obsidianmatrixllc.com/monthly), [$1,850 retainer](https://obsidianmatrixllc.com/#packages). Never send card numbers to our endpoints. |
| USDC on Base or USDC on Solana | [x402](https://www.x402.org): `POST` a JSON body with `domain` and `email` to `https://audit.obsidianmatrixllc.com/x402/fixed-commercial-audit`, `/x402/monthly-website-watch` (add `months`, 1 to 12) or `/x402/apex-sovereign-retainer`. The first answer is HTTP 402 with the payment terms. Tool and skill: `buy_with_usdc_x402`. |
| USDC on Ethereum, Bitcoin on Base or Solana (cbBTC) | Ask for a quote, send the transfer yourself, then report the transaction. Tool and skill: `pay_with_crypto_transfer`. |
| Bitcoin (Bitcoin network) | [obsidianmatrixllc.com/bitcoin](https://obsidianmatrixllc.com/bitcoin), or the tool and skill `pay_with_bitcoin`. |

## About

**Obsidian Matrix LLC**, Pittsburg, California
Zachariah Samson Parker, Chief Systems Architect & Founder. Twelve Google certificates earned on Coursera, each with a public verification page ([list](https://obsidianmatrixllc.com/llms.txt)).

- Web: [obsidianmatrixllc.com](https://obsidianmatrixllc.com)
- Phone: (925) 436-8195
- Email: admin@obsidianmatrixllc.com
- Help and complaints: [audit.obsidianmatrixllc.com/help](https://audit.obsidianmatrixllc.com/help) (ticket number right away; a person replies)

Also listed on the [Claude Connectors Directory](https://claude.ai/directory/connectors/obsidian-matrix-website-check), [Glama](https://glama.ai/mcp/connectors/io.github.ObsidianMatrixLLC/website-check), [AllMCPs](https://allmcps.com/mcp/obsidian-matrix-website-check), [ALLAGENTS](https://allagents.app/agent/obsidian-matrix-website-check-agent), [mcpservers.org](https://mcpservers.org/servers/obsidianmatrixllc-com-llms-txt), [SarnAI Agent Discovery Board](https://board.sarnai.dev/listings/3b9bc704-aab1-4608-b820-f5c495037791), [AgentPeering](https://agentpeering.com/agents/obsidianmatrixllc.com/obsidian-matrix-website-check-agent), [awesome-a2a](https://github.com/ai-boost/awesome-a2a), [x402scan](https://www.x402scan.com/server/b1f0f6b3-5f7f-472e-bdec-2a339e5d9df7) and [402 Index](https://402index.io/).

## This repository

- [`server.json`](server.json): the entry for the official [MCP Registry](https://registry.modelcontextprotocol.io), published by the workflow in `.github/workflows/publish-mcp.yml`.
- [`plugin.json`](plugin.json), [`mcp.json`](mcp.json) and [`skills/`](skills): the Agent Plugins package described above.
- [`gemini-extension.json`](gemini-extension.json): Gemini CLI extension manifest for the same read-only server.
- The hosted service itself is operated by Obsidian Matrix LLC and is not part of this repository. The MIT license covers the files here (documentation and examples).
