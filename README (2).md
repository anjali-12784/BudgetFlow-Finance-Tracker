# 💰 BudgetFlow

> **Hackathon Project — HackFest 2025**
> A clean, editorial personal finance tracker — add transactions, visualize spending, and track your savings goal. All in one HTML file.

![BudgetFlow](https://img.shields.io/badge/BudgetFlow-Finance_Tracker-1a6b3c?style=for-the-badge&logo=cash-app&logoColor=white)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

## 🚀 Live Demo

**[▶ Open BudgetFlow](https://your-username.github.io/budgetflow)**

---

## 📌 Problem Statement

Most people track finances in messy spreadsheets or forget to track at all. **BudgetFlow** is a zero-friction, browser-native budget tracker that gives you a full financial picture in seconds — no app install, no account, no fuss.

---

## ✨ Features

| Feature | Description |
|---|---|
| ➕ **Add Transactions** | Log income and expenses with category, date, and description |
| 📊 **6-Month Bar Chart** | Visual monthly income vs expense comparison |
| 🥧 **Category Breakdown** | Top 5 expense categories with progress bars |
| 💹 **Live Stats Dashboard** | Total income, expenses, net balance, savings rate |
| 🎯 **Savings Goal Tracker** | Visual progress toward ₹50,000 goal |
| 🔍 **Filter Transactions** | View All / Income / Expense instantly |
| 🗑️ **Delete Transactions** | Remove entries with one click |
| 💡 **Smart Financial Tips** | Rotating advice (50/30/20 rule, emergency funds…) |
| 🔔 **Toast Notifications** | Confirmation feedback on every action |

---

## 🎨 Design Philosophy

**Editorial Fintech** — clean, numbers-forward, trustworthy.

- `Instrument Serif` — elegant display font for large numbers (feels premium)
- `Geist Mono` — monospace for all data labels (feels precise)
- Cream/paper background (`#f7f5f0`) — warm, readable, not clinical
- Color language: green for income, red for expense, blue for savings
- Sticky nav bar, responsive 2-column layout, CSS transitions throughout

---

## 🛠️ Tech Stack

- **Frontend**: Pure HTML5, CSS3, Vanilla JavaScript
- **Charts**: Hand-built with CSS Flexbox (no Chart.js dependency)
- **Fonts**: Instrument Serif + Geist Mono via Google Fonts
- **Storage**: In-memory (session only) — privacy first
- **Dependencies**: Zero — one file, works offline

---

## 📁 Project Structure

```
budgetflow/
├── index.html    # Complete app — HTML + CSS + JS
└── README.md     # This file
```

---

## ⚡ Quick Start

```bash
# Clone and open — no setup needed
git clone https://github.com/your-username/budgetflow.git
cd budgetflow
open index.html
```

Or serve locally:
```bash
python3 -m http.server 8080
# Visit: http://localhost:8080
```

---

## 💡 How It Works

1. **Add Income** — salary, freelance, investments, gifts
2. **Add Expenses** — categorized across 11 categories (food, rent, transport, etc.)
3. **Stats update live** — balance, savings rate, category breakdown
4. **Chart reflects** — 6-month history auto-generates from transaction dates
5. **Savings goal** — balance tracked against ₹50,000 target

### Category System

**Income:** Salary · Freelance · Business · Investment · Gift · Other

**Expense:** Food & Dining · Rent & Housing · Transport · Shopping · Healthcare · Entertainment · Education · Utilities · EMI/Loan · Subscription · Other

---

## 🏆 Hackathon Submission

- **Event**: HackFest 2025
- **Category**: Finance / Productivity
- **Team**: [Your Name / Team Name]
- **Track**: Personal Finance Tools
- **Built in**: 24 hours

### What makes this unique?
- Zero dependencies — hand-built chart, no Chart.js
- Editorial design aesthetic — not the usual fintech blue
- INR-first (₹) — built for Indian users
- Rotating financial tips from built-in advice engine
- Color-coded savings rate (green ≥20%, amber ≥10%, red <10%)

---

## 🗺️ Roadmap

- [ ] localStorage persistence across sessions
- [ ] Export transactions to CSV
- [ ] Custom savings goal amount
- [ ] Monthly budget limits per category
- [ ] Recurring transactions
- [ ] Multi-currency support

---

## 📄 License

MIT — free to use, fork, and extend.

---

## 👤 Author

**Your Name**
- GitHub: [@your-username](https://github.com/your-username)
- Twitter: [@yourhandle](https://twitter.com/yourhandle)

---

<p align="center">Built with ☕ at HackFest 2025 · Track smarter, spend better.</p>
