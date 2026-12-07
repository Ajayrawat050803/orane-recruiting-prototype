# Orane Talent Hub – Recruiting Prototype

A simulated, SuccessFactors-style recruiting application built for the MBA course *Entrepreneurship and Innovation* (DBS Global University, Semester III, Section F, DBS-PC-ET-701-T).

**Student:** [Ajay Singh Rawat] · **Roll No:** 0251MBA182

> This is a learning prototype that imitates the workflow of SAP SuccessFactors Recruiting. It is **not** SAP software, and it uses **synthetic data only**.

## Business context
Orane hires for sales, training and operations roles. This prototype shows how a structured recruiting system replaces email and spreadsheets: it enforces hiring stages, validates inputs and produces reports for managers.

## Features
1. **Create requisition** – title, department, location, open or closed status
2. **Add candidate** – name, requisition and source, with validation
3. **Pipeline and stage movement** – Applied → Screening → Interview → Offer → Hired, with Reject and a stage filter
4. **Interview scoring** – date and a 1–10 score; a score is required before an offer
5. **Offer generation** – CTC entry; an offer is required before Hired
6. **Reports** – recruitment funnel with KPIs, and source effectiveness with requisition status (both recalculate from live data)
7. **Test cases** – three built-in tests that run against the prototype

## Run it
No build step is needed. Open `index.html` in a browser, or deploy the folder as a static site (for example on Vercel).

## Limitations
- Data is held in browser memory and resets on refresh
- No login, role-based security or approval chain
- No email, calendar or payroll integration
- Two basic reports only

## Tech
Plain HTML, CSS and JavaScript in a single file. Prototype generated with AI assistance, then reviewed, tested and explained by the student.
