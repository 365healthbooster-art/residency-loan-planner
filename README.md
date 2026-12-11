# Residency Loan Planner

A standalone, browser-based residency and education loan planner. It compares two college/loan scenarios using semester-level inputs, interest and moratorium assumptions, repayment tenure, optional prepayments, EMI schedules, and PDF exports.

## Live website

Once GitHub Pages is enabled for this repository, the site will be available at:

**https://365healthbooster-art.github.io/residency-loan-planner/**

The `.github/workflows/deploy-pages.yml` workflow automatically publishes the root of the `main` branch after each push.

## Enable GitHub Pages (one-time setup)

1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Return to the **Actions** tab and open **Deploy static site to GitHub Pages** to follow the deployment.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. No build step or package installation is required.

## Project structure

- `index.html` — complete single-file application (HTML, CSS, and JavaScript).
- `.github/workflows/deploy-pages.yml` — deploys the static app to GitHub Pages.

## Current project scope

This repository is the standalone front-end calculator. It does not currently include server-side authentication, user accounts, cloud database storage, subscription billing, or multi-tenant SaaS infrastructure. Those capabilities need to be designed and implemented separately before using it as a production SaaS for multiple customers.

## Working on the project

The application is intentionally kept in one HTML file for easy local testing. Before changing calculations, test both the regular Plan and Compare Plan flows, including rate/tenure what-if adjustments, semester inputs, monthly EMI schedule, and both PDF export paths.

## Public repository notice

This repository is public. Anyone can view and copy its source code. Do not commit passwords, API keys, access tokens, private customer information, or exported loan reports. If the application is intended to remain proprietary, make the repository private and use an appropriate hosting plan or deployment arrangement.

## Security and privacy notes

- Never commit passwords, API keys, access tokens, private customer information, or exported loan reports.
- The current project is a static front-end and has no server-side customer account or storage layer.
- Before a commercial launch, review privacy, security, data-retention, accessibility, and financial-calculation disclosures for your intended market.
