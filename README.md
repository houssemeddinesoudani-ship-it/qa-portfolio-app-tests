# QA Portfolio - E2E Automation (Playwright)

Suite de tests automatisés End-to-End en JavaScript avec **Playwright** et **Page Object Model (POM)**, configurée via `BASE_URL`.

## Exécution
- Smoke tests : `$env:BASE_URL="https://example.com"; npx playwright test tests/smoke.spec.js --project=chromium`
- Rapport HTML : `npx playwright show-report`
- Journal des anomalies : `BUGS.md`
