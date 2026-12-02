# Masroofy (مصروفي)

A personal finance app for Arabic and English speakers. Track accounts,
transactions and transfers, plan budgets, save toward goals, and see clear
reports — in Egyptian pounds or any currency, in Arabic or English, on web
and mobile (PWA).

**Live:** https://masroofy-eight.vercel.app

This repository is a public showcase: overview and screenshots only.
The source code is private and is not licensed for reuse (see below).

## Features

- Accounts, transactions and transfers, with an immutable ledger
- Voice entry: log an expense by speaking, in Arabic or English
- Monthly and one-time budgets with early warnings
- Savings goals with progress tracking
- Reports: income vs expenses, categories, monthly trends, CSV and PDF export
- Recurring transactions, bills and a calendar view
- Multi-currency display with live public exchange rates (display only)
- Arabic (RTL) and English, light and dark themes, installable PWA

## Tech stack

- Next.js 14 (App Router) and TypeScript
- Tailwind CSS with a custom design system
- next-intl for Arabic/English (RTL/LTR)
- Supabase (Postgres, row-level security, Auth)
- Hosted on Vercel

## Screenshots

### English

![Dashboard](screenshots/dashboard-en.png)
![Transactions and voice entry](screenshots/transactions-en.png)
![Reports](screenshots/reports-en.png)
![Budgets](screenshots/budgets-en.png)
![Savings goals](screenshots/goals-en.png)
![Dark mode](screenshots/dark-mode-en.png)

### Arabic (RTL)

![Arabic dashboard](screenshots/dashboard-ar.png)
![Arabic dark mode](screenshots/dark-mode-ar.png)

## License

Copyright (c) 2026 Ibrahim Montaser (klaza0). All rights reserved.

The screenshots and text in this repository may not be copied or reused
without permission. The Masroofy source code is private and no license is
granted to use, copy, modify or distribute it.
