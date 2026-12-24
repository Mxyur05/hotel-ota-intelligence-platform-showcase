# Hotel OTA Intelligence Platform (Architecture Showcase)

**Beyond Scraping. Into Pricing Intelligence.**

![status: Completed Internship](https://img.shields.io/static/v1?label=status&message=Completed%20Internship&color=c98d28&style=flat)
![license: Proprietary | Source Excluded](https://img.shields.io/static/v1?label=license&message=Proprietary%20%7C%20Source%20Excluded&color=9b2c1d&style=flat)
![mode: Sanitized | Docs Only](https://img.shields.io/static/v1?label=mode&message=Sanitized%20%7C%20Docs%20Only&color=2e6f4e&style=flat)
![stack: Django | Selenium | Playwright](https://img.shields.io/static/v1?label=stack&message=Django%20%7C%20Selenium%20%7C%20Playwright&color=9c4e18&style=flat)

https://github.com/user-attachments/assets/9499284c-8783-40a7-9eb3-3e56e25ff032

A sanitized portfolio showcase documenting a Django-based hotel pricing and commercial-intelligence platform. It collects dated hotel price references from Google Hotels, runs deeper offer extraction from supported OTAs, and stores normalized results for commercial comparison and coupon recommendations.

> **Repository notice:** This is a documentation and showcase repository only. Proprietary source code, credentials, database files, generated scraping outputs, internal recipient lists, and third-party scraper adapters are intentionally excluded.

## Key Features

- **Hotel management & dashboard:** Manage hotel records and review fetch activity from a unified dashboard.
- **Account access:** Login, logout, password change, and a username/recovery-PIN password recovery flow.
- **Google Hotels price collection:** Selenium-based fetcher collecting dated OTA price references and offer URLs into RMS-style JSON outputs.
- **Deep OTA scraping:** Playwright-based engine attempting deeper offer extraction across supported OTA websites.
- **Commercial analysis:** Normalizes available offers and stores per-hotel, per-stay-date comparisons.
- **Coupon recommendations:** Computes recommendations from available comparable commercial rates.
- **Bulk fetching & progress tracking:** Runs multi-hotel, multi-date fetches with live progress and latest status recording.
- **Saved batches & Auto-Retry:** Groups hotel/date runs as reusable batches and supports a single automatic retry for hotels that failed in a completed original batch.
- **Import & deep-scrape logs:** Persists import history and scraper-level diagnostics separately from overall hotel status.
- **Email notifications:** Optional SMTP status and completion alerts (recommended to read recipients from environment variables).
- **Flexible database setup:** PostgreSQL via `DATABASE_URL` in production, with automatic SQLite fallback for local development.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Backend & UI | Python, Django, Django Templates, HTML, CSS, JavaScript |
| Browser Automation | Selenium, WebDriver Manager, Playwright |
| Data Handling | JSON, openpyxl |
| Database | PostgreSQL (production), SQLite (local fallback) |
| Deployment | Gunicorn, WhiteNoise, dj-database-url |

## High-Level Workflow

```mermaid
flowchart LR
    A["User / Saved Batch"] --> B["Selenium: Google Hotels Fetcher"]
    B --> C["RMS-Style JSON<br/>output/google_hotels/"]
    C --> D["Django Import & Metadata Save"]
    D --> E["Playwright: Deep OTA Engine"]
    E --> F["Normalize Rates &<br/>Coupon Recommendation"]
    F --> G["Dashboard, Logs & SMTP Alerts"]
```

## Showcase Repository Structure

```text
hotel-ota-intelligence-platform-showcase/
├── docs/                           # Sanitized architecture & workflow notes
├── deep_ota_scrapers/README.md     # Playwright deep-scrape module overview
├── hotel_backend/README.md         # Django config & deployment overview
├── hotels/README.md                # Models, views, batches & logs overview
├── samples/sample_rates.json       # Fictional RMS-style & normalized schema
├── .env.example                    # Placeholder environment variable template
└── .gitignore                      # Excludes secrets, DBs & scraping outputs
```

## Reference Application Layout (Source Excluded)

```text
hotel_platform/
├── manage.py
├── requirements.txt
├── .env                    # Local secrets (excluded)
├── hotel_backend/          # Django settings & URL routing
├── hotels/                 # Models, views, templates & fetch workflow
├── deep_ota_scrapers/      # Playwright-based OTA scraping engine
├── output/google_hotels/   # Generated RMS-style JSON snapshots (excluded)
├── db.sqlite3              # Local SQLite database (excluded)
└── staticfiles/            # Collected static assets (excluded)
```
