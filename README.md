# 💚 MoneyMind — Financial Command Center

> **Your all-in-one personal finance dashboard.** Track investments, manage loans, monitor your net worth, and visualize your financial journey — all in a single, beautiful, offline-first HTML file.

---

## ✨ Features

| Module | What it does |
|---|---|
| 👤 **Profile & Budget** | Set your name and monthly investment budget; track salary history over time |
| 💎 **Net Worth** | Live snapshot of total assets minus liabilities with a breakdown card |
| 📈 **Investments** | Track FDs, RDs, and Savings; check off monthly contributions; see maturity timelines |
| 🏦 **EMIs & Loans** | Log loans with EMI amounts and tenure; mark monthly payments via a visual grid |
| 🏠 **Assets** | Record physical assets (property, vehicles, gold) and their current value |
| 📊 **Yearly Record** | Year-by-year summary with a comparative bar chart (Invested / EMI Paid / Matured) |

---

## 🚀 Getting Started

**No installation. No server. No account.**

1. Download `index.html`
2. Open it in any modern browser (Chrome, Firefox, Edge, Safari)
3. Enter your name and monthly investment budget
4. Start adding your investments, EMIs, and assets

If you want to try the live demo, click on Open MoneyMind at the bottom of this page.

That's it. Everything is saved locally in your browser's `localStorage`.

---

## 📦 Investment Types Supported

- **FD** — Fixed Deposit (lump-sum, fixed tenure, compound interest)
- **RD** — Recurring Deposit (monthly contributions tracked individually)
- **Savings** — General savings or other financial instruments

Each investment shows:
- Principal amount & interest rate
- Maturity date & projected return
- A 12-month visual checkbox grid for contribution tracking
- Progress bar toward completion

---

## 💳 EMI Tracker

Track any kind of loan — home, car, personal, or gold:

- Log EMI amount, tenure (months), and start date
- Optionally link to an asset (e.g. *"3BHK Flat, Bengaluru"*)
- Check off each monthly payment on a visual month grid
- See total paid vs remaining balance at a glance

---

## 📊 Yearly Record

The **Yearly Record** page gives you a historical, year-by-year view of:

- 💙 Total **Invested** that year
- ❤️ Total **EMI Paid** that year
- 💛 Total **Matured** returns received that year

Collapsible year sections list every active investment and loan, plus a bar chart comparing all years side-by-side.

---

## 🗄️ Data & Privacy

> **All data stays on your device.**

- Stored in `localStorage` under the key `MoneyMind_v5`
- Nothing is sent to any server — there are no servers
- Works fully offline after the first load (only Google Fonts & Chart.js load from CDN)

### Backup & Reset

| Action | How |
|---|---|
| **Backup** | Open DevTools → Application → Local Storage → copy the value of `MoneyMind_v5` |
| **Reset** | Click the **Reset App** button in the sidebar (double-confirmed) |

> ⚠️ Clearing browser data or site storage will erase your MoneyMind data permanently.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Vanilla HTML + CSS + JavaScript (zero build step) |
| Charts | [Chart.js](https://www.chartjs.org/) via CDN |
| Fonts | [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) + [Outfit](https://fonts.google.com/specimen/Outfit) via Google Fonts |
| Storage | Browser `localStorage` |
| Dependencies | **None** to install |

---

## 📱 Responsive Design

MoneyMind is fully responsive:

- **Desktop** — Fixed sidebar, multi-column card grids
- **Tablet** — Collapsible sidebar via hamburger menu, 2-column layouts
- **Mobile** — Single-column layout, compact month grids, touch-friendly controls

---

## 🧮 Financial Calculations

### FD Maturity Formula
```
Maturity = Principal × (1 + Rate/100)^(Tenure/12)
```

### RD Maturity Formula
```
Maturity = Σ [Monthly Deposit × (1 + Rate/1200)^(months remaining)]
```

### Net Worth
```
Net Worth = Investment Values (current) + Asset Values − Outstanding Loan Balances
```

---

## 🎨 UI Highlights

- **Dark theme** with radial ambient glows (green · blue · red)
- Color-coded modules: green = investments, red = EMIs, gold = assets
- Animated page transitions and hover effects
- Toast notifications for all actions
- Month-grid checkboxes with sequential unlock (RDs only allow checking the next due month)

---

## 🔮 Roadmap Ideas

- [ ] Export data to CSV / JSON
- [ ] Import/restore from backup file
- [ ] Mutual fund & stock portfolio tracker
- [ ] SIP calculator
- [ ] Goal-based savings planner
- [ ] PWA support for offline install

---

## 📄 License

This project is a single self-contained HTML file — free to use, modify, and share for personal use.

---

<div align="center">

Made with 💚 for personal financial clarity.

**[Open MoneyMind →](https://darkdevil1613.github.io/MoneyMind/)**

</div>
