# Google Analytics

Create a GA4 web data stream for your site, then set `NEXT_PUBLIC_GA_MEASUREMENT_ID` to its `G-...` Measurement ID before running `pnpm build` or `docker compose build`. The ID is public and is embedded in the built app, so changing it requires a rebuild. Leave it unset to disable tracking.

The app records page views plus `scan_started`, `scan_completed`, `scan_cancelled`, `scan_failed`, `cached_report_opened`, and `csv_exported` events. Event details are limited to the scan date range, result count, duration, and exported view. Profile URLs and reader identities are not sent as event parameters. Check GA4 Realtime after visiting the site and running a scan.
