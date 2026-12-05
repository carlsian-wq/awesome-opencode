# OCRESOURCES.md — awesome-opencode curated addon recommendations

*Generated from session 2026-12-05 — verified via upstream docs and web research. For the coding computer not using OneDrive.*

---

## 1. Official OpenCode V2 capabilities (use these first)

| Priority | Capability | Docs | Why it helps |
|---|---|---|---|
| **1** | **MCP servers** | <https://opencode.ai/docs/mcp-servers/> | Connect OpenCode to trading, journal, NetBox, packet-analysis, device tools |
| **2** | **Skills** | <https://opencode.ai/docs/skills/> | Reusable workflows for trading-bot review, closed-trade reports, network incident investigation, pre/post-change validation |
| **3** | **Custom agents + permissions** | <https://opencode.ai/docs/agents/> <https://opencode.ai/docs/permissions/> | Restricted agents (read-only trade analyst, network-change reviewer, trading-bot test reviewer) with shell/external-write restrictions |
| **4** | **Commands + snapshots** | <https://opencode.ai/docs/commands/> <https://opencode.ai/docs/snapshots/> | Shortcuts like `/trade-review`, `/strategy-review`, `/change-review`; snapshots provide undo for agent edits |
| **5** | **Plugins & SDK/client APIs** | <https://opencode.ai/docs/build/plugins/> <https://opencode.ai/docs/build/> | Only when skills+MCP are insufficient (custom safety hooks, embedded trade-analysis dashboard) |

### Suggested custom skills to create
- `trading-bot-review` — test order sizing, duplicate-order prevention, partial fills, reconnects, rate limits, fees, clock drift, kill-switch
- `closed-trade-review` — import executions, reconcile fees/partial fills, calculate expectancy, profit factor, avg R, drawdown, results by strategy
- `network-change-review` — compare intended vs actual config, syntax/policy checks, pre/post evidence, rollback plan required
- `packet-investigation` — hypothesis from logs → packet evidence → confirmed findings vs conjecture

