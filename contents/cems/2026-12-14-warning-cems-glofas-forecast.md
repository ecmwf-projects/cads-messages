---
date: 2026-12-14T00:00:00Z
severity: warning
entries: cems-glofas-forecast
live: true
---
Since 14 December 2026, the "System version" option of this dataset accepts **only one version per request**, and the GloFAS v4.0 forecasts are split by forecast date: **version_4_0** for forecasts up to 8 December 2026, and **version_4_0_legacy** for the v4.0 forecasts from 9 December 2026 onwards (produced for 10 months after the release of GloFAS v5.0). **API requests that ask for several system versions, or for version_4_0 after 8 December 2026, must be updated**; a request covering both periods must be split in two. The "Show API request code" button on the download form gives the correct values.
