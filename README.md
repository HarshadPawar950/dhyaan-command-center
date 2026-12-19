# Dhyaan Command Center

A full-stack ERP/CRM for a real estate brokerage, built during my Software Development internship at Dhyaan Enterprises, Vashi (Navi Mumbai), May–Aug 2026.

It replaced spreadsheets and WhatsApp threads with one portal where each role (owner, sales, pre-sales, HR, finance, operations) sees only the screens it needs.

**Stack:** Node.js · Express · PostgreSQL · EJS · bcrypt · Helmet · csurf · Puppeteer (PDFs) · xlsx · Anthropic SDK

---

## What it covers

| Area | Features |
|---|---|
| **Leads & sales** | Lead intake and Excel import, lead profiles, assignment with auto-generated lead codes, follow-ups, site visits plus a calendar, walk-ins, bookings, lead scoring |
| **Projects & inventory** | Builders, projects, properties and units with images, price updates, offers, possession dates, budget ranges |
| **Cost sheets & receipts** | Cost sheets and token receipts generated as PDFs (Puppeteer), with version history |
| **Finance** | Expenses and categories, cash flow, P&L, GST view, commission receivables |
| **HR & payroll** | Employees, attendance, leave, salary structures, statutory rates, payroll runs, payslip PDFs, incentive slabs |
| **Clients** | Client profiles, documents, loans, goals and referrals, legal documents |
| **Management** | Owner dashboard, KPIs and monthly targets, daily reports, marketing campaigns and spend, notifications |
| **Super admin** | Audit log, trash and restore (soft delete), data export |
| **Help assistant** | A floating "How can I help?" helper. Runs on a local knowledge base by default (no external calls). An optional Claude API mode is rate-limited and capped, and never receives lead, client or employee data. |

## Engineering highlights

- **Role-based access control:** 25+ roles with inherited permissions, defined in the database and mapped to modules and pages (`config/roleModules.js`, `config/rolePages.js`).
- **Schema in versioned migrations:** 58 numbered SQL migrations, each with an `up` and a `down` script, so every change can be rolled back.
- **Security basics:** bcrypt password hashing, Helmet headers, CSRF protection on every form, session cookies, soft deletes with an audit trail.
- **Safe ID generation:** lead and project codes come from PostgreSQL sequences (`nextval`) instead of `MAX()+1`, after a bad imported row broke the old approach (see migration 057).

## Project layout

```
server.js           Express app, security middleware, route mounting
routes/             Feature routes (leads, projects, properties, HR, payroll, assistant…)
routes/admin/       Admin modules (cost sheets, receipts, finance, clients…)
lib/  middleware/   Shared helpers, auth guards
config/             Role → module/page maps
admin/ hr/ *.ejs    Server-rendered views
0NN_*_up/down.sql   Database migrations
```

## Run locally

```bash
npm install
# create a .env with DATABASE_URL, SESSION_SECRET (and optionally ASSISTANT_MODE / ANTHROPIC_API_KEY)
# apply the *_up.sql migrations in order to a PostgreSQL database
npm start        # or: npm run dev
```

## Status

This was the company's first internal system. In Oct 2026 the CRM side was rebuilt in Laravel, which I built as a Full-Stack Developer (Oct – Dec 2026). This repo is a snapshot of the Node.js version: the production config and all company data are not included.

## How it was built

I designed the modules, data model, roles and workflows with the business team. I wrote much of the code with an AI coding assistant (Claude Code), then reviewed, tested and deployed it myself.

---

**Harshad Pawar** · [LinkedIn](https://www.linkedin.com/in/harshad-pawar-101958300/) · pawarharshad950@gmail.com
