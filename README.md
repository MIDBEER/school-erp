<p align="center">
  <img src="docs/images/banner.png" alt="School ERP: one system for a school's finance, records, procurement and service desk" width="100%" />
</p>

<p align="center">
  <img src="docs/images/badges/next-js-15-000000-9ec130.svg" alt="Next.js 15" />
  <img src="docs/images/badges/react-18-61dafb-44655e.svg" alt="React 18" />
  <img src="docs/images/badges/typescript-5-3178c6-501e40.svg" alt="TypeScript 5" />
  <img src="docs/images/badges/firebase-auth-firestore-functions-ffca28-f8dafd.svg" alt="Firebase" />
  <img src="docs/images/badges/tailwind-css-3-06b6d4-49570f.svg" alt="Tailwind CSS 3" />
  <img src="docs/images/badges/genkit-ai-flows-4285f4-fbb7f1.svg" alt="Genkit" />
</p>

School ERP is a web-based management system for an international school. It brings the work of the finance office, the registry, procurement and stores, the service desk and school administration into one place, so that a student record, the invoice sent to the family, the purchase request for the science lab and the broken projector report all live in the same system with the same access rules. It was built in-house by the school's IT support team. The interface is bilingual, Thai and English, and amounts are in Thai baht. The screenshots below run on fictional demo data.

## Screenshots

<table>
  <tr>
    <td colspan="2"><img src="docs/images/dashboard.png" alt="Personal dashboard: urgent and overdue tasks, open cases, upcoming events and quick actions" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/finance.png" alt="Finance overview: amount still to collect, overdue invoices, yearly revenue and expenses, monthly cash flow and a financial health score" /></td>
    <td width="50%"><img src="docs/images/support.png" alt="Support center: describe a problem in plain words, case counters and the internal case list" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/directory.png" alt="Student directory with level, room, status and house filters" /></td>
    <td width="50%"><img src="docs/images/procurement.png" alt="Purchase requisitions with approval status, AI drafting and import" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Screenshots show the real interface running on fictional demo data. All names, numbers and records are invented.</sub></td>
  </tr>
</table>

## Features

The system is organised into 13 subsystems. The ones below are in use or ready for use; the finance module is in daily production use.

| Area | What it does |
|---|---|
| Personal workspace | Dashboard with my tasks, urgent and overdue work, my open cases, today's events and quick actions; task hub, meetings with agendas and printed summaries, event calendar, notifications |
| Finance | Invoices by term with fee templates and discounts, payments and printed receipts, payment vouchers, per-student finance view, invoice notifications to parents by email and LINE, a public pay page with PromptPay QR, PDF export, financial reports and an overview with collection, overdue exposure and cash flow |
| Student information | Directory of students, parents, staff and teachers; parent-student links with a primary contact rule; student files; data-quality check, export and end-of-year class rollover |
| Procurement and inventory | Purchase requisitions with an approval ladder, purchase orders, payment vouchers, products, categories and suppliers, goods receipts, stock issues, adjustments and a movement ledger with low-stock alerts; store operations with dispensing receipts and a daily close |
| Service desk | Support center where staff describe a problem in plain words and it is routed to the right department; case tracking with priority, status and SLA; front office and executive support desks |
| School calendar and trips | Whole-school calendar and student trips with participating classes and staff |
| Platform and admin | Users and access, organisation profile, departments and positions, branding, message templates, parent portal administration (app users, announcements, feedback), data management, document catalog, activity log, backups and AI provider settings |

## Roles and permissions

Access is set per subsystem rather than per page. Each staff account holds one level for each subsystem it needs: **view** (read), **edit** (add and change) or **manage** (settings and deletes). A small number of accounts are super admins with access to everything. Parents sign in to their own portal and never become staff accounts, so they only reach the few parent-facing paths that allow them.

The same model is enforced in three places: the Firestore security rules, the route guard in the web app, and every server action, so a page that is hidden from a user is also closed to them at the database and server level.

## Highlights

