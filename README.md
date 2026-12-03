# STARK ENTERPRISE

A browser-based demonstration prototype for a lightweight manufacturing management platform by STARK TECH DYNAMICS.

## Demo modules

- Dashboard
- Accounting: finance overview, invoices and expenses
- HR & People: employees, attendance and leave summary
- Projects & Work: projects, tasks and timesheets
- Manufacturing: production orders, inventory and machines
- CRM: customers, leads and quotations

## Run locally

Open `index.html` in a modern browser. No build step is required.

## Important prototype limitations

This is a front-end demonstration with illustrative sample records. Creating records updates the current browser session only. There is no database, authentication, role-based access control, accounting ledger, email integration, or production backend in this prototype. Do not use it for real business records.

## Deployment

The repository is intended for a separate Cloudflare Pages project. Configure the project to use this repository's `main` branch with the root directory set to `/`. Because this is a static HTML prototype, no build command is required and the output directory is `/`.

## Product direction

The initial product structure is organized into five expandable departments: Accounting, HR & People, Projects & Work, Manufacturing, and CRM. The core is intended to be customizable for small manufacturing businesses.
