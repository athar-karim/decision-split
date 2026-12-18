# Decision Split for Reports

A year of reports with every assumption sorted into four boxes by a three-question ownership filter, showing hidden strategic calls, needless escalations, the rework they cause and the manager's decision queue, plus a live budget with a sensitivity chart.

<p align="center">
  <a href="https://athar-karim.github.io/decision-split/"><img src="https://img.shields.io/badge/Live%20Demo-Open%20in%20browser-0D9488?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Demo"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-0F766E?style=for-the-badge" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Data-Synthetic-115E59?style=for-the-badge" alt="Data: Synthetic">
  <img src="https://img.shields.io/badge/JavaScript-No%20dependencies-134E4A?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript, no dependencies">
  <img src="https://img.shields.io/badge/Decision%20Frameworks-Portfolio-0F766E?style=for-the-badge" alt="Portfolio area: Decision Frameworks">
</p>

<p align="center">
  <a href="https://athar-karim.github.io/decision-split/"><img src="https://athar-karim.github.io/img/decision-split.png" alt="Decision Split for Reports live demo preview" width="100%"></a>
</p>
<p align="center">
  <b><a href="https://athar-karim.github.io/decision-split/">Try the Live Demo →</a></b><br>
  <sub>Runs in your browser on synthetic data · no install needed</sub>
</p>

## Why This Exists

Reports mix two kinds of assumption: technical facts an analyst should settle and business calls a manager must own. When they are mixed, analysts quietly make strategic calls and managers get pulled into technical detail, and every review round adds rework. The decision split sorts each assumption by owner before hand-in, so the analyst can finish the report "95% done" and the manager sees only the calls that are theirs.

## What It Covers

| Module | What It Shows |
| --- | --- |
| **Overview** | Calls placed with the wrong owner by month, items needing a decision, ownership by report type and days from hand-in to sign-off. |
| **This Budget** | A live next-year revenue budget with every assumption put through the three-question filter, the manager's inputs, a sensitivity chart and the one page the manager reads. |
| **Manager Queue** | Open calls by days waiting and by manager. |
| **Misplaced Calls** | Box at hand-in against box after review, the most often misplaced assumptions and what a hidden call costs. |
| **Assumption Register** | Every assumption across every report with its box at hand-in and after review. |
| **Reports** | Report-by-report view of boxes, rework and sign-off time before and after the split. |
| **Analysts and Managers** | Who places calls best and how much each analyst can finish alone. |
| **Guided Questions** | Is the analyst making my calls, am I being pulled into technical work, which decisions wait on me, where rework comes from and whether the split shortened sign-off. |

**Screens in the Demo:** Overview · This Budget · Manager Queue · Misplaced Calls · Assumption Register · Reports · Analysts and Managers · Definitions and Method

## KPIs Covered

| KPI | What It Measures |
| --- | --- |
| **Calls Placed with the Wrong Owner** | Decision calls placed with the wrong owner, tracked by month. |
| **Items Needing a Decision** | Open items that need a decision before a report can move on. |
| **Days from Hand-In to Sign-Off** | How long a report takes from hand-in to sign-off, before and after the split. |
| **Open Calls by Days Waiting** | Calls waiting in the manager queue, grouped by days waiting and by manager. |
| **Rework by Report** | Rework on each report before and after the decision split. |

## How It Works

```text
decision-split/
├── index.html         # the demo: synthetic data, calculation logic, charts and interface
├── kit/
│   ├── kit.css        # shared dashboard styles
│   └── kit.js         # shared dashboard helpers (local, no packages)
├── docs/
│   └── methodology.md # decision supported, walkthrough, data limits and technical notes
├── README.md          # this file
└── LICENSE            # MIT licence
```

- **No packages or build tools.** Data, logic and charts live in `index.html`, with shared styles and helpers in the local `kit/` folder. Keep the folder structure together.
- **Recalculates in the browser.** Changing an input or filter re-runs the logic on the page, so the method is open to inspection.
- **Built-in explanations.** The demo explains its inputs, rules and how to read each result, and flags exceptions for review. See [docs/methodology.md](docs/methodology.md) for the decision it supports, a walkthrough and its limits.
- **Only external request:** the Google Fonts stylesheet. No data is sent anywhere, and any browser storage stays local to your browser.

## Running Locally

```bash
git clone https://github.com/athar-karim/decision-split.git
cd decision-split
```

Serve the folder with any static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

There is no install or build step. All data is embedded in `index.html` and the page only needs the local `kit/` folder beside it, so opening `index.html` directly in a modern browser also works.

## Data, Methodology, and Attribution

- **Synthetic data only.** Every figure is synthetic sample data generated for this demo. The companies, clients, people and amounts are invented, and nothing describes a real employer or real results.
- **How it was built.** My idea and method; an AI coding assistant helped execute, and I refined the result against the checks. The decision split is my own framework, written in 2025 after choosing to hand over reports "95% done" rather than "perfect".
- **Methodology.** The decision this demo supports, a short walkthrough, data limits and technical notes are in [docs/methodology.md](docs/methodology.md).
- **Licence.** MIT. You can use and adapt this freely; please keep the copyright notice, which credits Athar Karim. See [LICENSE](LICENSE).

