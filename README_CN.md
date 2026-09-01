# earning-skill

中文 | [English](README.md)

一手资料驱动的 A/H 股财报精读。

把巴菲特式「只读一手财报」接到可调用的官方年报/中报与行情接口上，产出**带具体交易日期**的估值判断，而不是二手研报摘要。

输入 `公司名 + 报告期`，例如：`腾讯 2025年报`、`贵州茅台 最新中报`。Agent 从官方财报原文取数、从行情快照取收盘价，再写成可复核的精读报告。

> 「我从不看卖方研报，只读原始财报。」—— 李录
>
> 「我每天读 500 页。知识就是这样积累的，像复利一样。」—— 巴菲特

## 与 AI Berkshire 的关系

本仓库**参考并改编**了 [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) 的财报分析 skill（`/earnings-review`、`/earnings-team`），不是全量 fork。

只移植了财报精读两条线。行业筛选、持仓管理、买入 checklist 等不在本仓库。

| 维度 | AI Berkshire | 本项目 |
|------|--------------|--------|
| 资料来源 | IR / EDGAR / 披露易 / 巨潮，Agent 自己抓 | [agentladle-mcp](https://github.com/achuan101/agentladle-mcp) 拉官方年报/中报原文 |
| 行情与估值 | 多源网页 + 本地验算脚本 | [a-market-tx-mcp](https://github.com/achuan101/a-market-tx-mcp) 的 `tencent_quote`，强制写「截至 YYYY-MM-DD 收盘」 |
| 覆盖范围 | 美 / 港 / A / 台，含季报、电话会 | **仅 A 股、港股；仅年报与中报** |
| 验算 | `financial_rigor.py`、`report_audit.py` | 无本地脚本；skill 内核对 MCP 出处 |
| 入口 | Claude Code commands / Codex skills | `.agents/skills/` 下的 Agent skill |

## 整体架构

```
用户：公司名 + 报告期
        │
        ▼
  earnings-review 或 earnings-team
        │
        ├─ agentladle（财报）
        │     searchCompanyInfo
        │     financialKeywordSearch
        │     getFinancialReportPages
        │
        └─ a-market-mcp（行情）
              tencent_quote  ← 必须取出交易日期
        │
        ▼
  reports/{公司名}/
```

三条纪律：

1. **核心数字必须来自 MCP 原文**，并在报告中注明出处。
2. **股价 / 市值 / PE 必须写「截至 YYYY-MM-DD 收盘」**，禁止「实时」「当前」。
3. **MCP 拿不到的东西必须留白**（电话会、美股季报等），禁止编造。

## 两个 Skill

| Skill | 路径 | 何时用 | 产出 |
|-------|------|--------|------|
| `earnings-review` | [`.agents/skills/earnings-review/`](.agents/skills/earnings-review/SKILL.md) | 快速过一期财报 | 单份精读报告 |
| `earnings-team` | [`.agents/skills/earnings-team/`](.agents/skills/earnings-team/SKILL.md) | 重要公司、要深度和成文 | 四大师分报告 + 研究底稿 + 读者评审 + 公众号定稿 |

`earnings-team` 分三阶段：

1. **研究**：段永平看生意本质、巴菲特审财务质量、芒格读竞争变化、李录猎风险信号（四路并行）。
2. **合成**：Team Lead 综合四个视角，找共识与矛盾，写出研究底稿。
3. **发布**：编辑改写成公众号文章，读者评审挑毛病，Team Lead 定稿。

分析步骤、表格模板和准出规则见各自 `SKILL.md`，README 不复述全文。

## 依赖

本仓库**不托管数据服务**。跑 skill 之前，客户端必须能调到下面两个 MCP。

### 1. 财报：[agentladle-mcp](https://github.com/achuan101/agentladle-mcp)

云端 HTTP MCP。覆盖沪深 A 股与港股上市公司**近三年年报及最新中报**，小时级同步。

| 工具 | 用途 |
|------|------|
| `searchCompanyInfo` | 按公司名或代码定位 `stockCode`、`market` |
| `financialKeywordSearch` | 在年报/中报全文中检索关键财务段落 |
| `getFinancialReportPages` | 按页提取官方文本（MD&A、附注等） |

需要到 [agentladle.com](https://agentladle.com/register) 申请 API Key。无需本地安装数据服务。

### 2. 行情：[a-market-tx-mcp](https://github.com/achuan101/a-market-tx-mcp)

本地 Python MCP，走腾讯 / 新浪接口。精读链路实际用的是 `tencent_quote`。

| 工具 | 用途 |
|------|------|
| `tencent_quote` | 行情快照（收盘价、市值等）；**必须从返回中提取交易日期** |
| `tencent_kline` | 历史 K 线（本 skill 不强制） |
| `sina_stock_search` | 按关键词搜代码（本 skill 不强制） |

```bash
pip install mcp requests
```

将仓库克隆到本地后，用 `python` 启动其中的 `server.py`。

### 服务器名对照

Skill 正文按下列名字调用 MCP。上游 README 的示例名可能不同，配错会导致工具调不到。

| 数据源 | Skill 调用名（请按这个配） | 上游 README 示例名 |
|--------|----------------------------|--------------------|
| 财报 | `agentladle` | `agentladle-mcp` |
| 行情 | `a-market-mcp` | `a-market-mcp` |

### 通用 MCP 配置（Claude / Cursor 等）

把下面合并进客户端的 `mcpServers`。把 `YOUR_API_KEY_HERE` 和 `<a-market-tx-mcp 绝对路径>` 换成自己的值。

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
      "args": ["<a-market-tx-mcp 绝对路径>/server.py"]
    }
  }
}
```

Windows 上 `args` 可用反斜杠路径，例如 `"C:\\path\\to\\a-market-tx-mcp\\server.py"`。

### Grok

本仓库的 skill 放在 `.agents/skills/`，Grok 会自动发现。MCP 写在 `~/.grok/config.toml`（或项目 `.grok/config.toml`）：

```toml
[mcp_servers.agentladle]
url = "https://mcp.agentladle.com/mcp"
headers = { Authorization = "Bearer YOUR_API_KEY_HERE" }

