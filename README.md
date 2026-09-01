# earning-skill

[中文](README_CN.md) | English

Primary-source-driven in-depth financial report analysis for A-shares and H-shares (Mainland China & Hong Kong markets).

This project integrates the Warren Buffett philosophy of "only reading primary financial reports" with callable official annual/mid-year report APIs and stock market quote APIs. It produces valuation judgments **anchored to specific trading dates**, rather than relying on second-hand sell-side research summaries.

By inputting `Company Name + Reporting Period` (e.g., `Tencent 2025 Annual Report`, `Kweichow Moutai Latest Mid-Year Report`), the Agent extracts data directly from the official financial report texts and closing prices from market snapshots, synthesizing them into an auditable, in-depth research report.

> "I never read sell-side research reports. I only read primary financial reports." — Li Lu
>
> "I read 500 pages like this every day. That's how knowledge builds up, like compound interest." — Warren Buffett

## Relationship with AI Berkshire

This repository is **inspired by and adapted from** the financial report analysis skills (`/earnings-review`, `/earnings-team`) of [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire). It is not a full fork.

It only ports the in-depth financial reading workflows. Industry screening, portfolio management, and buy checklists are not included in this repository.

| Dimension | AI Berkshire | This Project |
|-----------|--------------|--------------|
| Data Sources | IR / EDGAR / HKEX / Juchao, Agent scrapes by itself | [agentladle-mcp](https://github.com/achuan101/agentladle-mcp) fetches official annual/mid-year reports |
| Quotes & Valuation | Multi-source web + Local verification scripts | `tencent_quote` from [a-market-tx-mcp](https://github.com/achuan101/a-market-tx-mcp), strictly outputting "As of YYYY-MM-DD close" |
| Coverage | US / HK / A / TW, including Q-reports & earnings calls | **Only A-shares & H-shares; Only Annual & Mid-Year reports** |
| Verification | `financial_rigor.py`, `report_audit.py` | No local scripts; Verification against MCP sources within the skill |
| Entry Point | Claude Code commands / Codex skills | Agent skills under `.agents/skills/` |

## Architecture Overview

```text
User: Company Name + Reporting Period
        │
        ▼
  earnings-review or earnings-team
        │
        ├─ agentladle (Financial Reports)
        │     searchCompanyInfo
        │     financialKeywordSearch
        │     getFinancialReportPages
        │
        └─ a-market-mcp (Market Quotes)
              tencent_quote  ← Must extract trading date
        │
        ▼
  reports/{Company Name}/
```

Three Core Rules:

1. **Core figures must come from original MCP sources**, with citations provided in the report.
2. **Stock price / Market Cap / PE must be labeled "As of YYYY-MM-DD close"**, prohibiting vague terms like "real-time" or "current".
3. **If MCP cannot fetch it, leave it blank** (e.g., earnings calls, US stock quarterlies). Fabricating data is strictly prohibited.

## Two Skills

| Skill | Path | When to Use | Output |
|-------|------|-------------|--------|
| `earnings-review` | [`.agents/skills/earnings-review/`](.agents/skills/earnings-review/SKILL.md) | Quick overview of a financial report | Single in-depth report |
| `earnings-team` | [`.agents/skills/earnings-team/`](.agents/skills/earnings-team/SKILL.md) | Important companies requiring deep, structured analysis | 4 Master Sub-reports + Draft + Reader Review + Final Published Article |

`earnings-team` consists of three stages:

1. **Research**: Duan Yongping looks at business fundamentals, Buffett audits financial quality, Munger observes competitive shifts, Li Lu hunts for risk signals (four parallel tracks).
2. **Synthesis**: A Team Lead consolidates the four perspectives, identifies consensus and contradictions, and writes the research draft.
3. **Publishing**: An editor rewrites it into a public article format, a simulated reader reviews it for flaws, and the Team Lead finalizes it.

For detailed analysis steps, table templates, and exit criteria, refer to the respective `SKILL.md`.

## Dependencies

This repository **does not host data services**. Before running the skills, the client must be able to call the following two MCP servers.

### 1. Financial Reports: [agentladle-mcp](https://github.com/achuan101/agentladle-mcp)

A Cloud HTTP MCP. It covers A-shares (Shanghai/Shenzhen) and H-shares (Hong Kong) **annual reports from the past three years and the latest mid-year reports**, with hourly syncing.

| Tool | Purpose |
|------|---------|
| `searchCompanyInfo` | Locate `stockCode` and `market` by company name or code |
| `financialKeywordSearch` | Search for key financial paragraphs within full reports |
| `getFinancialReportPages` | Extract official text page by page (MD&A, footnotes, etc.) |

You need to apply for an API Key at [agentladle.com](https://agentladle.com/register). No local data service installation is required.

### 2. Market Quotes: [a-market-tx-mcp](https://github.com/achuan101/a-market-tx-mcp)

A Local Python MCP that routes to Tencent/Sina APIs. The in-depth reading workflow strictly relies on `tencent_quote`.

| Tool | Purpose |
|------|---------|
| `tencent_quote` | Market snapshots (closing price, market cap, etc.); **Trading date must be extracted from the response** |
| `tencent_kline` | Historical K-lines (Not mandatory for this skill) |
| `sina_stock_search` | Search stock codes by keywords (Not mandatory for this skill) |

```bash
pip install mcp requests
```

After cloning the repository locally, run `server.py` using Python.

### Server Name Mapping

The skills call MCPs using specific names. If your upstream README examples differ, configure them exactly as follows to avoid failures:

| Data Source | Skill Calling Name (Use this) | Upstream README Example Name |
|-------------|-------------------------------|------------------------------|
| Financial Reports | `agentladle` | `agentladle-mcp` |
| Market Quotes | `a-market-mcp` | `a-market-mcp` |

### General MCP Configuration (Claude / Cursor, etc.)

Merge the following into your client's `mcpServers` configuration. Replace `YOUR_API_KEY_HERE` and `<Absolute path to a-market-tx-mcp>` with your actual values.

```json
{
  "mcpServers": {
    "agentladle": {
      "type": "streamableHttp",
      "url": "https://mcp.agentladle.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY_HERE"
      }
    },
    "a-market-mcp": {
      "command": "python",
      "args": ["<Absolute path to a-market-tx-mcp>/server.py"]
    }
  }
}
```

On Windows, use escaped backslashes for `args`, e.g., `"C:\\path\\to\\a-market-tx-mcp\\server.py"`.

### Grok

The skills in this repo are located under `.agents/skills/` and will be automatically discovered by Grok. Configure MCPs in `~/.grok/config.toml` (or project `.grok/config.toml`):

```toml
[mcp_servers.agentladle]
url = "https://mcp.agentladle.com/mcp"
headers = { Authorization = "Bearer YOUR_API_KEY_HERE" }

[mcp_servers.a-market-mcp]
command = "python"
args = ["<Absolute path to a-market-tx-mcp>/server.py"]
```

After configuring, run `grok mcp doctor` to ensure both servers are connected.

## Quick Start

1. Clone this repository and open the directory with a skill-supported Agent client.
2. Configure the two MCPs as described above. Verify that `searchCompanyInfo` and `tencent_quote` are working.
3. Call the skill, for example:
   - `earnings-review Tencent 2025 Annual Report`
   - `earnings-team Kweichow Moutai Latest Mid-Year Report`
4. Check the `reports/` directory for outputs.

*Note: In-depth reading consumes a significant amount of tokens. It is recommended to use `earnings-review` to test the data pipeline first before running `earnings-team` on key companies.*

## Outputs

`earnings-team` expected directory structure:

```text
reports/{Company Name}/
├── {Company Name}-earnings-{Period}.md              # Final published article
├── {Company Name}-earnings-{Period}-Draft.md        # Initial consolidated draft
├── {Company Name}-{Period}-DuanYongping.md          # Duan Yongping perspective
├── {Company Name}-{Period}-Buffett.md               # Buffett perspective
├── {Company Name}-{Period}-Munger.md                # Munger perspective
├── {Company Name}-{Period}-LiLu.md                  # Li Lu perspective
└── {Company Name}-{Period}-ReaderReview.md          # Simulated reader review
```

`earnings-review` generates a single report named `{Company Name}-earnings-{Period}.md`.

There is an executed sample in the repository: [MetaX 2026 Mid-Year Report](reports/沐曦股份/沐曦股份-earnings-2026h2.md). It demonstrates what the output actually looks like:

- Data baselines explicitly cite primary reports; quotes state "As of 2026-08-31 close".
- The 4-Master matrix coexists: Business improvement, financial prudence, expensive valuation (avoiding single narratives).
- The conclusion provides whether it beat/met/missed expectations, along with actionable directions for holders and non-holders.

*Disclaimer: Prices and judgments in the sample will become outdated; they are for workflow and writing style reference only.*

## Limitations

Currently constrained by MCP data coverage, this project **DOES NOT SUPPORT**:

- US Stocks, Taiwan Stocks
- Quarterly Reports (Q1 / Q3)
- Earnings Calls, Investor Day presentations
- Non-listed entities
- Industry screening, portfolio management, buy checklists (Refer to [ai-berkshire](https://github.com/xbtlin/ai-berkshire))

AgentLadle provides annual reports for the past 3 years + the latest mid-year reports. For earlier historical comparisons where primary texts cannot be fetched, reports should leave blanks rather than filling gaps with second-hand summaries.

## Disclaimer

This project is for learning and research purposes only and does not constitute financial or investment advice. Prices, valuations, and actionable conclusions in sample reports will become invalid as markets change and new data is disclosed. Investing carries risks; decision-making requires caution. Please Do Your Own Research (DYOR).

## Acknowledgements

- Financial analysis methodology: [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire)
- Financial Report Data: [achuan101/agentladle-mcp](https://github.com/achuan101/agentladle-mcp)
- Market Quote Data: [achuan101/a-market-tx-mcp](https://github.com/achuan101/a-market-tx-mcp)

## License

No open-source license has been specified for this repository yet.
