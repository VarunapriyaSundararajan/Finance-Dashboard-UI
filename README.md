# Aurum — Finance Dashboard (React + Tailwind)

A complete personal finance dashboard rebuilt with **React 18** and **Tailwind CSS**, served as a single zero-build HTML file.

## Stack

| Layer | Library | Version |
|-------|---------|---------|
| UI Framework | React | 18 (CDN) |
| Styling | Tailwind CSS | CDN with custom config |
| Charts | Chart.js | 4.4 |
| Transpiler | Babel Standalone | CDN |
| Fonts | Playfair Display + Outfit | Google Fonts |

> No npm, no build step. Open `index.html` in any modern browser.

---

## Running

```bash
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux

# or serve it:
npx serve .
python3 -m http.server 8080
```

---

## React Architecture

### Component Tree

```
App
├── Sidebar            — nav, role selector
├── Topbar             — title, theme toggle, export
├── OverviewPage
│   ├── SummaryCard × 4
│   ├── LineChart      — Chart.js (balance trend)
│   ├── DoughnutChart  — Chart.js (spending by category)
│   └── Monthly grid
├── TransactionsPage
│   ├── Filters bar (search, category, type, month)
│   ├── Sortable table
│   └── Pagination
├── InsightsPage
│   ├── Insight cards × 6
│   ├── Spending bars
│   └── BarChart       — Chart.js (income vs expenses)
├── Modal              — add/edit form
└── Toast              — notification stack
```

### State Management

All state lives in the root `App` component using `useState` and `useMemo`:

```js
const [transactions, setTransactions] = useState(...)  // core data
const [role, setRole]                 = useState(...)  // viewer | admin
const [dark, setDark]                 = useState(...)  // theme
const [page, setPage]                 = useState(...)  // active route
const [modal, setModal]               = useState(...)  // add/edit modal
const [toasts, setToasts]             = useState(...)  // notifications
```

Filtered/sorted transactions are computed with `useMemo` for performance. No Context or Redux needed at this scope.

### Persistence
Transactions auto-save to `localStorage` via a `useEffect` on every change. Loaded on mount.

---

## Features

| Feature | Detail |
|---------|--------|
| Overview page | 4 KPI cards, line chart, doughnut chart, monthly grid |
| Transactions | Search, 4 filters, 5 sortable columns, pagination |
| Insights | 6 insight cards, category bars, income/expense bar chart |
| RBAC | Viewer (read-only) / Admin (add, edit, delete, export CSV) |
| Dark/Light mode | Toggle in topbar, charts re-render automatically |
| localStorage | Data persists across page refreshes |
| CSV Export | Admin-only, downloads all transactions |
| Responsive | Mobile sidebar drawer, adaptive grids |
| Toast alerts | Non-blocking feedback for all actions |
| Tailwind config | Custom `ink` + `gold` color scales, custom fonts, keyframe animations |

---

## Design

**Aesthetic:** Dark luxury editorial — deep `ink-900/950` backgrounds with warm `gold-400/500` accents. Playfair Display serif for display numbers and headings; Outfit for all UI text.
