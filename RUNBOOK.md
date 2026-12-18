# SAM.gov feed runbook

## Where the settings live
- GitHub Actions secrets: `SAM_GOV_API_KEY`, `ROBIN_INGEST_SECRET`
- GitHub Actions variable: `SAM_NAICS_CODES` = `561410,541910,541930,561492`
- Base44 secrets (Robin app, robin.base44.app): `SAM_GOV_API_KEY`, `ROBIN_INGEST_SECRET` (same value as in GitHub)
- Robin screening policy: Base44 > Data > ContractingPolicy

## Changing a Base44 secret (observed behavior, not documented by Base44)
On 2026-12-16 a newly saved Base44 secret did not reach the live ingest function until Robin was republished: run 2 still failed about 20 minutes after the secret was saved, and the run after republishing succeeded. Treat this as a working hypothesis.
1. Save the secret in Base44.
2. Publish only unlocks after a code change, so ask the Base44 builder for a harmless change (for example a comment line).
3. Publish Robin.
4. Run the workflow manually and check the log.
If a secret change ever works without republishing, this hypothesis was wrong.

## SAM.gov API key renewal (next due around March 14, 2027)
SAM.gov public API keys expire every 90 days. On 2026-12-16 the key showed 88 days left.
1. sam.gov > Account Details > Public API Keys. Click the eye icon first, then copy the key.
2. Paste it into Base44 (`SAM_GOV_API_KEY`) and into the GitHub Actions secret `SAM_GOV_API_KEY`.
3. Republish Robin (see above).
4. Run the workflow manually and check the log.

## Reading a run log
- "notice types" lines: only Solicitation, Combined Synopsis/Solicitation, Presolicitation and Sources Sought should appear.
- SAM.gov HTTP 401: the SAM key is wrong or expired.
- Robin HTTP 401: `ROBIN_INGEST_SECRET` differs between GitHub and Base44.
- Robin HTTP 503: Robin cannot see `ROBIN_INGEST_SECRET`; republish Robin.
- Success ends with Robin's response, e.g. `{"ok": true, "received": 4, "created": 0, "duplicates": 4, ...}`.