[mcp_servers.a-market-mcp]
command = "python"
args = ["<a-market-tx-mcp 绝对路径>/server.py"]
```

配好后用 `grok mcp doctor` 确认两个服务器都能连上。

## 快速开始

1. 克隆本仓库，用支持 skill 的 Agent 客户端打开该目录。
2. 按上一节配置两个 MCP。先确认 `searchCompanyInfo` 和 `tencent_quote` 能通。
3. 调用 skill，例如：
   - `earnings-review 腾讯 2025年报`
   - `earnings-team 贵州茅台 最新中报`
4. 到 `reports/` 查看产出。

深度精读 token 消耗较高。建议先用 `earnings-review` 打通数据链路，再对重点公司跑 `earnings-team`。

## 输出物

`earnings-team` 约定目录：

```
reports/{公司名}/
├── {公司名}-earnings-{期间}.md              # 最终公众号文章（定稿）
├── {公司名}-earnings-{期间}-研究底稿.md     # 四大师合成初稿
├── {公司名}-{期间}-段永平视角.md
├── {公司名}-{期间}-巴菲特视角.md
├── {公司名}-{期间}-芒格视角.md
├── {公司名}-{期间}-李录视角.md
└── {公司名}-{期间}-读者评审.md
```

`earnings-review` 写单份精读报告，文件名形如 `{公司名}-earnings-{期间}.md`。

仓库里有一份已跑通的样例：[沐曦股份 2026 年中报](reports/沐曦股份/沐曦股份-earnings-2026h2.md)。它展示了这条链路实际会长成什么样：

- 数据基准写明一手中报；行情写明「截至 2026-08-31 收盘」。
- 四大师矩阵并存：生意改善、财务审慎、估值昂贵，而不是单一叙事。
- 结论给出超/符/低预期，以及对持有者 / 未持有者的操作方向。

样例中的价格和判断会过期，只作流程与文风参考。

## 能力边界

当前依赖 MCP 数据范围，**不支持**：

- 美股、台股
- 季报（Q1 / Q3）
- 业绩电话会、投资者日材料
- 非上市主体
- 行业筛选、组合管理、买入 checklist（见 [ai-berkshire](https://github.com/xbtlin/ai-berkshire)）

AgentLadle 提供近三年年报 + 最新中报。更早的历史对比若拉不到原文，应在报告里留白，不要用二手摘要填洞。

## 免责声明

本项目仅供学习与研究，不构成任何投资建议。样例报告中的价格、估值和操作结论会随行情与新披露失效。投资有风险，决策需谨慎，请自行完成尽职调查（DYOR）。

## 致谢

- 财报精读方法论：[xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire)
- 财报数据：[achuan101/agentladle-mcp](https://github.com/achuan101/agentladle-mcp)
- 市场数据：[achuan101/a-market-tx-mcp](https://github.com/achuan101/a-market-tx-mcp)

## License

本仓库暂未指定开源许可证。
