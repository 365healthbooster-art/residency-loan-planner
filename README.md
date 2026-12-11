# Residency Loan Planner

A standalone, browser-based residency and education loan planner. It compares two college/loan scenarios using semester-level inputs, interest and moratorium assumptions, repayment tenure, optional prepayments, EMI schedules, and PDF exports.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. No build step or package installation is required.

## Project structure

- `index.html` — complete single-file application (HTML, CSS, and JavaScript).

## Current project scope

This repository is the standalone front-end calculator. It does not currently include server-side authentication, user accounts, cloud database storage, subscription billing, or multi-tenant SaaS infrastructure. Those capabilities need to be designed and implemented separately before using it as a production SaaS for multiple customers.

## Working on the project

The application is intentionally kept in one HTML file for easy local testing. Before changing calculations, test both the regular Plan and Compare Plan flows, including rate/tenure what-if adjustments, semester inputs, monthly EMI schedule, and both PDF export paths.

## Publishing to GitHub

For a commercial SaaS codebase, start with a **Private** repository. Do not add a public license unless you intend to grant the public permission to use, modify, and redistribute the code.

You can upload the files through GitHub's web interface, or initialize a local Git repository and push it:

```bash
git init
git add index.html README.md .gitignore
git commit -m "Initial Residency Loan Planner release"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/residency-loan-planner.git
git push -u origin main
```

Create the empty GitHub repository first and replace `YOUR-USERNAME` with your GitHub username. Do not initialize the new GitHub repository with a README, license, or `.gitignore` when using the commands above; this avoids an unrelated first-commit history.

## Security and privacy notes

- Never commit passwords, API keys, access tokens, private customer information, or exported loan reports.
- Keep the repository private while the product is proprietary and under development.
- Before launch, review privacy, security, data-retention, accessibility, and financial-calculation disclosures for your intended market.