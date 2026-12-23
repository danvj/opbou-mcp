# Project Opbou — Hosted MCP & x402 Microservices (`api.oplet.nz`)

[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-blue)](https://api.oplet.nz/mcp)
[![x402](https://img.shields.io/badge/x402-USDC%20on%20Base-0052FF)](https://api.oplet.nz/.well-known/x402)
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1-green)](https://api.oplet.nz/openapi.json)
[![Live-Verified in Awesome MCP Servers](https://img.shields.io/badge/Live_Verified-Awesome_MCP_Servers-16a34a?style=flat-square&logo=github)](https://buttercannfly.github.io/awesome/mcp-servers/)

**Project Opbou** is a hosted suite of deterministic, sub-second B2B data, verification, compliance, and AI-readiness microservices built by [Oplet](https://oplet.nz) (Auckland, New Zealand).

Every tool is callable over **Streamable HTTP MCP** (with **2 free preview calls/IP/day** — no API key or signup required) or directly over **HTTP x402 micropayments** (USDC on Base, `eip155:8453`).

> **Zero-Loss Guarantee:** Every response is validated against its strict output JSON Schema before billing. If an output is malformed or empty, you are charged `$0.00`.

---

## Live Endpoints

| Surface | URL | Notes |
| :--- | :--- | :--- |
| **MCP Server (Streamable HTTP)** | `https://api.oplet.nz/mcp` | `initialize` & `tools/list` open; `tools/call` gives 2 free previews/IP/day + inline x402 via `_meta["x402/payment"]` |
| **x402 Bazaar Discovery** | `https://api.oplet.nz/.well-known/x402` | Full x402 v2 machine catalog (`eip155:8453` USDC) |
| **MCP Server Card** | `https://api.oplet.nz/.well-known/mcp.json` | Machine-readable MCP capabilities & input schemas |
| **OpenAPI 3.1 Spec** | `https://api.oplet.nz/openapi.json` | Includes `x-payment-info` pricing metadata |
| **LLM Discovery Brief** | `https://api.oplet.nz/llms.txt` | Concise plain-text index for agents |
| **Health Check** | `https://api.oplet.nz/health` | Returns `{"service":"opbou-rails","status":"ok"}` |

---

## Live Capability Units (8)

| Tool / Unit | x402 Endpoint | Direct Price (Base USDC) | What It Does |
| :--- | :--- | :---: | :--- |
| `domain-probe` | `POST /x402/v1/domain-probe` | `$0.002000` | HTTP status, redirect chain, latency, HTTPS/HSTS posture, and x402/MPP payment readiness |
| `email-verify` | `POST /x402/v1/email-verify` | `$0.004000` | RFC syntax, typo/disposable/role detection, live MX/SPF/DMARC, mail provider ID, 0–100 score |
| `site-contact-extract` | `POST /x402/v1/site-contact-extract` | `$0.004000` | Crawls homepage + `/contact`, `/about`, `/imprint`, `/legal` for org identity, emails, phones, socials, legal IDs |
| `markdown-struct` | `POST /x402/v1/markdown-struct` | `$0.010000` | Parses raw Markdown into structured headings, typed JSON tables, links, code blocks, and metrics |
| `company-tech-brief` | `POST /x402/v1/company-tech-brief` | `$0.014280` | Firmographic + tech-stack brief via DNS TXT/MX, HTTP headers, JSON-LD, OpenGraph, robots/sitemap |
| `ai-search-audit` | `POST /x402/v1/ai-search-audit` | `$0.017850` | GEO/AEO readiness audit: AI crawler rules (`GPTBot`, `ClaudeBot`, etc.), `/llms.txt`, sitemap, JSON-LD coverage |
| `domain-security-audit` | `POST /x402/v1/domain-security-audit` | `$0.017850` | IANA RDAP, DNS-over-HTTPS, TLS cert inspection, SPF/DMARC/DKIM/CAA posture, 0–100 security grade |
| `corp-entity-verify` | `POST /x402/v1/corp-entity-verify` | `$0.044625` | Unified corporate verification combining GLEIF LEI registry + SEC EDGAR filings (10-K, 10-Q, 8-K) |

---

## Quickstart

### 1. Connect any Streamable HTTP MCP Client (No API Key Needed)

```json
{
  "mcpServers": {
    "opbou": {
      "type": "streamable-http",
      "url": "https://api.oplet.nz/mcp"
    }
  }
}
```

### 2. List Tools via `curl`

```bash
curl -sS -X POST https://api.oplet.nz/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

### 3. Run a Free Preview Call (2/IP/day)

```bash
curl -sS -X POST https://api.oplet.nz/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "domain-probe",
      "arguments": { "url": "https://oplet.nz" }
    }
  }'
```

### 4. Direct x402 Micropayment Flow

An unpaid request returns `HTTP 402 Payment Required` with an x402 v2 `PAYMENT-REQUIRED` header (Base64 JSON) specifying Base Mainnet (`eip155:8453`) USDC settlement details:

```bash
curl -i -X POST https://api.oplet.nz/x402/v1/domain-probe \
  -H 'Content-Type: application/json' \
  -d '{"url": "https://oplet.nz"}'
```

Retry with a signed x402 payment header (`PAYMENT-SIGNATURE`) or pass it inline on MCP via `params._meta["x402/payment"]`.

---

## About This Repository

This repository (`danvj/opbou-mcp`) is the public documentation, quickstart, and Official MCP Registry manifest (`server.json`) for the hosted Project Opbou service at `https://api.oplet.nz`. The server implementation itself is maintained privately by [Oplet](https://oplet.nz).

- **Website:** https://oplet.nz
- **Contact:** hello@oplet.nz
- **License:** MIT (documentation & manifest files in this repository)
