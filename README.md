# Alnukhbah (Golden Elite): Booking Website and Operations Platform

A bilingual (Arabic and English) booking website and admin platform for a Saudi travel and transport company. Customers book and track their trips online, and staff run bookings, fleet, drivers, accounting, HR and payroll from one dashboard.

**Live site:** https://alnukhbah.sa

> The source code is private. This page describes the project; code can be shown to interviewers on request.

## What it does

**For customers**
- Online booking in Arabic or English, with a booking page and trip tracking link for each booking
- QR codes on booking documents, linking back to the booking
- Customer accounts with sign-up, sign-in and password reset
- News, FAQ, fleet and contact pages managed from the dashboard

**For staff**
- Bookings, customers and partner companies
- Fleet and drivers: vehicles, documents, handovers, costs, GPS and a live map, driver requests, expenses and collections
- Double-entry accounting: journal, ledger, invoices, receipts, vouchers, VAT, zakat, bank reconciliation, fixed assets and period closing
- HR and payroll: employees, attendance with attendance devices, payroll reports and end-of-service
- Roles and permissions, security settings, user management and an audit trail
- Push notifications, message templates, referrals, wallet and reports with charts
- Website content: homepage, pages, news and Google reviews

## Tech stack

| Area | Tools |
|---|---|
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS |
| Backend and database | Supabase (PostgreSQL, Auth, row-level security) |
| Hosting and deploys | Vercel, GitHub |
| Monitoring | Sentry |
| Other | Chart.js, MapLibre GL, Web Push, QR codes, an Android app wrapper |

## My role

I designed and built the platform: the database, the customer website, the admin dashboard and its modules, and the deploy and monitoring setup.

## Screenshots

**Home page (English)**

![Home page in English](screenshots/home-en.png)

**Home page (Arabic)**

![Home page in Arabic](screenshots/home-ar.png)

**Fleet page**

![Fleet page](screenshots/fleet-en.png)
