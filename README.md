# NEXUS CORE — Telecom Executive & NOC Telemetry Dashboard

web link: https://telconocdashboard.vercel.app/

An enterprise-grade, single-file **Telecom Operations & Network Operations Center (NOC) Executive Dashboard** built for real-time network telemetry monitoring, regional backbone node triage, and telecom unit-economics modeling.

---

## Overview

**NEXUS CORE** bridges the gap between technical core network operations (5G-SA, MPLS/SRv6, BGP peering, UPF utilization) and executive commercial KPIs (Blended ARPU, Monthly Churn in basis points, MRR, and EBITDA margin). Designed with a high-contrast dark-mode NOC aesthetic, it runs entirely client-side with zero build dependencies.

---

## Key Features

### 1. Executive Telemetry Header & KPI Cards
* **Live UTC Clock & Telemetry Stream:** Real-time UTC clock with a manual **Poll Nodes** trigger simulating SNMP/gNMI streaming telemetry updates across regional Points of Presence (PoPs).
* **Core Commercial & Network KPIs:**
  * **Blended ARPU:** Tracks Monthly Recurring Revenue per user alongside 5G tier share and postpaid ratio.
  * **Monthly Churn:** Displays overall churn rate with basis-point (`bps`) variance and voluntary vs. involuntary breakdown.
  * **Core SLA Uptime:** Monitors 30-day rolling availability (`99.994%` / 5-Nines) and packet loss.
  * **Average Core Latency:** Dynamically computes mean Round-Trip Time (RTT) across active backbone nodes with automatic `OPTIMAL` / `ELEVATED` threshold alerting.
  * **Active 5G Subscribers:** Tracks SA + NSA subscriber counts, peak traffic (`Tbps`), and active `gNodeB` sites.

### 2. Regional Backbone & Core Node Health
* **Multi-Region Topology:** Monitors six core/edge nodes (`Istanbul Core`, `Ankara Edge`, `Izmir Gateway`, `Bursa Metro`, `Antalya Hub`, and `Adana South PoP`).
* **Interactive Status Filtering:** Filter nodes instantaneously by `All`, `Healthy`, `Degraded`, or `Maintenance`.
* **Capacity & Latency Diagnostics:** Visual throughput utilization bars (`Gbps`), RTT latency readouts, active session counts, and one-click **Failover BGP** (MED adjustment) or **MPLS LSP Trace** actions.

### 3. Tariff Mix & EBITDA Margin Simulator
* **Interactive Unit Economics Modeler:** Adjust sliders in real time to model:
  * **5G Pro Tier Monthly Tariff** (`$15.00` – `$35.00`)
  * **Total Active Subscribers** (`1.80M` – `3.50M`)
  * **5G Pro Tier Penetration Mix** (`30%` – `90%`)
  * **Churn Reduction Target** (`0 bps` – `-50 bps`)
* **Financial Outputs:** Calculates Projected MRR, baseline variance, Simulated ARPU, Monthly EBITDA, EBITDA Margin %, and annualized Retained Lifetime Value (LTV).
* **Executive KPI Sync:** Commit simulated tariff and retention targets directly to the top-level Executive KPI cards.

### 4. NOC Incident & Change Control Log
* **Alarm Correlation & Severity Tagging:** Categorizes live events into `CRITICAL`, `MAJOR`, and `MAINTENANCE` tickets.
* **Triage Workflow:** Supports inline **Acknowledge** and **Resolve** state transitions with toast notifications.
* **Fault Injection:** Includes a **+ Simulate BGP Flap** control to test NOC alarm ingestion and operator response workflows.

---

## Tech Stack

* **Markup & Logic:** Semantic HTML5 & Vanilla ES6+ JavaScript (Zero external JS frameworks or build steps required)
* **Styling:** [Tailwind CSS](https://tailwindcss.com/) (via CDN) with custom NOC dark palette (`#06090f` – `#23314c`)
* **Typography:** `Inter` (UI) and `JetBrains Mono` (Telemetry metrics, node IDs, and financial readouts)

---

## Getting Started

1. Ensure `index.html` is saved in your local directory.
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox, Safari) — no local server or compilation is required.
3. *(Optional)* Serve via any static file server for internal NOC wallboard display:
   ```bash
   npx serve .
   ```

---

## Customization

* **Regional Nodes:** Edit the `regionalNodes` array in the `<script>` section of `index.html` to customize PoP names, capacity (`capacityGbps`), baseline latency, or active sessions.
* **Financial Baseline:** Update `BASELINE_MRR`, `BASE_STANDARD_ARPU`, and `fixedNetworkOpex` inside `updateSimulator()` to match your operator's specific cost structure.
