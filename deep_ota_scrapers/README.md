# deep_ota_scrapers/

Documentation placeholder for the Playwright-based deep OTA extraction engine (source code excluded).

## Responsibilities

- Launches headless browser sessions against supported OTA offer URLs collected during the Google Hotels pass.
- Attempts deeper offer, room-rate, and discount extraction beyond initial reference snapshots.
- Emits structured scraper-level diagnostics stored separately from overall hotel fetch status so partial failures remain traceable.
- Designed to integrate with saved batch workflows, including a single automatic retry pass for hotels that failed in a completed original batch.