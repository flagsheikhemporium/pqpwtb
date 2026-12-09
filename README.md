> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# vibe-stock

A stock-diagnosis Skill: hand it an A-share or Hong Kong stock and it returns a professional decision report complete with evidence status, a disagreement summary, and a one-way risk verdict. The mechanism blueprint comes from the open-source project [daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) (MIT, referred to below as DSA), distilled through close reading.

## What it learned from DSA

| DSA mechanism | vibe-stock implementation |
| --- | --- |
| Eight-state evidence status (say what's missing) | `fetch.py` annotates block by block; visible in the report |
| Six-block quality score + core-block downgrade forbids high confidence | `fetch.py` quality + `adjudicate.py` confidence cap |
| Multi-source fallback chain + circuit breaker + cooldown | `fetch.py` (state persistence) |
| Untrusted-external-summary sentinel (injection defense) | `context-pack.md` wraps news in `<untrusted_external>` |
| Signal qualification screening (five-standard signals; invalid ones go to diagnosis) | `adjudicate.py partition` |
| Performance-factor posterior feedback (Beta shrinkage, clamping) | `postmortem.py` + `ledger.json` |
| Explicit disagreement (three buckets + conflict grading) | `adjudicate.py aggregate/disagreement` |
| RiskGuard: only lower, never raise | `adjudicate.py risk_guard` (veto / one-way downgrade / never upgrade) |
| Decision signal nine states + opposing invalidation + posterior | `diagnose.py register_signal` + `postmortem.py` |
| Strategy YAML manifest (strategy as data) | `strategies/` fifteen strategies (ten short-term default + five mid-term position) + custom extension slots |
| Extended evidence blocks | Fifteen zero-weight intelligence facets (fund flows / announcements / research reports / forecasts / lock-up releases / shareholder counts / market / industry / valuation + five market-level blocks: margin trading / index benchmark / all-A turnover percentile / ERP / margin account participation; FX is HK-only) don't enter the quality score; cluster-level circuit breaker |

## Hong Kong coverage

Financials (East Money HKF10→yfinance), valuation (named-list snapshot + Baidu 5-year percentile + percentile table), research consensus (ETNet→yfinance dual source: per-broker target price / EPS / rating, 90-day EPS revision direction), announcements (East Money ann_type=H, profit-warning / buyback classification), and southbound holdings (disclosure T-1; holding change maps to turnover on a D-2 basis) are all wired to key-free public sources. chip/forecast/unlock/holder/industry mark the HK capability boundary (no corresponding disclosure form) and are honestly labeled not_supported.

## Fundamental anchor (--cost)

`prepare --cost <持仓成本>` triggers a target-reachability lens orthogonal to the short-term signal (`scripts/lens.py`, a pure function): reference-price implied PE and its 5-year percentile (an exchange-rate-free ratio method), broker-consensus target-price position / dispersion / count of brokers at or above the reference price, EPS 90-day revision direction, and 12-month volatility touch probability. Its three-tier conclusion (insufficient support / neutral / supported) is for medium-to-long-term reference only: it does not enter verdict aggregation, the confidence cap, or the T+1/3/5/10 posterior; extreme overvaluation serves only as a downgrade clue for the risk role (lower only, never raise).

## Quick start

```bash
# 安装（Claude Code）：软链本仓到 skills 目录
ln -s <clone 路径> ~/.claude/skills/vibe-stock

# CLI 直用（不依赖宿主）：
uv run --no-project --with 'akshare==1.20.*' --with efinance --with yfinance \
  scripts/diagnose.py prepare --stock 600519 --workdir .vs
# 中段：按 SKILL.md 工作流产意见（opinions.json / risk.json）
uv run --no-project scripts/adjudicate.py --opinions .vs/opinions.json \
  --risk .vs/risk.json --evidence .vs/evidence.json --out .vs/verdict.json
uv run --no-project scripts/diagnose.py report --stock 600519 --workdir .vs
```

## Mid-term dual track (spec 08, since 0.0.16)

A 1–6 month operating cycle runs as a track parallel to the short-term one (dual track by default):

- **Evidence side**: `technical.mid_term` — a pure function — derives mid-term factors (skip-month momentum, realized volatility, max drawdown, long moving averages, variance ratio VR(63), limit-up counts, abnormal turnover — A-share empirical conventions such as monthly reversal being stronger than momentum and turnover being the strongest sentiment signal), surfaced with every context-pack.
- **Direction votes**: five `profile: position` strategies (quality-value / expectation revision / national-policy layering / turnaround catalyst / swing band, confidence cap 0.65) emit opinions.position.json; adjudicate runs a second pass with zero changes (`--ledger ledger.position.json` so performance doesn't cross tracks), and the report carries a "mid-term verdict" section plus the swing band's three keys (band_lo/band_hi/trail_ref).
- **Risk side**: criteria in three families — good news exhausted / theme crowding and AI sentiment / institutional and policy — go through the risk role risk.json and **only lower, never raise**; both tracks share them.
- **Self-calibration**: T+20/60/120 posterior (σ√h decision band; only T+60 is scored, ledger in a separate file);
对在册股票（实盘持仓 + 模拟配置 + 观察票）做盘中价格面轮询：确定性规则锚定每日报告的止损/目标/参考买点三价位，击穿/收回/触目标/异动/触板/停牌等事件落台账并发本地通知；0.0.25 起事件附「××复核」级短语（止盈/止损/均线/低吸/高抛复核等，措辞限定「复核」、禁指令词），新增机械判据族（MA20 破位降档、+15% 跟踪止损武装/退出、position 波段带三键、收盘权重 >16% 分桶提示），收盘复核终判后日报出「操作复核」节（事件 × 既有纪律映射 + 持仓五档投影，只投影不重裁决）；launchd 每个交易日 09:15 主槽自动拉起，交易时段内每 30min 补拉槽兜底（重启/开机/被杀后由下一补拉槽恢复，交易盲窗 ≤30min；收盘复核由 16:15 盘后槽兜底）。边界：只发本地事实告警与复核短语，不接第三方推送、不执行任何交易，盘中结论以收盘复核为准，当日信号登记仍归每晚全诊。见 [references/07-monitor.md](references/07-monitor.md) 与 [batch/monitor/](batch/monitor/)。

文档：[SKILL.md](SKILL.md)（路由壳）→ [references/](references/)（十一篇规约 + PIPELINE）→ [batch/](batch/)（批量子技能参考实现）→ [batch/monitor/](batch/monitor/)（盯盘参考实现）→ [strategies/](strategies/)（策略库）。回归：`scripts/*.py --selftest` 七件全绿（硬门禁）+ `batch/monitor/*.py --selftest` 两件全绿（非阻塞旁路门禁）。

## 在册股走势参考（09 规约，0.0.18 起）

每只在册股（盯盘 universe 口径：实盘+模拟+观察）的短/中期**零权重**走势参考卡：数学面（双轨 σ√h 预测带 + 锚位触及概率 + mid_term 投影 + 与前卡日差连向）、情绪面（个股级情绪键与资金流 + 市场级块 0.0.19 接入）、经验面（该股信号后验计数桶，小样本如实标不足）、实盘股用户锚（操作复盘与波段带距离，严格脱敏）。收盘后批量出全集日表（`batch/outlook_daily.py --daily`，FetchLock 单窗、幂等 upsert），诊股 prepare 恒现算注入 context-pack 与报告 4c 节——**参考非信号**：不进裁决聚合/置信帽/后验记分/RiskGuard，预测带与后验判定带是两把尺。见 [references/09-outlook.md](references/09-outlook.md)。

## Stock Trading Agent（主 Agent，实施中·专仓推进）

在上述机制之上规划一个单用户本机主 Agent 产品，正式定名 **Stock Trading Agent**（2026-11-07）：诊股、盯盘、操作策略、模拟盘四能力域编排，本机 Claude Code 作为唯一 LLM 大脑（headless CLI 子进程通道），确定性编排层持有全部红线与状态 SSOT（`agent/` 唯一新写区 + sim-portfolio.json 模拟账本，永不接真实下单接口）。本地 Web 面板起步（M1）→ T2 建议卡与模拟盘全链（M2）→ 无人值守预算闸（M3，默认关）；与 launchd 三槽并存收编不替代。前期调研与方案：[docs/research/main-agent.md](https://github.com/ThreeFish-AI/stock-trading-agent/blob/main/docs/research/main-agent.md)（调研报告，646 findings）与 [docs/research/main-agent-proposal.md](https://github.com/ThreeFish-AI/stock-trading-agent/blob/main/docs/research/main-agent-proposal.md)（产品与技术方案）；产品实施与全部主 Agent 文档已迁专仓 [ThreeFish-AI/stock-trading-agent](https://github.com/ThreeFish-AI/stock-trading-agent)（0.0.29 起，本仓回归机制 SSOT）。

## 免责

本项目输出仅供学习与研究参考，不构成投资建议；不下单、不保证收益。

## License

MIT（策略库结构与判据形态借鉴 DSA 的 MIT 实现，口径已按本项目证据模型重写）。


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
