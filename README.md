# RUNWAY — See the consequence before you spend

**RUNWAY is a personal finance decision simulator that helps people understand the impact of a spending choice before making it.**

Instead of only showing where money went, RUNWAY lets users model what could happen next: simulate a purchase, compare alternative scenarios, inspect the downstream effects, and commit a decision only when ready.

> **Core idea:** Track → Simulate → Compare → Understand the domino effect → Decide.

## Why RUNWAY?

A conventional budget dashboard explains past spending. RUNWAY focuses on the decision in front of you.

The simulator compares four possible futures:

- **Buy now** — see the impact of making the purchase today.
- **Spend less** — explore a lower-cost alternative.
- **Wait 2 days** — understand the effect of delaying the purchase.
- **Skip** — compare the outcome if the purchase is avoided.

Each scenario shows how the decision can affect balance, safe-to-spend, forecast, financial runway, health, and risk.

## Features

| Area | What it does |
| --- | --- |
| **Overview** | Current balance, safe-to-spend, forecast, runway, health, risk, 30-day timeline, and transaction preview |
| **Simulator** | Deterministic simulations, before/after results, scenario comparisons, and domino-effect metrics |
| **Money** | Add or delete income and expenses, view category breakdowns, and manage the transaction ledger |
| **Goals** | Create savings goals and track the remaining amount and required daily pace |
| **Commitments** | Track upcoming fixed costs and add or remove commitments |
| **Insights** | Understand rule-based financial health signals and recovery ideas |

## What makes the simulator different?

### Decision Impact Profile

A simulation summarizes the magnitude of a decision through forecast, runway, and risk changes. It helps make the trade-offs visible rather than hiding them behind a single budget number.

### Domino Effect

The selected scenario is presented as **Before → Decision → After**, then traced through six downstream consequences. The goal is to make the impact of a choice understandable at a glance.

### Explainable financial calculations

The financial engine is deterministic: the same input state produces the same output. Core calculations live in pure functions under `src/engine`, separate from the UI and state store.

A simulation works on a cloned state. It does not change persisted data unless the user explicitly commits the scenario.

## Tech stack

- **Frontend:** React 18, TypeScript, Vite
- **Styling:** Tailwind CSS and a custom responsive design system
- **State management:** Zustand
- **Persistence:** Browser localStorage
- **Visualizations:** SVG/CSS charts and Recharts
- **Icons:** Lucide React
- **Motion:** Motion

## Run locally

### Prerequisites

- Node.js
- npm

### Setup

```bash
git clone https://github.com/Utsav-Y/runway-finance-simulator.git
cd runway-finance-simulator
npm install
npm run dev
```

Vite prints the local development URL in the terminal.

### Quality checks and production build

```bash
npm run typecheck
npm run build
npm run preview
```

## Project structure

```text
src/
├── components/   Reusable UI primitives and decision-story components
├── data/         Seed challenge data
├── engine/       Financial calculations, simulation, and recovery rules
├── pages/        Feature-level page components
├── store/        Zustand state and localStorage persistence
├── types/        Shared domain types
└── App.tsx       Workspace shell and page-level lazy loading
```

Business calculations are kept in `src/engine`. Pages consume derived metrics rather than duplicating financial formulas, while the store manages application state and persistence.

## Financial model

The model uses transparent, deterministic calculations:

- **Balance:** starting budget + income − completed expenses.
- **Safe-to-spend:** current balance − upcoming commitments − remaining goal reserve, distributed across the remaining days.
- **Forecast:** current position projected forward using observed spending pace and future fixed or planned obligations.
- **Runway:** spendable balance divided by average daily spend, with zero-spend and negative cases handled safely.
- **Risk:** weighted signals from forecast, runway, commitment load, and goal pressure.
- **Health:** a rule-based view of budget stability, spending control, savings progress, commitment load, and emergency buffer.

Goal progress is tracked as a separate earmarked target; current goal savings are not subtracted from the balance a second time. Upcoming commitments and remaining goal targets reduce safe-to-spend.

The project does not require an external API or AI service to calculate results. Challenge state is stored locally in the browser under `runway-finance-state`. Use **Reset demo data** to restore the seeded Day 12 challenge.

## Responsive design and accessibility

- Desktop sidebar navigation, compact tablet layout, and mobile bottom navigation.
- Dense ledger rows adapt into stacked transaction cards on narrow screens.
- Simulator panels, forms, and scenario options adapt to smaller viewports.
- Semantic buttons and labeled form controls.
- Visible `:focus-visible` indicators and appropriate ARIA state/live-region semantics.
- Reduced-motion media support and mobile layouts designed to avoid horizontal page scrolling.

## Project background

RUNWAY was built for the **PROMPT RUN** 6-hour web development hackathon. Its product thesis is simple: help users see the consequences of a financial decision before they spend.

## Disclaimer

RUNWAY is an educational planning tool. Its projections are estimates based on the data entered and the application's rules; they are not financial advice.

---

**RUNWAY — See the consequence before you spend.**
