# DigiGrow client dashboard

A responsive static HTML/CSS/JavaScript starter for managing a small digital-marketing client portfolio.

## Run locally
Open `index.html` in a modern browser. Client profiles, campaign entries and integration configuration are stored in that browser's localStorage. This is a front-end prototype, not a multi-user production system.

## Deploy to Vercel
1. Create a GitHub repository and upload `index.html`, `styles.css`, `app.js`, and this README to the repository root.
2. In Vercel choose **New Project**, import the GitHub repository, and deploy. No build command is required for this static site.
3. Future pushes to the connected production branch trigger deployments.

## Before using with real clients
- Add authentication and role-based access.
- Replace browser localStorage with a secure database and server-side APIs.
- Implement OAuth / approved APIs for GA4 and Search Console; use Clarity's project tracking snippet or approved integration.
- Keep API secrets server-side (Vercel environment variables), never in browser JavaScript.
- Obtain each client's authorization and define data access boundaries.

The sample chart is illustrative. Saving an integration ID in this prototype does not connect to or fetch data from the provider.
