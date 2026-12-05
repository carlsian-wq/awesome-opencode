---
title: >-
  OpenCode resources for trading bots, closed-trade analysis, and network
  engineering
tags:
  - awesome-opencode
  - opencode
  - trading
  - network-engineering
  - mcp
  - recommendations
lifecycle: permanent
createdAt: '2026-12-05T20:45:50.130Z'
updatedAt: '2026-12-05T20:45:50.130Z'
role: reference
alwaysLoad: true
project: github-com-awesome-opencode-awesome-opencode
projectName: awesome-opencode
memoryVersion: 1
---
# OpenCode resources for trading bots, closed-trade analysis, and network engineering

The transferable session report is saved as OCRESOURCES.md in the awesome-opencode repository root. Research date: 2026-12-05. Findings are documentation/repository checks, not runtime benchmarks.

## Official OpenCode V2 capabilities to prioritize

1. MCP servers: <https://opencode.ai/docs/mcp-servers/> — connect local and remote domain tools.
2. Skills: <https://opencode.ai/docs/skills/> — reusable trading-bot review, closed-trade review, network-change review, and packet-investigation workflows.
3. Agents and permissions: <https://opencode.ai/docs/agents/> and <https://opencode.ai/docs/permissions/> — restricted read-only analysts and reviewers.
4. Commands and snapshots: <https://opencode.ai/docs/commands/> and <https://opencode.ai/docs/snapshots/> — reusable review commands and undo for agent edits.
5. Plugins and current build APIs: <https://opencode.ai/docs/build/plugins/> and <https://opencode.ai/docs/build/> — use only when skills and MCP are insufficient.

The registry's standalone JavaScript and Python SDK links returned 404 during review, and anomalyco/opencode-sdk-go is archived. Use <https://github.com/anomalyco/opencode> and current V2 build docs instead.

## Registry shortlist for general coding

The initial ranked shortlist was Superpowers, Rehydra, SonarQube, LWC, AIDevOps, agenttrace, and OrcaReplay. Start with Superpowers plus Rehydra; add SonarQube for deterministic quality/security checks and LWC for durable project knowledge. AIDevOps is broad and heavyweight. agenttrace analyzes OpenCode sessions, not trades. OrcaReplay is specialized forensic replay and not a sandbox.

## Trading and closed-trade recommendations

1. MaverickMCP — <https://github.com/wshobson/maverick-mcp> — explicit OpenCode setup; best general local trading research addition: Yahoo Finance data, technical analysis, portfolio/P&L tracking, local journal, optional Python backtesting. No order execution.
2. OpenTraderWorld — <https://github.com/G-OTW/OpenTraderWorld> — generic self-hosted MCP; best general closed-trade workspace: journal, equity curve, win rate, R-multiples, behavioral analysis, backtesting, portfolios and charts. Docker-based, MCP opt-in, FSL-1.1-MIT license.
3. Vibe-Trading — <https://github.com/HKUDS/Vibe-Trading> — generic MCP/API; broad trading-agent research/backtesting platform, not a lightweight plugin or universal broker-statement reconciler.
4. ZEUS Options Terminal — <https://github.com/jackson-cmd/zeus-options-terminal> — generic self-hosted MCP; best for options, broker CSV imports, Greeks, risk, P/L, paper trading and journal. PolyForm Noncommercial license.
5. mt5-trader — <https://github.com/LoveThisGameNot1/mt5-trader> — explicit OpenCode config and skills; Windows/MT5 only, early-stage, execution-capable. Demo accounts only initially.
6. Valet — <https://github.com/pedrobraiti/agentic-trading-mcp> — generic MCP for IBKR/CCXT, paper-first but live-capable; early-stage.

Narrower journal alternatives: Journalit <https://github.com/Cursivez/journalit> for Obsidian users, and ValuEdge MCP <https://github.com/kkfir13/valuedge-mcp> for hosted closed-trade analysis.

Correction to the initial registry-only conclusion: turnkey closed-trade analytics exists outside the registry through generic MCP. The remaining gap is an OpenCode-native, entirely local, universal arbitrary-broker CSV to reconciled executions/closed trades to fees/FX-aware expectancy, drawdown and strategy attribution workflow. A custom skill plus deterministic Python importer is still the cleanest solution for that exact requirement. Backtests are not reconciled real trading performance.

## Network-engineering recommendations

None of these projects explicitly documents OpenCode support; treat them as generic MCP candidates and smoke-test connections and tool calls.

1. NetBox Labs NetBox MCP Server — <https://github.com/netboxlabs/netbox-mcp-server> — safest read-only starting point for inventory/IPAM, prefix discovery and changelog/audit investigation. Use a read-only token and authenticated TLS remote HTTP.
2. Wireshark MCP — <https://github.com/bx33661/Wireshark-MCP> — best packet-analysis candidate using real tshark with evidence-linked findings. PCAPs can contain credentials; keep local and restrict access/retention.
3. pyATS MCP — <https://github.com/automateyournetwork/pyATS_MCP> — broad device operations and testing across Cisco, Arista EOS and Junos; experimental, Streamable HTTP only, can modify devices. Start lab-only/read-only.
4. Cisco Modeling Labs MCP — <https://github.com/xorrkaz/cml-mcp> — test changes and reproduce faults in CML before production; requires CML 2.9+, can destroy labs/administer users, use least-privilege lab account.
5. junos-mcp — <https://github.com/shigechika/junos-mcp> — Junos facts, NETCONF, diffs, RSI/SCF, upgrades and config pushes with dry-run/commit-confirmed safeguards. Low adoption; lab validation and out-of-band recovery required.

Nautobot alternative: <https://github.com/kvncampos/nautobot_mcp> — dynamic API permits writes and appears less mature than the NetBox option.

Networking gaps remain for dedicated SNMP, syslog, NetFlow/IPFIX, gNMI telemetry, Zeek, Nornir, NAPALM, Batfish, formal multi-vendor compliance/pre-post verification, and mature Arista CloudVision support.

## Recommended adoption order

1. Trading-bot development: MaverickMCP + Superpowers + SonarQube; execution disabled.
2. Closed-trade analysis: OpenTraderWorld, or ZEUS for options; otherwise custom local CSV-import skill.
3. Network assistance: NetBox MCP + Wireshark MCP read-only.
4. Device validation: pyATS MCP + CML MCP in a lab.
5. All domains: Rehydra, restrictive permissions, read-only credentials, human approval for trades and device changes.