- **One access model, checked three times.** The subsystem access levels drive the sidebar, the route guard, the server actions and the Firestore rules from the same definitions. A static check fails the pull-request checks if any exported server action does not verify its caller, and a rules test suite runs simulated users (no profile, parent, disabled staff, each access level) against the security rules on Google's rules engine before a ruleset is released.
- **Money figures that stay correct at scale.** Each invoice keeps a running paid amount that is recalculated whenever a payment is added or removed, so outstanding balances and overdue exposure no longer depend on summing a capped list of payments. Dashboard totals are pre-computed by Cloud Functions on every write and on a five-minute schedule.
- **A stock ledger with a tested core.** Stock movements for receipts, issues and adjustments are planned by a pure function that decides negative-stock and duplicate-SKU cases. It is exercised by an assertion script, and an end-to-end smoke test drives the real procurement services against the Firestore emulator.
- **Safe uploads and secrets.** Browsers cannot write to storage directly; files go through a server route that checks the caller is active staff and that the path is on an allow-list. API keys for AI providers are stored encrypted with AES-256-GCM, and a secret scanner runs as a pre-commit hook.
- **AI where it saves typing.** 22 AI helper flows built on Genkit turn meeting notes into agendas and action items, analyse a support request and suggest a department and solution, draft purchase requisitions, clean imported student data and write finance and executive briefings. Google Gemini is the default provider, with OpenAI, Anthropic and OpenRouter available as configurable alternatives.
- **Bilingual without the weight.** Thai and English strings live in separate locale files of about 4,200 lines each, and English is loaded only when a user switches language. A parity check reports any key that exists in one language but not the other.
- **Printable school documents.** Invoices, receipts, vouchers, purchase orders, goods receipts and student and staff ID cards have print layouts; batch invoice PDFs are rendered with headless Chromium on the server.
- **Operations built in.** Cloud Functions write an audit trail for document changes and run a daily Firestore export to Cloud Storage, with a manual backup button for administrators.

## Tech stack

- **Web app:** Next.js 15 (App Router, server actions), React 18, TypeScript
- **UI:** Tailwind CSS, Radix UI primitives, Framer Motion, Recharts, TanStack Query and Table
- **Backend:** Firebase Authentication, Cloud Firestore with security rules and 41 composite indexes, Cloud Storage, Firebase Admin SDK
- **Cloud Functions:** 11 functions for dashboard statistics, audit logging, case and task status sync, and scheduled backups
- **AI:** Genkit with Google Gemini, plus OpenAI, Anthropic and OpenRouter providers
- **Integrations:** LINE Messaging API, email through the Firebase Trigger Email extension, PromptPay QR payments, headless Chromium for PDFs
- **Hosting:** Firebase App Hosting

## Architecture

```mermaid
flowchart LR
    U["Staff and parents<br/>browser"] --> APP["Next.js app<br/>pages, route guard,<br/>TanStack Query"]
    APP -->|sign in| AUTH["Firebase Auth"]
    APP -->|reads and writes<br/>checked by security rules| FS[("Cloud Firestore")]
    APP --> SRV["Server actions<br/>and API routes"]
    SRV -->|Admin SDK| FS
    SRV --> ST[("Cloud Storage")]
    SRV --> AI["Genkit AI flows<br/>Gemini, OpenAI,<br/>Anthropic, OpenRouter"]
    SRV --> MSG["LINE and email<br/>notifications"]
    SRV --> PDF["Headless Chromium<br/>PDF export"]
    FS -->|triggers| CF["Cloud Functions<br/>stats, audit,<br/>status sync"]
    CF --> FS
    CF -->|daily export| BK[("Backup bucket")]
```

The 13 subsystems share one database and one access model. Each has a code that appears in the access settings and the security rules:

| Code | Subsystem | Code | Subsystem |
|---|---|---|---|
| SIS | Student information | SVC | Service desk |
| REG | Registrar and academics | AST | Assets and facilities |
| ADM | Admissions | CRM | Marketing and CRM |
| FIN | Finance | ENG | Parent communications |
| PRC | Procurement and inventory | WRK | School calendar and trips |
| HRM | Human resources | EXEC | Executive dashboards |
| CORE | Platform and admin | | |

**By the numbers** (measured on the current main branch):

| Measure | Count |
|---|---|
| Subsystems | 13 |
| Page routes | 120 |
| API routes | 20 |
| Server action modules | 36 |
| Cloud Functions | 11 |
| Lines of TypeScript, app and functions | about 166,000 in 845 files |
| Firestore security rules | 598 lines |

## Roadmap

These subsystems have their first screens built but are still thin and not yet in regular use:

- [ ] Registrar and academics: academics overview, attendance, timetable, grading and e-learning links
- [ ] Admissions: enquiries, trial visits and applications in one workspace
- [ ] Human resources: staff HR records beyond the directory
- [ ] Assets and facilities: IT overview, student and staff ID card printing, facilities requests
- [ ] Marketing and CRM: campaigns and the contact log
- [ ] Parent communications: liaison and parent liaison desks
- [ ] Executive dashboards and the reporting center

## Notes

- The source code is private. This repository presents the project: what it does, how it is built, and screenshots.
- Screenshots were taken from the real application running on invented demo data. No names, records, branding or settings of a real school appear here.

## Author

Built by **Waramet Densaimat** ([@MIDBEER](https://github.com/MIDBEER)).
