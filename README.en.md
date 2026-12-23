[简体中文](README.md) | English

> **LiangShuYuan (量枢院) Community Contribution** · Contributor: **易斋** · Program: Cohort 2 (Legacy 2026-02) (`JUL-05`)  
> [LiangShuYuan](https://lsy.quant789.com/) is an AI quantitative research co-creation community in the PandaAI ecosystem (independent of and not subordinate to QuantSkills). Full community showcase: [quantskills/LiangShuYuan](https://github.com/quantskills/LiangShuYuan).

# A-Share Private Placement Discount & Unlock Alpha Skill

An event-driven Alpha factor research package studying the relationship between A-share private placement (定向增发) issue discount rates and post-lockup-unlock stock performance. Includes factor computation, lookahead validation, backtesting, and iterative review logs under `开发产物/`.

## Key Highlights

- Constructs private placement discount signals aligned strictly with unlock event calendars (`开发产物/scripts/factor.py`).
- Provides dedicated validation and backtest harnesses (`开发产物/scripts/validate.py`, `backtest.py`, `test.py`).
- Documents empirical review iterations and data definitions (`开发产物/references/data_guide.md`).

## Entrypoint & Repository Layout

- **Canonical Declaration**: [`SKILL.md`](SKILL.md)
- **Primary Chinese Documentation**: [`README.md`](README.md)

### Sub-module Entrypoints

- [`开发产物/SKILL.md`](开发产物/SKILL.md)

### Top-Level Files & Directories

- `开发产物/`
- `.gitignore`
- `LICENSE`
- `README.en.md`
- `README.md`
- `SKILL.md`

## Multi-Runtime Compatibility

| Runtime | Entrypoint | Notes |
|---|---|---|
| Claude Code | `SKILL.md` | Load the root declaration and inspect local docs/scripts |
| Codex | `SKILL.md` | Use root declaration and scripts for reproducible execution |
| Cursor | `SKILL.md` | Reference root declaration alongside repository workflows |
| Hermes | `SKILL.md` | Portable root declaration with explicit risk boundaries |
| OpenClaw | `SKILL.md` | Invoked by declared catalog category and workflow stage |

## Quant Risk & Methodological Boundaries

- **Data Source**: A-share private placement issuance records, lockup unlock schedules, and daily equity prices from PandaData.
- **Assumptions**: Placement pricing and unlock dates are point-in-time accurate; post-unlock excess returns are evaluated net of assumed A-share fees.
- **Parameters**: Discount rate quantiles, pre/post-unlock observation windows, liquidity filters, and rebalance horizons in `开发产物/scripts/`.
- **Limitations**: Private placement regulatory regimes (e.g., CSRC refinancing rule revisions) shift discount distributions and market reactions across cycles.
- **Risk Boundary**: Small-cap or thinly traded placement stocks carry elevated liquidity, suspension, and governance risk; research metrics do not represent live tradable returns.

## Community Project Status & Disclaimer

- **Research & Education Only**: This repository is published strictly for quantitative research and education. It **does not constitute investment advice**, a solicitation, or a guarantee of future returns.
- **Community Project**: This is an independent community contribution from LiangShuYuan member **易斋** to the QuantSkills catalog (`maintainer_type: community`, `validation_level: listed`). It does not claim official QuantSkills verification or endorsement.
- **Third-Party Data**: Any external data accessed via PandaData or public sources remains subject to the respective provider's terms of use.

## License

This repository is licensed under the [GNU General Public License v3.0 only (GPL-3.0-only)](LICENSE).
