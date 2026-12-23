---
name: skill-a-share-placement-discount-alpha
description: Develop, compute, and validate an A-share private placement discount and share-unlock event-driven Alpha factor with lookahead and backtest diagnostics. Use when researching private placement discount rates and post-unlock excess return behavior.
quantSkills:
  schema_version: "2.0.0"
  organization: quantskills
  organization_url: https://github.com/quantskills
  repository: skill-a-share-placement-discount-alpha
  repository_url: https://github.com/quantskills/skill-a-share-placement-discount-alpha
  project_type: skill
  license: GPL-3.0-only
  maintainer: LiangShuYuan / 易斋
  catalog:
    category: "03"
    subcategory: 03.a-share-equity
  workflow:
    primary_stage: factor-generation
    workflow_stages:
    - data-ingestion
    - factor-generation
    - backtesting
    - evaluation
  tags:
  - a-share
  - private-placement
  - lockup-unlock
  - event-driven
  - alpha
  requires: []
  summary_zh: 构建并检验 A 股定向增发折价率与解禁事件驱动 Alpha 因子，包含验证脚本与回测分析。
  summary_en: Develops and validates an A-share private placement discount and lockup-unlock event-driven Alpha factor with backtest checks.
  status: active
  validation_level: listed
  maintainer_type: community
  platforms:
  - cursor
  - claude-code
  - codex
  - hermes
  - openclaw
  interface:
    mode: natural-language
---

# A 股定增折价解禁 Alpha (`skill-a-share-placement-discount-alpha`)

> **量枢院（LiangShuYuan）社区共创项目** · 期次：`LEGACY-2026-02` · 任务编号：`JUL-05` · 成员作者：**易斋**

## 定位与适用场景

- **中文简介**：构建并检验 A 股定向增发折价率与解禁事件驱动 Alpha 因子，包含验证脚本与回测分析。
- **English Summary**: Develops and validates an A-share private placement discount and lockup-unlock event-driven Alpha factor with backtest checks.
- **触发与适用场景**：Develop, compute, and validate an A-share private placement discount and share-unlock event-driven Alpha factor with lookahead and backtest diagnostics. Use when researching private placement discount rates and post-unlock excess return behavior.

## 仓库入口与结构

本仓库包含以下子模块/执行说明，运行时请以本根目录声明为统一入口并按需加载对应子说明：

- [`开发产物/SKILL.md`](开发产物/SKILL.md)

核心文档与证据入口：

- [`README.md`](README.md)
- [`README.en.md`](README.en.md)

主要目录：`开发产物/`

## 多端运行时兼容（5 Runtimes）

| 运行时 | 加载入口 | 说明 |
|---|---|---|
| Claude Code | 根目录 `SKILL.md` | 直接读取声明、仓库文档与脚本目录 |
| Codex | 根目录 `SKILL.md` | 作为规范入口指导任务执行与复现 |
| Cursor | 根目录 `SKILL.md` | 结合仓库规则与脚本运行研究流程 |
| Hermes | 根目录 `SKILL.md` | 便携加载并遵守下方风险边界约束 |
| OpenClaw | 根目录 `SKILL.md` | 按声明的分类与工作流阶段调用 |

## 风险边界、社区声明与开源协议

- **数据来源（Data Source）**：A-share private placement issuance records, lockup unlock schedules, and daily equity prices from PandaData.
- **核心假设（Assumptions）**：Placement pricing and unlock dates are point-in-time accurate; post-unlock excess returns are evaluated net of assumed A-share fees.
- **关键参数（Parameters）**：Discount rate quantiles, pre/post-unlock observation windows, liquidity filters, and rebalance horizons in `开发产物/scripts/`.
- **适用限制（Limitations）**：Private placement regulatory regimes (e.g., CSRC refinancing rule revisions) shift discount distributions and market reactions across cycles.
- **风险边界（Risk Boundary）**：Small-cap or thinly traded placement stocks carry elevated liquidity, suspension, and governance risk; research metrics do not represent live tradable returns.
- **研究与教育用途 / 非投资建议**：本项目仅用于量化研究与教育学习，**不构成任何投资建议**、交易推荐或收益承诺；历史回测与样本分析不代表未来表现。
- **社区项目声明**：本项目为量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **易斋** 贡献的 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：[GNU GPL-3.0-only](LICENSE)
