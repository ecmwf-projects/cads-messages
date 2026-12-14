---
date: 2026-12-14T00:00:00Z
severity: warning
entries: cems-glofas-forecast
live: true
---
Since 10 December 2026, the system version value **"operational" is no longer available: use "version_5_0"** for GloFAS v5.0. Since 14 December 2026, the "System version" option accepts **only one version per request**, and the GloFAS v4.0 forecasts are split by forecast date: **version_4_0** up to 8 December 2026, and **version_4_0_legacy** from 9 December 2026 (produced for 10 months). **API requests using "operational", several system versions, or version_4_0 after 8 December 2026 must be updated**; a request covering both v4.0 periods must be split in two. The "Show API request code" button on the download form gives the correct values.
