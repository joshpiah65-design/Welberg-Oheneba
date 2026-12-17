# Welberg & Co. Business Developers Portal

A responsive, browser-based prototype inspired by the supplied Welberg & Co. brand artwork and requirements.

## Run locally
1. Unzip this folder.
2. Open `index.html` in a modern browser. No build step or package installation is required.
3. Choose Consultant Admin or Client Portal demo mode.
   - Admin demo: no password
   - Client demo password: `welberg123`

## Included prototype modules
- Multi-company dashboard with Nexit Construction Ltd, Apex Agro-Processing Co. and Volta Logistics & Fleet sample data
- Economics lab with Cobb-Douglas production, returns-to-scale, scenario controls, break-even and illustrative TR/TC curves
- Editable payroll ledger, employee SSNIT estimate, placeholder PAYE estimate, CSV export and print-to-PDF
- Executive memo and slide-outline exports
- Production capacity and CapEx NPV / ROI / payback calculator
- Simulated global stock watchlist (not live prices)
- Workspace-scoped local demo chat and KPI snapshot sharing
- Portfolio matrix, sample approval queue, JSON backup / restore and reset

## Important production-readiness notes
This is a front-end prototype, not a secure production portal. Data is stored in the current browser's local storage. The two access modes are demo-only and do not provide authentication or authorization. Do not enter real employee, payroll, customer or confidential business data.

Before production deployment:
- Add Firebase Authentication and Firestore security rules; enforce company-level access on the server, not only in the UI.
- Keep consultant/admin privileges in trusted backend claims and verify every read/write.
- Configure secrets only in the deployment provider's environment settings; never commit credentials.
- Confirm current Ghana PAYE bands, SSNIT treatment, payroll rounding, and reporting requirements with qualified local payroll/accounting support. The PAYE calculation in this demo is intentionally a placeholder.
- Replace the stock sample values and simulated pulse with a licensed market-data API if live data is required.
- Add audit logs, backups, validation, access revocation, privacy notices and security testing.
- Add server-side PDF generation and a proper DOCX/PPTX export service if editable Office files are required.

## Deploy to Vercel
For this static prototype, import the unzipped folder into a Git repository and add it as a Vercel project. Framework preset: Other. Build command: leave blank. Output directory: `.`. The site entry point is `index.html`.
