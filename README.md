# Salla Performance Hub
### Operations Research & Performance Analytics Suite — Q1 2026

A fully engineered Power BI analytics solution built to diagnose operational inefficiencies across Salla's multi-tenant call center streams. The system moves beyond static reporting by using directional DAX logic to surface root causes behind SLA breaches, abandonment spikes, and agent-level performance gaps.

---

## Dashboard Preview

> Add screenshots of your Power BI dashboard pages here.

---

## Project Scope

| Dimension | Detail |
|---|---|
| **Client** | Salla Operations Review & Workforce Management Committee |
| **Period** | February 2026 – April 2026 (Q1 2026) |
| **Data Volume** | ~2,000,000 calls |
| **Architecture** | Star Schema — Backend-First DAX Framework |
| **Classification** | Internal Technical Asset |

---

## Key Results

| Metric | Achieved | Target | Status |
|---|---|---|---|
| Global Service Level (SLA) | 91.06% | ≥ 90.00% | Compliant |
| Abandon Rate | 1.32% | ≤ 5.00% | Compliant |
| Average Speed of Answer (ASA) | 14.30s | ≤ 20.00s | Compliant |

---

## Data Architecture — Star Schema

```
Dim_Calendar ──┐
Dim_Project  ──┼──► Fact_Call_Log
Dim_Agent    ──┘
```

| Table | Type | Key | Description |
|---|---|---|---|
| `Fact_Call_Log` | Fact | `Call_ID` (PK) | Atomic call-level transactions — answer velocity, abandonment flags, timestamps |
| `Dim_Calendar` | Dimension | `Date_Key` (PK) | Day, Month, Quarter hierarchy |
| `Dim_Project` | Dimension | `Project_ID` (PK) | Multi-tenant project separation (Project A, B, C) |
| `Dim_Agent` | Dimension | `Agent_ID` (PK) | Agent name and team baseline |

---

## Diagnostic Case Study — March 2026 SLA Breach

The system identified a hidden operational failure beneath the healthy quarterly average:

1. **Where?** — Project A isolated via `Project vs Company Gap` variance engine. Gap: **-1.36%** below baseline.
2. **When?** — Daily heatmap flagged **March 5th** as critical failure date. Abandon Rate spiked to **11.81%** (target: ≤5%).
3. **Why?** — Scatter plot confirmed: ASA exceeding 20s threshold directly triggered customer abandonment.
4. **Who?** — Agent benchmarking identified underperforming agents (77–78% SLA) pulling down the team average vs. top performers at 99%+.

---

## DAX Measures

All 12 production DAX measures are documented in [`DAX/measures.dax`](DAX/measures.dax).

**Core measures include:**
- `Service Level` — ratio of calls handled within threshold
- `Abandon Rate` — customer drop-off friction metric
- `ASA Measure` — average queue wait time in seconds
- `Project vs Company Gap` — micro-tenant variance engine
- Dynamic visual indicators (arrows, status labels, variance %)

---

## Salla Brand Color Scheme

| Role | HEX | Usage |
|---|---|---|
| Corporate Primary Teal | `#004D56` | Headers, KPI scores, primary chart bars |
| Interactive Turquoise | `#00ADB5` | Line trends, highlights, CTAs |
| Canvas Slate | `#F3F4F6` | Background |
| Alert Crimson | `#B91C1C` | Target breach alerts |

---

## Files

```
Salla-Performance-Hub/
├── README.md
├── PowerBI/
│   └── Salla_Performance_Hub.pbix        ← Main dashboard file
├── DAX/
│   └── measures.dax                      ← All 12 DAX measures
├── Report/
│   └── Operations_Research_Report.pdf    ← Full technical report
└── Demo/
    └── demo_video_link.txt               ← Link to demo video
```

---

## Recommendations

1. **Automated Capacity Rebalancing** — Trigger workforce alerts when Project A daily traffic deviates >10%
2. **Friction-Linked Real-Time Alerts** — Auto-route traffic to backup channels when ASA exceeds 20s
3. **Targeted Performance Coaching** — Use agent scorecards to deploy tailored training for underperformers
4. **Continuous Feedback Loops** — Embed Smart Narrative summaries into daily team lead reviews

---

*Prepared by Youssef | Q1 2026 | Salla Operations Analytics*
