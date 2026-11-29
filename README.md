# NovaCraft Studio (`@z121245017-ai`)

Independent software & security engineering studio building **21 containerized offline-first DevSecOps CLI/MCP gates** (`20/21` published `1.0.0` on Glama.ai, `16` reusable `@v1` GitHub Actions), **deterministic financial calculators**, and **protocol engineering workbenches** (MIT open source).

- **Interactive Browser Sandbox (6 Tools, Zero Upload)**: **[https://z121245017-ai.github.io/try/](https://z121245017-ai.github.io/try/)** — Test `LockShield`, `JsonSafe`, `ZeroLock`, `SeedMask`, `QrVault`, and `PdfVault + PixelVault` in browser memory (`connect-src 'none'`), with self-serve offline Pro suite checkout (`Base USDC` / `BSC USDT`).
- **Developer Portal & Live `package.json` / Lockfile Supply-Chain Scanner**: **[https://z121245017-ai.github.io/](https://z121245017-ai.github.io/)**
- **Glama Verified MCP Directory (`20/21` Live `1.0.0`)**: **[glama.ai/mcp/servers?query=z121245017-ai](https://glama.ai/mcp/servers?query=z121245017-ai)**

---

## 21 Containerized MCP Servers & GitHub Actions (`@v1`)

Zero-dependency Node.js Model Context Protocol (`stdio` / Streamable HTTP) servers with non-root Docker images and reusable `@v1` CI pull-request gates:

| # | Server | Engineering Scope | CI Gate | Links |
| :-: | :--- | :--- | :--- | :--- |
| 01 | **[`lockshield-mcp`](https://github.com/z121245017-ai/lockshield-mcp)** | Multi-lockfile (`npm`/`pnpm`/`Cargo`/`Poetry`/`uv`) SPDX `AGPL`/`SSPL`/`BUSL` & CycloneDX 1.5 SBOM auditor | `@v1` | [Repo](https://github.com/z121245017-ai/lockshield-mcp) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/lockshield-mcp) · [Try](https://z121245017-ai.github.io/try/#lockshield) |
| 02 | **[`jsonsafe-mcp`](https://github.com/z121245017-ai/jsonsafe-mcp)** | Lossless `int64`/Snowflake JSON & `.jsonl` parser, `RFC 6902` diff & 5-target (`TS`/`Zod`/`Go`/`SQL`) codegen | `@v1` | [Repo](https://github.com/z121245017-ai/jsonsafe-mcp) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/jsonsafe-mcp) · [Try](https://z121245017-ai.github.io/try/#jsonsafe) |
| 03 | **[`zerolock-mcp`](https://github.com/z121245017-ai/zerolock-mcp)** | PostgreSQL 14–17 & MySQL 8.0 DDL `ACCESS EXCLUSIVE` lock queue & table-rewrite auditor | `@v1` | [Repo](https://github.com/z121245017-ai/zerolock-mcp) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/zerolock-mcp) · [Try](https://z121245017-ai.github.io/try/#zerolock) |
| 04 | **[`seedmask-mcp`](https://github.com/z121245017-ai/seedmask-mcp)** | Deterministic HMAC-SHA256 SQL dump (`pg_dump`/`INSERT`), CSV & JSONL PII anonymizer (`Luhn`/`Mod11-2`) | `@v1` | [Repo](https://github.com/z121245017-ai/seedmask-mcp) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/seedmask-mcp) · [Try](https://z121245017-ai.github.io/try/#seedmask) |
| 05 | **[`qrvault-mcp`](https://github.com/z121245017-ai/qrvault-mcp)** | Permanent ISO/IEC 18004 QR compiler (`L`/`M`/`Q`/`H` Reed-Solomon, 300-DPI PNG/A4 SVG) & dynamic-QR ransom trap auditor | `@v1` | [Repo](https://github.com/z121245017-ai/qrvault-mcp) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/qrvault-mcp) · [Try](https://z121245017-ai.github.io/try/#qrvault) |
| 06 | **[`pdfvault-mcp`](https://github.com/z121245017-ai/pdfvault-mcp)** | Offline PDF fake-redaction detector, multi-`%%EOF` ghost revision scrubber & zero-text `%PDF-1.7` compiler | `@v1` | [Repo](https://github.com/z121245017-ai/pdfvault-mcp) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/pdfvault-mcp) · [Try](https://z121245017-ai.github.io/try/#vault-inspector) |
| 07 | **[`pixelvault-mcp`](https://github.com/z121245017-ai/pixelvault-mcp)** | Lossless binary PNG/JPEG/WebP metadata scrubber (`EXIF GPS`, uncropped thumbnails, ComfyUI, `aCropalypse`) | `@v1` | [Repo](https://github.com/z121245017-ai/pixelvault-mcp) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/pixelvault-mcp) · [Try](https://z121245017-ai.github.io/try/#vault-inspector) |
| 08 | **[`ledgerbridge-mcp`](https://github.com/z121245017-ai/ledgerbridge-mcp)** | Exact `BigInt` minor-unit bank/Alipay/WeChat reconciler, transfer deduplicator & `OFX 2.2`/`Beancount` exporter | `@v1` | [Repo](https://github.com/z121245017-ai/ledgerbridge-mcp) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/ledgerbridge-mcp) |
| 09 | **[`apishield-mcp`](https://github.com/z121245017-ai/apishield-mcp)** | OpenAPI 3.0/3.1, Swagger 2.0 & JSON payload breaking-change gate + RFC 8594 Sunset shims | `@v1` | [Repo](https://github.com/z121245017-ai/apishield-mcp) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/apishield-mcp) |
| 10 | **[`envguard-mcp`](https://github.com/z121245017-ai/envguard-mcp)** | 3-runtime `.env` parser divergence, `NEXT_PUBLIC_`/`VITE_` leak & Docker Compose drift gate | `@v1` | [Repo](https://github.com/z121245017-ai/envguard-mcp) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/envguard-mcp) |
| 11 | **[`certguard-mcp`](https://github.com/z121245017-ai/certguard-mcp)** | Offline X.509 PEM/CRT chain order, SPKI key/CSR parity & RFC 6125 wildcard SAN verifier | `@v1` | [Repo](https://github.com/z121245017-ai/certguard-mcp) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/certguard-mcp) |
| 12 | **[`cleanhar-mcp`](https://github.com/z121245017-ai/cleanhar-mcp)** | Correlation-preserving HMAC-SHA256 scrubber for HAR 1.2 captures, DevTools `curl` & JWTs | `@v1` | [Repo](https://github.com/z121245017-ai/cleanhar-mcp) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/cleanhar-mcp) |
| 13 | **[`clausediff-mcp`](https://github.com/z121245017-ai/clausediff-mcp)** | Myers `O(ND)` contract/SLA redliner, `.docx` tracked-deletion reader & Unicode spoof scanner | `@v1` | [Repo](https://github.com/z121245017-ai/clausediff-mcp) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/clausediff-mcp) |
| 14 | **[`tokendiet-mcp`](https://github.com/z121245017-ai/tokendiet-mcp)** | MCP JSON Schema token weight profiler, 9-LLM cache-cliff simulator & `AGENTS.md` budget gate | `@v1` | [Repo](https://github.com/z121245017-ai/tokendiet-mcp) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/tokendiet-mcp) |
| 15 | **[`subcraft-mcp`](https://github.com/z121245017-ai/subcraft-mcp)** | 9:16/16:9 caption reflow, NLE timecode overlap healing, bilingual FCPXML 1.9 & CPS linter | `@v1` | [Repo](https://github.com/z121245017-ai/subcraft-mcp) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/subcraft-mcp) |
| 16 | **[`postman-escape-mcp`](https://github.com/z121245017-ai/postman-escape-mcp)** | Postman v2.1 & HAR migrator to Git-native Bruno (`.bru`) and Hurl (`.hurl`) + secret gate | `@v1` | [Repo](https://github.com/z121245017-ai/postman-escape-mcp) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/postman-escape-mcp) |
| 17 | **[`forge-blastguard`](https://github.com/z121245017-ai/forge-blastguard)** | Teamwork Graph blast-radius analyzer, Tarjan SCC cycle isolator, ADR drift verifier & reviewer set-cover | CLI / Docker | [Repo](https://github.com/z121245017-ai/forge-blastguard) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/forge-blastguard) |
| 18 | **[`qnx-kev-mcp-inspector`](https://github.com/z121245017-ai/qnx-kev-mcp-inspector)** | Deterministic QNX Neutrino SDP 8.0 `.kev` IPC deadlock, priority inversion & WCET auditor | CLI / Docker | [Repo](https://github.com/z121245017-ai/qnx-kev-mcp-inspector) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/qnx-kev-mcp-inspector) |
| 19 | **[`cardspecter`](https://github.com/z121245017-ai/cardspecter)** | IBM `CP037` EBCDIC / `COMP-3` COBOL Copybook byte-layout compiler & Hollerith 80-col reader | CLI / Docker | [Repo](https://github.com/z121245017-ai/cardspecter) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/cardspecter) |
| 20 | **[`novacraft-mcp`](https://github.com/z121245017-ai/novacraft-mcp)** | Stdio & CLI MCP client bridge for Claude Desktop, Cursor, and IDE agents | CLI / Docker | [Repo](https://github.com/z121245017-ai/novacraft-mcp) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/novacraft-mcp) |
| 21 | **[`novacraft-x402-api`](https://github.com/z121245017-ai/novacraft-x402-api)** | Streamable HTTP `/mcp` (`2025-06-18`) & `v1.2.0` `x402` Base/Celo `USDC` gateway (7 paid endpoints) | Cloud Run | [Repo](https://github.com/z121245017-ai/novacraft-x402-api) · [Glama](https://glama.ai/mcp/servers/z121245017-ai/novacraft-x402-api) |

---

## Interactive Web Workbenches & Financial Calculators

| Workbench | Focus | Live App & Source |
| :--- | :--- | :--- |
| **NovaCraft 6-in-1 Interactive Sandbox (`/try/`)** | Browser-resident (`connect-src 'none'`) live sandbox for `LockShield`, `JsonSafe`, `ZeroLock`, `SeedMask`, `QrVault` & `PdfVault/PixelVault` + self-serve Pro checkout | [Live Sandbox](https://z121245017-ai.github.io/try/) · [Source](https://github.com/z121245017-ai/z121245017-ai.github.io) |
| **NovaCraft Portal & Supply-Chain Scanner** | In-browser `package.json` & lockfile `AGPL`/`SSPL`/`BUSL` + `postinstall` static auditor (`connect-src 'none'`) | [Live Portal](https://z121245017-ai.github.io/) · [Source](https://github.com/z121245017-ai/z121245017-ai.github.io) |
| **BlastGuard Change-Risk Studio** | Interactive Teamwork Graph blast-radius topology, Tarjan circular-dependency ring & ADR conformance simulator | [Live Studio](https://z121245017-ai.github.io/forge-blastguard/) · [Source](https://github.com/z121245017-ai/forge-blastguard) |
| **房贷提前还贷与现金流精算 Pro** | Equal-installment vs equal-principal prepayment schedules, LPR reset & breakeven cashflow desk | [Alipay Web App](https://jqsnsdxyin.app.weavefox.cn) |
| **CardSpecter Mainframe Studio** | Interactive IBM 029 keypunch, COBOL `REDEFINES` offset map & `COMP-3` forensic hex decoder | [Live Studio](https://z121245017-ai.github.io/cardspecter/) · [Source](https://github.com/z121245017-ai/cardspecter) |
| **QNX `.kev` Kernel Trace Inspector** | Browser visualizer for QNX 8.0 `Send/Reply` wait-for cycles, priority starvation & ISR jitter | [Live Desk](https://z121245017-ai.github.io/qnx-kev-mcp-inspector/) · [Source](https://github.com/z121245017-ai/qnx-kev-mcp-inspector) |
| **Signal Relay (`信号中继`)** | Seeded daily 60-second spatial routing & boolean logic-gate puzzle with deterministic solver | [Live App](https://z121245017-ai.github.io/signal-relay-daily/) · [Source](https://github.com/z121245017-ai/signal-relay-daily) |
| **pm-AMM Risk Desk** | Paradigm Gaussian `pm-AMM` LVR decay, exact-quote slippage & multi-outcome coherence studio | [Live Desk](https://z121245017-ai.github.io/pm-amm-risk-desk/) · [Source](https://github.com/z121245017-ai/pm-amm-risk-desk) |
| **VeilFactor ZK Invoice Desk** | Nullifier invoice double-pledge prevention, buyer concentration covenants & selective disclosure | [Live Desk](https://z121245017-ai.github.io/veilfactor/) · [Source](https://github.com/z121245017-ai/veilfactor) |
| **Celo Corridor Agent** | Mento multi-currency stablecoin FX routing (`USDm`/`EURm`/`BRLm`) with `ERC-8004` guardrails | [Live Console](https://z121245017-ai.github.io/celo-corridor-agent/) · [Source](https://github.com/z121245017-ai/celo-corridor-agent) |
| **CrossTape Desk** | ETF flow regime tracker, on-chain orderbook depth imbalance & TWAP execution risk desk | [Live Desk](https://z121245017-ai.github.io/crosstape-desk/) · [Source](https://github.com/z121245017-ai/crosstape-desk) |
| **NovaCraft Chrome MV3 Suite** | 6 local-first browser extensions (`TableSnap`, `BlurShield`, `ChatVault`, `ClipScribe`, `RedNote Guard`, `NovaGuard`) | [Directory](https://z121245017-ai.github.io/novacraft-tools/) · [Source](https://github.com/z121245017-ai/novacraft-tools) |

---

## `x402` HTTP 402 Micropayment Gateway (`v1.2.0` · 7 `Base` & `Celo` `USDC` Endpoints)

Stateless pay-per-call REST & Streamable HTTP MCP endpoints settled on `eip155:8453` (Base) and `eip155:42220` (Celo) via [`novacraft-x402-api`](https://github.com/z121245017-ai/novacraft-x402-api) (`v1.2.0`):

| Endpoint | Settlement | Capability |
| :--- | :--- | :--- |
| `GET /.well-known/x402.json` | Free | Machine-readable `x402Version: 2` service & pricing manifest |
| `POST /mcp` (`tools/list`) | Free | Streamable HTTP JSON-RPC `2025-06-18` MCP tool schema discovery |
| `POST /api/v1/solidity-triage` | `$0.05` USDC | Deterministic Solidity static vulnerability triage & remediation plan |
| `POST /api/v1/token-risk-brief` | `$0.02` USDC | DEX liquidity + GoPlus honeypot/tax token risk brief |
| `POST /api/v1/video-storyboard` | `$0.03` USDC | 4-scene product walkthrough storyboard & audio cue spec |
| `POST /api/v1/sbom-license-audit` | `$0.03` USDC | Deterministic `<5ms` multi-lockfile `AGPL`/`SSPL`/`BUSL` & `CycloneDX 1.5` SBOM audit |
| `POST /api/v1/openapi-breaking-diff` | `$0.03` USDC | Deterministic `<5ms` OpenAPI 3.x / Swagger 2.0 breaking-change & RFC 8594 `Sunset` audit |
| `POST /api/v1/ddl-lock-audit` | `$0.02` USDC | Deterministic `<5ms` PostgreSQL 14–17 & MySQL 8.0 `ACCESS EXCLUSIVE` DDL lock-queue audit |
| `POST /api/v1/bigint-json-schema` | `$0.02` USDC | Deterministic `<5ms` lossless `int64` Snowflake JSON/JSONL rounding scan & 5-target codegen |

```bash
curl -sS https://novacraft-x402-api-981337528602.us-central1.run.app/.well-known/x402.json
```