### Registry link problem
- Standalone **JS/Python SDK links in the catalog are 404**  
- `anomalyco/opencode-sdk-go` is **archived**  
- Use the [current OpenCode repo](https://github.com/anomalyco/opencode) and [V2 build docs](https://opencode.ai/docs/build/) instead

---

## 2. Trading and closed-trade additions

| # | Project | Compatibility | Best for | Caveats |
|---|---|---|---|---|
| **1** | [MaverickMCP](https://github.com/wshobson/maverick-mcp) | **Explicit OpenCode** local MCP | General trading-bot research: Yahoo data, technical analysis, portfolio/P&L, local journal, optional Python backtesting | No order execution; Yahoo coverage varies; optional deps for research/backtest |
| **2** | [OpenTraderWorld](https://github.com/G-OTW/OpenTraderWorld) | **Generic MCP** self-hosted | Best closed-trade workspace: journal, equity curve, win rate, R-multiples, behavioral analysis, backtesting, portfolios, charts | Heavy Docker app; MCP opt-in; **FSL-1.1-MIT** license |
| **3** | [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | **Generic MCP/API** | Full trading-agent research platform (backtesting, agent dev) | Large platform; not a lightweight plugin or universal broker-statement reconciler |
| **4** | [ZEUS Options Terminal](https://github.com/jackson-cmd/zeus-options-terminal) | **Generic MCP** self-hosted | Multi-leg options: CSV uploads, tastytrade/Alpaca/Public, Greeks, P/L, risk, paper trading, journal | Options-focused; **PolyForm Noncommercial** license |
| **5** | [mt5-trader](https://github.com/LoveThisGameNot1/mt5-trader) | **Explicit OpenCode** config + 8 skills | MT5 execution engineering: sizing, stops, reconciliation, deal history, risk kernel | **Windows + MT5 only**; early; demo only initially |
| **6** | [Valet](https://github.com/pedrobraiti/agentic-trading-mcp) | **Generic MCP** | IBKR/CCXT execution plumbing: quotes, balances, positions, buy/sell, stops, shared journal | Early; live-capable; IBKR needs daily browser login |

**Other journal alternatives** — [Journalit](https://github.com/Cursivez/journalit) (Obsidian + hosted MCP, 100 calls/mo free), [ValuEdge MCP](https://github.com/kkfir13/valuedge-mcp) (hosted closed-trade API, OAuth, plan limits).

### Remaining trading gap
No **OpenCode-native, entirely local, universal** plugin for:
```text
arbitrary broker CSV → reconciled executions/closed trades → fees & FX handling
→ expectancy, drawdown, strategy attribution
```
A custom skill + small deterministic Python importer remains the cleanest solution. Backtest results ≠ reconciled real performance.

---

## 3. Network-engineering additions

*None explicitly document OpenCode support — all are generic MCP candidates requiring an OpenCode connection + tool-call smoke test.*

| # | Project | Compatibility | Best for | Safety notes |
|---|---|---|---|---|
| **1** | [NetBox Labs NetBox MCP](https://github.com/netboxlabs/netbox-mcp-server) | Generic MCP (stdio+HTTP) | Safe read-only start: inventory/IPAM queries, prefix discovery, changelog/audit | Use read-only NetBox token; auth + TLS for remote HTTP |
| **2** | [Wireshark MCP](https://github.com/bx33661/Wireshark-MCP) | Generic MCP (stdio) | Packet analysis with real `tshark`, protocol/TCP/DNS, evidence-linked findings, large-capture support | PCAPs contain credentials — keep local, restrict FS access & retention |
| **3** | [pyATS MCP](https://github.com/automateyournetwork/pyATS_MCP) | Generic MCP (Streamable HTTP only) | Broad device ops: parsed shows, Genie learn/diff, testing, config with rollback, fleet ops, REST/RESTCONF; Cisco, Arista EOS, Junos | **Experimental**; can modify devices — lab-only/read-only first; bearer auth + HTTPS |
| **4** | [Cisco Modeling Labs MCP](https://github.com/xorrkaz/cml-mcp) | Generic MCP (stdio+HTTP) | Test changes pre-prod: create/inspect CML labs, device commands via pyATS, link conditioning, packet capture | Can destroy labs/admin users — dedicated least-priv lab account |
| **5** | [junos-mcp](https://github.com/shigechika/junos-mcp) | Generic MCP (stdio) | Junos-specific: facts, NETCONF, config diffs, RSI/SCF, upgrades, config pushes with commit-confirmed + rollback | Very low adoption; keep out-of-band recovery; lab first |

*Alternative if you use Nautobot:* [Nautobot MCP Server](https://github.com/kvncampos/nautobot_mcp) — dynamic API permits writes, less mature than NetBox option.

### Remaining networking gaps
- No strong SNMP, syslog, NetFlow/IPFIX, gNMI telemetry, or Zeek candidates
- No Nornir, NAPALM, or Batfish integration
- No formal multi-vendor config compliance / pre-post change verification
- No mature Arista CloudVision integration

---

## 4. Recommended adoption order

1. **Trading-bot development** — MaverickMCP + Superpowers + SonarQube; keep execution disabled
2. **Closed-trade analysis** — OpenTraderWorld, or ZEUS for options; otherwise build local CSV-import skill
3. **Network assistance** — NetBox MCP + Wireshark MCP (read-only)
4. **Device validation** — pyATS MCP + CML MCP in lab
5. **Across all domains** — Rehydra, restrictive OpenCode permissions, read-only credentials, human approval for trades/device changes

---

## 5. Memory tags for future recall
`awesome-opencode`, `OpenCode`, `trading`, `network-engineering`, `MCP`, `closed-trade-analysis`, `agent-skills`, `recommendations`

*All findings based on current project documentation and repository metadata, not installation/runtime benchmarking.*