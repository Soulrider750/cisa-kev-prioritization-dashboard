# CISA KEV Prioritization Dashboard

A dependency-free Python application that retrieves, validates, analyzes, and visualizes the Cybersecurity and Infrastructure Security Agency's Known Exploited Vulnerabilities catalog.

**Project status:** Version 0.10.0 was deployed to production on 2026-12-11.
It adds browser-based search across the complete catalog and rejects
redirects during live-feed retrieval. See
[PUBLISHING_STATUS.md](PUBLISHING_STATUS.md) for the deployment record and
verification boundaries.

## Live dashboard

The public dashboard is available at
[kev.andrewedwards.tech](https://kev.andrewedwards.tech/).
[Search the complete catalog](https://kev.andrewedwards.tech/search.html).

[![Public CISA KEV Prioritization Dashboard showing its provenance, interpretation notice, and snapshot overview](docs/images/live-dashboard-overview.jpg)](https://kev.andrewedwards.tech/)

*Live public view captured on 2026-09-09. Catalog values change as CISA
updates the source feed.*

The deployment retrieves the approved CISA KEV feed twice daily, builds and
validates a complete candidate release, and atomically activates it only after
all publication checks pass. A failed refresh leaves the previous validated
release online. Public metadata records the catalog version, retrieval time,
record count, source, and SHA-256 digest of the preserved source snapshot.

### Application data flow

[![Architecture flowchart: CISA feed, scheduled Python refresh, validation and atomic publication, read-only NGINX, outbound Cloudflare Tunnel, and HTTPS browser delivery. Failed refreshes retain the previous validated release.](docs/images/kev-dashboard-data-flow.svg)](docs/images/kev-dashboard-data-flow.svg)

*Select the diagram to view it at full size. Data responses follow the arrows;
visitor requests travel in the reverse direction along the serving path.
The browser searches the published snapshot locally.*

The origin publishes no host port. Runtime design, monitoring, failure
behavior, and recovery boundaries are documented in
[docs/OPERATIONS.md](docs/OPERATIONS.md). The tested manual off-host backup and
isolated recovery workflow, including its limits, is documented in
[docs/BACKUP_RECOVERY.md](docs/BACKUP_RECOVERY.md).

## Engineering case study

The [public case study](docs/CASE_STUDY.md) explains the problem, constraints,
architecture, security decisions, failure handling, verification evidence,
lessons learned, and skills demonstrated while moving the project from a local
report to a live service.

Portfolio highlights include:

- strict validation and bounded retrieval for untrusted external data;
- transparent review signals and reproducible source provenance;
- serialized, atomic publication that preserves the last-known-good release;
- least-privilege containers, separated networks, and a private web origin;
- persistent systemd scheduling and structured operational evidence; and
- protected pull requests, Python 3.11–3.14 CI, and CodeQL analysis.

## Purpose

The project transforms CISA KEV data into a reproducible dashboard containing catalog trends and a transparent vulnerability review queue. This source tree also generates a separate search page for every record in the same validated catalog snapshot.

It demonstrates:

- defensive input validation;
- restricted HTTPS data retrieval;
- deterministic analysis;
- source provenance and SHA-256 integrity evidence;
- safe CSV and HTML generation;
- accessible, self-contained dashboard reporting and browser-based catalog search;
- automated testing across supported Python versions;
- an offline release-verification workflow; and
- a hardened container deployment with scheduled, last-known-good refreshes.

The dashboard does not calculate an organization's actual risk. Asset ownership, vulnerable versions, exposure, business impact, compensating controls, remediation status, and local threat intelligence are required for organization-specific prioritization.

## Requirements

- Python 3.11 or later
- No third-party runtime packages

## Quick start

### Build the deterministic offline demonstration

The included fixture is synthetic and exists only for repeatable testing:

```bash
python3 -m kev_dashboard \
  --input tests/fixtures/kev_sample.json \
  --as-of 2026-09-03 \
  --output-dir build/sample
```

Serve the generated files locally so the search page can load its JSON data:

```bash
python3 -m http.server 8000 \
  --bind 127.0.0.1 \
  --directory build/sample
```

Open `http://127.0.0.1:8000/` for the dashboard and
`http://127.0.0.1:8000/search.html` for the search page. Stop the server with
Ctrl+C. The fixture records are fictional.

### Build from current CISA data

```bash
python3 -m kev_dashboard \
  --output-dir build/live
```

The live command retrieves CISA's approved KEV JSON feed, validates the catalog, preserves the original snapshot, records its SHA-256 digest, exports normalized data, and generates the dashboard and search pages. The search page loads the preserved snapshot from the same origin; it does not query CISA directly from the browser.

Live results change as CISA updates the catalog.

## Command-line options

Display the complete help page:

```bash
python3 -m kev_dashboard --help
```

Important options include:

- `--input`: use a local catalog snapshot;
- `--source-url`: use an approved CISA HTTPS location;
- `--output-dir`: choose the build destination;
- `--as-of`: choose the reproducible analysis date;
- `--top-vendors`: control the vendor chart size;
- `--queue-limit`: control the visible review-queue rows;
- `--timeout`: control the live retrieval timeout; and
- `--version`: display the application version.

## Generated output

A successful build contains:

```text
index.html
search.html
search.js
data/
├── kev_snapshot.json
├── metadata.json
├── summary.json
├── vulnerabilities.csv
├── vendor_summary.csv
├── year_summary.csv
├── ransomware_summary.csv
├── forensic_triage_summary.csv
├── remediation_window_summary.csv
└── review_signal_summary.csv
```

Generated output is excluded from Git because it can be reproduced from the source snapshot and application code.

The search page reads every record in `data/kev_snapshot.json`. Use **Search
all catalog fields** to find text in a CVE, description, required action,
Notes, or another catalog field. CVE ID, vendor, product, and CWE filters use
case-insensitive partial matches. The date fields set an inclusive range on
the date the entry was added to KEV. Filters apply together, and results
update as you type.

Results are sorted by date added, newest first, with 25 entries per page.
Expand **View catalog details** for the full description, required action,
forensic triage, CWE, and Notes. HTTP and HTTPS URLs in Notes open their
information pages in a new tab. **Download full catalog CSV** includes every
entry, regardless of the filters on the page. The ransomware-use filter has
**Known** and **Unknown** values; Unknown does not mean that ransomware use
has been ruled out. Search is based on the current published snapshot, not an
organization-specific asset or risk assessment.

## Testing

Run the unit-test suite:

```bash
make test
```

Build the synthetic demonstration:

```bash
make sample
```

Run the complete offline release gate:

```bash
make verify
```

The verifier checks project metadata, repository hygiene, documentation, all unit tests, the complete command-line pipeline, expected artifacts, snapshot preservation, record counts, and SHA-256 evidence.

The offline verification process never contacts the live CISA feed.

## Methodology and limitations

The review queue uses transparent, deterministic ordering rather than an opaque risk score. See [docs/METHODOLOGY.md](docs/METHODOLOGY.md) for the complete methodology, review signals, export behavior, and limitations.

Every KEV entry already represents a vulnerability that met CISA's inclusion criteria. Placement in this dashboard does not prove that a particular organization owns the product, runs an affected version, is exposed, or has failed to remediate it.

## Official data source

Live data comes from CISA's public Known Exploited Vulnerabilities JSON feed:

https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json

This independent learning project is not affiliated with or endorsed by CISA.

## Synthetic-data notice

Every record under `tests/fixtures` is fictional and exists only for software testing. These records are not current threat intelligence and do not represent real vulnerabilities, vendors, or products.

## Security

Review [SECURITY.md](SECURITY.md) before reporting a security concern or processing untrusted catalog data.

## Publication status

Published versions are listed on the project's
[GitHub Releases page](https://github.com/Soulrider750/cisa-kev-prioritization-dashboard/releases).
The initial live deployment was verified on 2026-09-09. Source publication
and production promotion are separate operations.
Release history, evidence, and continuing safeguards are recorded in
[CHANGELOG.md](CHANGELOG.md), [PUBLISHING_STATUS.md](PUBLISHING_STATUS.md),
[RELEASE_WORKFLOW.md](RELEASE_WORKFLOW.md), and
[docs/OPERATIONS.md](docs/OPERATIONS.md).

## License

Application source code is available under the [MIT License](LICENSE). CISA catalog data remains subject to its original source terms and attribution.
