# 02 · Roadmap

Phases come from the milestones already used in the issue titles (M1–M5) and from #49. Each gate is the acceptance criteria already written in those issues; nothing here adds new criteria. Q1 was decided 2026-12-01: `vonwqj` merges first, then `v4` is reconciled. The phase after P6 is still to be agreed (Q3).

## Phases

| ID | Phase | What | Gate (phase is done when) | Depends on | Status |
|---|---|---|---|---|---|
| P1 | M1 · One strategy through every layer | Scaffold, Compounder backtest, demo pass → approve → fill, Overview/Approvals, History, Strategy detail, Settings, screening, draft backtest (#23–#31) | Acceptance criteria of #23–#31 | — | **Done except #29.** Risk limits aren't shown; the kill switch is demo only |
| P2 | M2 · Five strategies and evaluation | Harvester, Trend Follower, Breakout, Dip-Buyer, calibration, metrics, correlation (#32–#38) | Each strategy backtests from the CLI *and* produces real demo pending signals that execute (#32–#35); #36–#38 criteria | P1 | **Partial.** #32 and #36–#38 done; #33–#35 open |
| P3 | M3 · Notifications | Web Push on Android, iOS deep link, email links, digest (#39–#42) | #39/#40 verified on a real device; #41/#42 criteria | P1 | **Partial.** #41 and #42 done; #39/#40 need a device |
| P4 | M4 · Manual book and ask | Reconciliation, position commentary, ask (#43–#45) | #43–#45 criteria | P1 | **Built, not closed** (Q16) |
| P5 | M5 · Polish | Per-Book P&L, mobile pass, research tier (#46–#48) | #46–#48 criteria (Playwright at 375px for #47) | P2, P4 | **Partial.** #46 and #48 built; #47 not done |
| P6 | Exit enforcement (#49) | A shared exit layer on its own schedule, shipped in dry-run mode first; then remove strategy self-enforcement (#60) | #49 criteria; #60 only after every `Environment` holding positions runs **live** enforcement | Q10 | **Built on `vonwqj`; merge decided 2026-12-01 (Q1).** #60 deliberately not started |
| P? | Next phase | Not decided. Candidates: `v4`'s "Phase 0: Foundation" (budget, sizing, pause/halt, notifications; its exit enforcer is already covered by P6) and `vonwqj`'s strategy rework (ADR-0023/0025) | **Open (Q3, Q11)** | P6 | Proposed on branches only |
| Live | First real-money trade | A strategy set to `live-enabled` by hand, live trading gate on | **Open (Q19).** No agreed promotion bar on `main` | R1–R8 handled; Q19 | Not started (A1, Q4) |

## Diagram

```mermaid
flowchart LR
  P1["P1 · M1 one strategy<br/>done except #29"]:::done --> P2["P2 · M2 five strategies<br/>partial"]:::part
  P1 --> P3["P3 · M3 notifications<br/>partial"]:::part
  P1 --> P4["P4 · M4 manual book + ask<br/>built, issues open"]:::part
  P2 --> P5["P5 · M5 polish<br/>partial"]:::part
  P4 --> P5
  P1 --> P6["P6 · exit enforcement #49<br/>on vonwqj, merge decided"]:::branch
  P6 --> P60["#60 remove self-enforced exits<br/>blocked on live enforcement"]:::blocked
  P6 --> PX["Next phase<br/>Q3/Q11: v4 Phase 0 or vonwqj rework?"]:::open
  PX --> LIVE["First live trade<br/>gate: Q19"]:::open

  classDef done fill:#d7f5dd,stroke:#2e7d32,color:#000
  classDef part fill:#fff4cc,stroke:#b58900,color:#000
  classDef branch fill:#e3ecff,stroke:#3559c7,color:#000
  classDef blocked fill:#ffe0e0,stroke:#c62828,color:#000
  classDef open fill:#eeeeee,stroke:#777,stroke-dasharray:4 3,color:#000
```

## Next steps

1. Set `LOOM_API_KEY` and the login password in Secret Manager and Vercel, then merge `vonwqj` into `main`. This lands P6 (dry run) and ADR-0017.
2. Run [05](05-first-build.md): the site login (S1), recording orders first (S2), turning on exit enforcement (S3, needs Q10), and valuation (S4, needs Q8/Q9).
3. Reconcile `v4` into `main` (Q3) and settle the roster (Q11). That defines P?.
4. Close or re-scope the stale issues (Q16) so that "what's left" in [04](04-features.md) matches the tracker.