## More Systems by Athar Karim

| Repository | System | Live Demo |
| --- | --- | --- |
| [revenue-forecasting-engine](https://github.com/athar-karim/revenue-forecasting-engine) | Line-Level Revenue Forecaster | [Open](https://athar-karim.github.io/forecasting-engine/) |
| [revenue-flash-dashboard](https://github.com/athar-karim/revenue-flash-dashboard) | Monthly Revenue Flash | [Open](https://athar-karim.github.io/revenue-flash/) |
| [order-to-billing-revenue-assurance](https://github.com/athar-karim/order-to-billing-revenue-assurance) | Order to Billing Revenue Assurance Check | [Open](https://athar-karim.github.io/order-to-billing-check/) |
| [compensation-review-model](https://github.com/athar-karim/compensation-review-model) | Compensation Review Model (Hand-Built in Excel) | [Open](https://athar-karim.github.io/compensation-review/) |
| [workforce-analytics-dashboard](https://github.com/athar-karim/workforce-analytics-dashboard) | Workforce and Engagement Dashboard (Hand-Built in Excel) | [Open](https://athar-karim.github.io/workforce-dashboard/) |
| [acquisition-payback](https://github.com/athar-karim/acquisition-payback) | Acquisition Cost and Payback by Cohort | [Open](https://athar-karim.github.io/acquisition-payback/) |
| [attrition-cost](https://github.com/athar-karim/attrition-cost) | Attrition and Replacement Cost (Hand-Built in Excel) | [Open](https://athar-karim.github.io/attrition-cost/) |
| [benefits-toolkit](https://github.com/athar-karim/benefits-toolkit) | Benefits Design Toolkit (Hand-Built in Excel) | [Open](https://athar-karim.github.io/benefits-toolkit/) |
| [billing-code-and-uptake-map](https://github.com/athar-karim/billing-code-and-uptake-map) | Billing Code Tree and Uptake Map | [Open](https://athar-karim.github.io/billing-code-and-uptake-map/) |
| [c-steam-delegation](https://github.com/athar-karim/c-steam-delegation) | C-STEAM Task Delegation Kit | [Open](https://athar-karim.github.io/c-steam-delegation/) |
| [executive-summary](https://github.com/athar-karim/executive-summary) | Client Revenue Executive Summary | [Open](https://athar-karim.github.io/executive-summary/) |
| [forecast-accuracy-scorecard](https://github.com/athar-karim/forecast-accuracy-scorecard) | Forecast Accuracy Scorecard | [Open](https://athar-karim.github.io/forecast-accuracy-scorecard/) |
| [invoice-variance-commentary](https://github.com/athar-karim/invoice-variance-commentary) | Invoice Variance Commentary | [Open](https://athar-karim.github.io/invoice-variance-commentary/) |
| [key-person-capacity](https://github.com/athar-karim/key-person-capacity) | Key-Person Capacity Check | [Open](https://athar-karim.github.io/key-person-capacity/) |
| [managed-services-revenue-check](https://github.com/athar-karim/managed-services-revenue-check) | Managed-Services Revenue Check | [Open](https://athar-karim.github.io/managed-services-revenue-check/) |
| [nine-box-talent-grid](https://github.com/athar-karim/nine-box-talent-grid) | Nine-Box Talent Grid with Budget Weights | [Open](https://athar-karim.github.io/nine-box-talent-grid/) |
| [position-priority-score](https://github.com/athar-karim/position-priority-score) | Position Priority Score | [Open](https://athar-karim.github.io/position-priority-score/) |
| [price-increase-impact](https://github.com/athar-karim/price-increase-impact) | Price-Increase Impact and Letter Campaign | [Open](https://athar-karim.github.io/price-increase-impact/) |
| [problem-register](https://github.com/athar-karim/problem-register) | Problem Register | [Open](https://athar-karim.github.io/problem-register/) |
| [revenue-ambition-bridge](https://github.com/athar-karim/revenue-ambition-bridge) | Revenue Ambition Planner | [Open](https://athar-karim.github.io/revenue-ambition-bridge/) |
| [task-board](https://github.com/athar-karim/task-board) | Month-End Task Board | [Open](https://athar-karim.github.io/task-board/) |
| [athar-karim.github.io](https://github.com/athar-karim/athar-karim.github.io) | Source for the Portfolio Site and All Live Browser Demos | [Open](https://athar-karim.github.io/) |

**Full Portfolio:** [athar-karim.github.io](https://athar-karim.github.io/) (26 systems) · [CV (PDF)](https://athar-karim.github.io/Athar-Karim-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/athar-karim/) · [GitHub Profile](https://github.com/athar-karim)
