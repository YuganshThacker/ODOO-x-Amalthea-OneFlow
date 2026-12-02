# OneFlow: Plan to Bill in One Place 🚀

**Built in 24 hours by a 3-member team at the Odoo × Amalthea Hackathon, IIT Gandhinagar.**

Projects, timesheets, expenses, sales and purchase orders, vendor bills and invoices in one app, so every project shows its revenue, cost and profit as the work happens.

👉 **[Demo and presentation (Google Drive)](https://drive.google.com/drive/folders/1dICcfP7K6S-Mbacd8xOo3NqtaQ4Avpho)**

---

## 💡 The problem

Project managers and finance teams usually work in separate tools:

- **Planning:** tasks, timelines and who does what.
- **Execution:** time logs, status updates and blockers.
- **Finance:** sales orders (revenue), purchase orders (costs), customer invoices and expenses.

Keeping these apart leads to **late billing**, **wrong profit numbers** and **hours lost reconciling data**. OneFlow puts the whole flow in one place.

## ⚙️ What we built

- **4 role-based workspaces, 58 screens:** Admin (26), Project Manager (10), Finance (10) and Team (9).
- **Plan → Execute → Bill:** projects, task lists, milestones and timesheets connect to sales orders, purchase orders, vendor bills, invoices and expenses.
- **Profit you can see:** database views and functions for project financials, profitability, budget status, invoice aging, monthly revenue and team utilisation.
- **Audit and automation in the database:** audit triggers on 9 core tables, automatic numbering for sales orders, purchase orders and invoices, and task hours rolled up from timesheets.

## 🎯 Why we chose this challenge

"Plan to Bill" mixes technical work with real business logic. It is a core ERP workflow, and it made us work out how projects, sales, purchases and accounting have to talk to each other. For example, a timesheet or an expense has to land in the right cost and revenue numbers for the profit figure to be right.

## 🛠️ Tech stack

Next.js 16 · React 19 · TypeScript · Tailwind CSS · Radix UI · Recharts · Zod · PostgreSQL (26 tables, 8 views, 7 functions, audit triggers)

## ▶️ Run it locally

1. **Database:** follow [setup-database.md](setup-database.md). The SQL scripts are in [`database/`](database/).
2. **Web app:** set `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER` and `POSTGRES_PASSWORD`, then:

```bash
cd webapp
npm install
npm run dev
```

## 👥 Team

**Team 404 Thugs**, a 3-member team led by [Yugansh Thacker](https://github.com/YuganshThacker), for the **Odoo × Amalthea Hackathon, IIT Gandhinagar**.
