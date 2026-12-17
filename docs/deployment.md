# Package for a Node server

The app includes a standalone Next.js build, [Dockerfile](../Dockerfile), [Compose file](../compose.yaml), and `/api/health`. No credentials or database are required. Saved reports live in `REPORTS_DIR` (default `./data/reports` locally). Compose mounts a named `reports` volume at `/app/data`; keep this volume when rebuilding the container. Back it up separately. For a local container test with persistence:

```bash
docker build -t substack-engagers:local .
docker run --rm -p 3000:3000 -v substack-engagers-reports:/app/data substack-engagers:local
```

The Compose file expects an external Docker network named `personal-server-edge` and deliberately exposes no host port. Run one app replica: the 60-request-per-minute cap is shared by scans in one Node process, not across multiple replicas. Report files are immutable JSON snapshots; the URL's unique ID prevents same-day scans from overwriting one another.
