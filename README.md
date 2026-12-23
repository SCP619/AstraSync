![AstraSync Logo](docs/assets/astrasync-logo.jpeg)

# AstraSync

Spectrum screening for the Finnish Transport and Communications Agency (Traficom).
Built for the Since AI 2026 Traficom challenge, "Saving Earth from Space Interferers Using Radio Frequencies".

## The problem

Every two weeks the ITU publishes the BR IFIC: thousands of new and changed satellite and terrestrial
frequency notices from administrations worldwide. Traficom must find the few that could affect radio use in
Finland, check them against the applicable criteria, and respond to the notifying administration in time.
Doing this by hand is slow, inconsistent and hard to audit.

## What AstraSync does

- **Acquires and parses** ITU Space IFIC (SNS) and Terrestrial BR IFIC issues, verifying SHA-256 and
  reconciling counts with the ITU ReadMe.
- **Screens relevance to Finland**: frequency overlap with the Traficom M4 allocation table and the
  challenge's frequencies-of-interest workbook (with bandwidth-mismatch and licence-class normalization),
  service match, geography and change detection against the previous issue.
- **Terrestrial (IFIC 3076)**: ITU-R P.1546-6 field strength (validated on 54 ITU reference cases) along
  Finland's land borders and territorial-sea outer limit, compared with ECC T/R 25-08 A1.2.3 coordination
  thresholds (applied above 470 MHz as an organizer-approved extension).
- **Space (IFIC 3074)**: worst-case free-space PFD over a 500-point Finland grid (GSO) or reachable
  elevations (NGSO), compared with ITU Radio Regulations Article 21 Table 21-4 (Edition of 2024).
- **Cases and evidence**: reviewable cases with provenance, append-only expert review, evidence export.
- **AI assistance on your own machine**: drafts and answers to questions about a case, produced by a local
  model (Ollama via n8n), grounded in case evidence; citations and numbers are checked server-side.
- **Security**: OIDC sign-in, deny-by-default authorization, tenant isolation, classification and
  source entitlements on every request.

Results are screening results for expert review, never findings of harmful interference or non-compliance.

## Results

Separate evaluation outputs for the two challenge issues: [`evaluation/`](evaluation/README.md)
(CSV, XLSX, JSON, Markdown reports with full provenance).

## Using AstraSync

### Web / Windows desktop

You need Git, Python 3.11 and Node.js 22. Run every command from the repository root (PowerShell).

1. Get the code and install the backend:

   ```powershell
   git clone https://github.com/SCP619/AstraSync.git; Set-Location AstraSync
   py -3.11 -m venv traficom-integration\backend\.venv
   traficom-integration\backend\.venv\Scripts\python -m pip install -r traficom-integration\backend\requirements-dev.lock -r astrasync-core-lib\requirements.lock
   traficom-integration\backend\.venv\Scripts\python -m pip install --no-deps -e traficom-integration\backend -e astrasync-core-lib
   ```

2. Install the UI:

   ```powershell
   npm --prefix traficom-integration\ui ci
   ```

3. Start the backend (identity provider, API and worker) and leave it running:

   ```powershell
   traficom-integration\backend\.venv\Scripts\python traficom-integration\backend\tests\support\dev_stack.py all
   ```

4. In a second terminal, start the UI:

   ```powershell
   npm --prefix traficom-integration\ui run dev
   ```

5. Open http://127.0.0.1:5173 and choose a persona (development sign-in, no passwords). For the judge
   demonstration without sign-in, open http://127.0.0.1:5173/demo (synthetic data).

On Linux or macOS, use `python3.11 -m venv`, `.venv/bin/python` and forward slashes.

Pages: Dashboard, AI agent, Cases (Overview, Methods, Criteria, Evidence, Draft and review, Ask),
IFIC issues, Finland relevance, Alerts, Source library, Upload, Users and access.

Optional local AI: import the workflow in `traficom-integration/n8n/` into n8n and set the
`ASTRASYNC_LLM_*` variables listed in the [backend README](traficom-integration/backend/README.md).
If ports 8800, 8801 or 5173 are taken, the same README explains how to change them.

The Windows desktop package (Tauri) is built in CI and is unsigned.

### Android

The Android app (Capacitor) is built in CI and shares the web UI. It connects to an AstraSync backend
and identity provider reachable from the device. Push notifications are not configured. Device steps:
[`traficom-integration/ui/DEVICE_TESTING.md`](traficom-integration/ui/DEVICE_TESTING.md).

## Documentation

| Topic | Document |
| --- | --- |
| IFIC pipeline | [`docs/architecture/IFIC_PIPELINE.md`](docs/architecture/IFIC_PIPELINE.md) |
| Record store (Parquet/DuckDB) | [`docs/architecture/STAGE6_RECORD_STORE.md`](docs/architecture/STAGE6_RECORD_STORE.md) |
| Backend configuration | [`traficom-integration/backend/README.md`](traficom-integration/backend/README.md) |
| Organizer clarifications | [`docs/TRAFICOM_CHALLENGE_CLARIFICATIONS.md`](docs/TRAFICOM_CHALLENGE_CLARIFICATIONS.md) |
| Installation and custom ports | [`INSTALLATION_GUIDE.md`](submission/AstraSync_Traficom_Final/05_Code_Repository/INSTALLATION_GUIDE.md) |
| UI and native clients | [`traficom-integration/ui/README.md`](traficom-integration/ui/README.md) |
| Operations runbook | [`docs/operations/RUNBOOK.md`](docs/operations/RUNBOOK.md) |

## Tests

```powershell
Push-Location traficom-integration\backend; .venv\Scripts\python -m pytest; Pop-Location
Push-Location astrasync-core-lib; ..\traficom-integration\backend\.venv\Scripts\python -m pytest; Pop-Location
npm --prefix traficom-integration\ui test
```

## Technology stack

Python 3.11, FastAPI, SQLAlchemy/Alembic, PostgreSQL (SQLite in development), Parquet + DuckDB; React 18,
TypeScript, Vite, Tailwind; Tauri 2 (Windows), Capacitor 7 (Android); Ollama + n8n for local AI.

## Known limitations

No terrain data for P.1546; space PFD is a worst-case upper bound (not EPFD); some Table 21-4 entries are
not applied where applicability cannot be established; no production identity provider is configured.

## Licence

See [`LICENSE.md`](LICENSE.md). Third-party data keeps its own terms (ITU, Traficom open data CC BY 4.0,
Natural Earth public domain).
