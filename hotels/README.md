# hotels/

Documentation placeholder for the core Django application and commercial-analysis UI (source code excluded).

## Responsibilities

- **Hotel & account management:** Hotel CRUD records, dashboard views, login/logout, password change, and username/recovery-PIN reset flow.
- **Bulk fetch orchestration:** Triggers multi-hotel, multi-date Selenium Google Hotels collection and writes RMS-style JSON references.
- **Saved batches & Auto-Retry:** Reusable batch definitions with live progress tracking, latest status recording, and single auto-retry for failed hotels.
- **Commercial analysis:** Imports JSON references, normalizes comparable offers per hotel/stay date, and computes coupon recommendations.
- **Logs & alerts:** Persists import history separately from scraper diagnostics, with optional SMTP completion notifications.