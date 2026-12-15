# SignOff: document approval with e-signatures

A multi-company web app where a **preparer** creates a document, a **reviewer** checks it, and an **approver** gives the final yes or no. Each person signs on the page itself, and the signed PDF carries a sign-off certificate and a fingerprint that shows if anything changed afterwards.

> **Showcase repo.** The full source is private. This repo has screenshots and an overview. All names and figures in the screenshots are demo data.

![Approved document with signatures](screenshots/3-approved-document.png)

## What it does

| Area | Features |
|---|---|
| Companies | Many companies in one system; each one only ever sees its own people and documents (checked by an automated sweep of every page) |
| Document types | 29 ready-made types (payment voucher, purchase request, leave request, letter, memo…), each with its own fields; companies add their own |
| Sign-off flows | Per type: full (prepare → review → approve), approval only, or "just the preparer" for one-signature letters and memos |
| Departments | Each department has its own preparers, reviewers and approvers |
| Approval limits | Each approver has a money limit; anything above it goes to the "above the limits" approver (e.g. the managing director) |
| E-signatures | Draw, type or upload a signature once; tick **Sign it** and click where it goes on the page. PDFs and photos are signed on the page; Word/Excel files are converted to PDF first |
| Evidence | Every step saves a signed copy with a SHA-256 fingerprint, plus a final certificate page; a public **Verify** page checks a file against the record |
| Rules | Nobody reviews or approves their own document; notes are required to send back or reject; history can't be edited |
| Security | Sign-in lock for 10 minutes after 5 wrong tries, empty sign-in boxes after sign-out, no-store pages, private file storage, sign-up rate limits, one sign-up per email and company name |

## Screenshots

| | |
|---|---|
| ![Documents](screenshots/2-documents.png) | ![New document](screenshots/4-new-document.png) |
| Documents list with status and amounts | Choosing a document type |
| ![Departments](screenshots/5-departments.png) | ![Document types](screenshots/6-document-types.png) |
| Departments and who signs for each | Document types and their fields |
| ![My signature](screenshots/7-my-signature.png) | ![Approval sheet](screenshots/8-approval-sheet.png) |
| A locked, saved signature | Printable approval sheet |

## How it's built

- **Backend:** Python 3.12, Django 5.2, server-rendered pages (no heavy front-end framework)
- **PDF work:** pypdf + reportlab for stamping signatures and certificates; LibreOffice (headless) to turn Office files into PDF
- **Database:** SQLite in development, PostgreSQL in production
- **Deploy:** Docker + Caddy (HTTPS), WhiteNoise for static files
- **Tests:** 203 automated tests (Django test runner), including a company-separation sweep and every sign-off flow

## Author

Built by **Amarnauth Ramdihol** (592 Digital, Guyana). More work: [github.com/aramdihol](https://github.com/aramdihol)

---

© 2026 Amarnauth Ramdihol. All rights reserved.
