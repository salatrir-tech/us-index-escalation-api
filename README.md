# US Index Escalation API (beta)

Apply BLS CPI or PPI index changes to a lease or contract amount. Pure function over a bundled snapshot of BLS public data files, so no BLS calls at request time.

Endpoints: `GET /health`, `GET /v1/series`, `GET /v1/index`, `GET /v1/missing-month-options`, `POST /v1/escalate`.

Limits: calculation aid, not legal or accounting advice. Snapshot data (rebuild with `scripts/build_data.py`). BLS did not publish October 2025 CPI; the API refuses to guess unless `missing_policy` is set, and labels any substitution. PPI values flagged preliminary are blocked unless `allow_preliminary` is true. BLS.gov cannot vouch for the data or analyses derived from these data after the data have been retrieved from BLS.gov. Not BLS-sponsored; no BLS logo used.

Run: `npm ci && npm start` (set `RAPIDAPI_PROXY_SECRET` or `API_KEYS` in production). Test: `npm test`.
