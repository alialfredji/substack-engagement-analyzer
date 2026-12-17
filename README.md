# Substack Engagers

A web app that ranks the people who engage with a Substack creator's public Notes and articles.

- For Substack writers who want to see who keeps showing up for their work.
- Separate views for Notes and articles, plus a CSV export.
- Each scan is saved and gets a public link you can share.
- Uses public Substack data only. No login, credentials or database needed.

Built by [Ali Alfredji](https://substack.com/@alialfredji), author of [Modern Builder](https://alialf.substack.com). An independent project, not affiliated with Substack.

## Quick start

```bash
pnpm install
pnpm dev
```

Open <http://localhost:3000>, paste a Substack profile or publication URL, and start a scan.

## Usage

- Default scan: 14 days, 50 requests per minute, four parallel requests.
- You can pick a longer date range. Requests per minute are capped at 60.
- If a scan slows down, Substack is probably rate limiting you. Lower the request rate or parallel count.
- **Share report** copies the saved report's public URL, such as `/r/alialfredji/2026-09-28/<id>`.
- **Rerun fresh** skips the browser cache and scans again.
- Reaction and restack totals can be higher than the number of people Substack shows. The report flags this.

## Verify

```bash
pnpm test
pnpm lint
pnpm build
pnpm smoke https://substack.com/@alialfredji 1 50 4
```

The smoke command takes a profile URL, days, requests per minute, and concurrency.
The scanner uses public Substack endpoints, so it can break if Substack changes them.

## Docs

- [Saved reports and sharing](docs/reports.md): report URLs, sitemap, browser cache.
- [Google Analytics](docs/analytics.md): optional tracking and which events are sent.
- [Package for a Node server](docs/deployment.md): Docker, Compose, storage.

## License

MIT. See [LICENSE](LICENSE). Copyright Ali Alfredji.
