# B&C Agent System v1: Diesel Prices and Load-Reduction Events

## Plain-English architecture

B&C v1 is a small, auditable data pipeline, not a fully autonomous multi-agent swarm. It collects candidate facts from trusted South African sources, verifies them against explicit rules, asks for human review when confidence is not high enough, and only then stores clean records.

The system has five simple parts:

1. **Source Registry**: a short list of approved sources and how each source should be read. For v1, diesel prices should start with official DMRE petroleum product price pages and files, while load-reduction events should start with Eskom distribution pages, Eskom notices, and named municipal notices where available.
2. **Collector Agent**: fetches new source pages or files on a schedule, saves the raw evidence, and creates draft observations. It does not write final facts.
3. **Verifier Agent**: checks each draft against source-specific rules, duplicate rules, date rules, unit rules, and confidence thresholds. It can approve, reject, or send the draft to a human review queue.
4. **Human Review Queue**: a lightweight table or spreadsheet-style admin screen for records that need judgement. The founder can approve, edit, or reject records with a reason.
5. **Structured Store**: stores only verified records, plus their evidence links, checksums, extraction version, reviewer, and verification decision so every number or event can be traced back to source evidence.

The important rule is: **raw evidence can be stored immediately, but structured facts cannot be published or inserted into the verified tables until they pass verification**.


## Source references used for v1 design

- DMRE fuel price structure page: https://www.dmre.gov.za/default.aspx?tabid=360
- DMRE petroleum product prices page: https://www.dmre.gov.za/energy-resources/energy-statistics-reports/petroleum-products/petroleum-product-prices
- DMRE petrol price archive page: https://www.dmre.gov.za/energy-resources/energy-sources/pretoleum/petrol-price-archive
- Eskom load-reduction distribution page: https://www.eskom.co.za/distribution/load-reduction/

## Source strategy

### Diesel prices

Use official sources first:

- DMRE fuel price structure and petroleum product price pages.
- DMRE petrol price archive and monthly diesel wholesale price files.
- Optional secondary sources, such as reputable logistics or fuel-market pages, only for alerts or cross-checking, not as the source of truth.

Initial diesel scope:

- Country: South Africa.
- Product: diesel.
- Grades: 50 ppm and 500 ppm where available.
- Price type: wholesale, retail, maximum retail, or other published label exactly as stated by the source.
- Geography: inland, coastal, or explicit zone/area if the source gives it.
- Effective date: the official price-effective date.
- Unit: cents per litre or rand per litre, normalized into both where possible.

### Load-reduction events

Use official or operator-owned sources first:

- Eskom load-reduction distribution pages and public notices.
- Eskom media statements where they mention load reduction.
- Municipality-owned websites, municipal social channels, or published PDFs for municipality-specific schedules.

Initial load-reduction scope:

- Event type: load reduction, not generic load shedding unless the source explicitly says load reduction.
- Affected area: province, municipality, township, suburb, feeder, or block as provided.
- Start and end time.
- Date and timezone.
- Stated reason, for example network protection, high-risk area, overloading, illegal connections, or non-payment, only when stated by the source.
- Source notice timestamp if available.

## Agent roles and boundaries

| Agent | Job | Allowed to do | Not allowed to do |
| --- | --- | --- | --- |
| Source Registry | Own the approved source list | Add source metadata, expected formats, and crawl frequency | Guess facts from unapproved pages |
| Collector | Fetch and snapshot evidence | Save raw HTML, PDFs, images, CSVs, and metadata | Write verified facts |
| Extractor | Turn evidence into draft records | Parse tables, PDFs, and notices into draft JSON | Mark records as verified |
| Verifier | Apply deterministic checks | Approve, reject, or route to review | Silently fix uncertain data |
| Human Reviewer | Make judgement calls | Approve, correct, reject, and explain | Approve without evidence |
| Publisher | Expose clean data | Serve API, CSV export, or dashboard | Read directly from raw evidence |

For a solo founder, these agents can be plain Python modules or scheduled jobs. They do not need separate services at first.

## Verification-before-storage workflow

1. **Fetch source**: the collector downloads a page or file and records URL, fetch time, HTTP status, content hash, and source ID.
2. **Snapshot raw evidence**: the raw file is saved in object storage or a local `raw_evidence` folder during development.
3. **Extract draft record**: the extractor writes a draft into a staging table with fields, evidence references, parser version, and confidence score.
4. **Run checks**: the verifier runs all mandatory checks for the record type.
5. **Decision**:
   - `approved`: insert into verified tables.
   - `needs_review`: keep in review queue.
   - `rejected`: keep the rejected draft and reason for audit, but do not publish.
6. **Publish**: only verified tables feed dashboards, APIs, and exports.

## Verification rules

### Shared rules

- The source must be in the Source Registry.
- The raw evidence hash must exist.
- The extraction must include a parser version.
- Dates must be parseable and timezone-aware where time is present.
- The same source record must not already exist with the same source ID, effective/event date, geography, product/event type, and evidence hash.
- A structured record must always keep a link back to raw evidence.

### Diesel rules

- Product must include diesel.
- Grade must be one of the known values when provided, such as 50 ppm or 500 ppm.
- Unit must be recognized and converted consistently.
- Effective date must not be missing.
- Price must be numeric and within a sanity range configured for cents-per-litre values.
- If multiple prices appear, each record must keep the exact source label, such as inland wholesale or coastal wholesale.
- If a monthly official record conflicts with an existing verified record for the same effective date and geography, send it to human review instead of overwriting.

### Load-reduction rules

- The source text must explicitly indicate load reduction or a named equivalent used by the official source.
- Start date and time must be present, unless the notice is only an active-area announcement; in that case, classify it as an `area_status` record instead of an `event` record.
- End date and time can be missing only if the source says the event is ongoing or open-ended.
- Affected geography must not be empty.
- Event duration must be within a configured maximum unless reviewed by a human.
- Load shedding records must not be stored as load-reduction events unless the source distinguishes them clearly.

## Loop prevention

The system avoids runaway automation by design:

- Every run gets a unique `run_id` and a maximum number of pages/files to fetch.
- Each source has a crawl interval, retry limit, timeout, and backoff policy.
- The collector stores content hashes and skips unchanged evidence.
- The extractor is idempotent: the same evidence hash and parser version cannot create endless duplicate drafts.
- The verifier never calls the collector directly. It only evaluates drafts already in staging.
- Records can move forward only through explicit states: `fetched`, `extracted`, `needs_review`, `approved`, `rejected`, `published`.
- A failed item is retried only a fixed number of times before it becomes `needs_review` or `failed_permanent`.
- The scheduler has a daily run cap and alert threshold.

## Audit model

Every record should answer these questions:

- Where did this value or event come from?
- When did B&C fetch the evidence?
- What exact file/page did B&C see?
- Which extractor version parsed it?
- Which verification rules passed or failed?
- Was there a human reviewer?
- Was the record later corrected, superseded, or rejected?

Minimum audit fields:

```text
record_id
record_type
source_id
source_url
evidence_id
evidence_hash
fetched_at
extracted_at
extractor_name
extractor_version
verification_status
verification_score
verification_rules_passed
verification_rules_failed
reviewer_id
reviewed_at
review_note
created_at
updated_at
supersedes_record_id
```

## Data model v1

### Tables

```text
sources
- source_id
- name
- owner_type: official | municipal | secondary | manual
- base_url
- record_types_supported
- trust_tier: 1 | 2 | 3
- crawl_frequency
- enabled

raw_evidence
- evidence_id
- source_id
- source_url
- fetched_at
- content_type
- storage_path
- evidence_hash
- http_status
- run_id

draft_records
- draft_id
- record_type
- source_id
- evidence_id
- extracted_payload_json
- extractor_name
- extractor_version
- confidence_score
- status: extracted | needs_review | rejected | approved
- verifier_output_json

verified_diesel_prices
- diesel_price_id
- source_id
- evidence_id
- effective_date
- geography_label
- product_label
- grade_ppm
- price_type
- price_cents_per_litre
- price_rand_per_litre
- source_label
- verification_status
- created_at
- supersedes_record_id

verified_load_reduction_events
- load_reduction_event_id
- source_id
- evidence_id
- event_date
- start_at
- end_at
- timezone
- province
- municipality
- area_label
- feeder_or_block
- reason_label
- event_status
- source_notice_timestamp
- verification_status
- created_at
- supersedes_record_id

review_actions
- review_action_id
- draft_id
- reviewer_id
- action: approve | edit_and_approve | reject
- note
- action_at
```

## Roadmap

### Phase 0: Design guardrails, one week

- Confirm first diesel sources and first load-reduction sources.
- Define v1 schemas and status transitions.
- Create the Source Registry manually.
- Decide where raw evidence lives during development.
- Decide what "good enough to publish" means.

### Phase 1: Manual-first prototype, one to two weeks

- Build a command-line importer that accepts one URL or local file at a time.
- Store raw evidence and drafts.
- Implement deterministic verification rules.
- Add CSV export from verified tables.
- Use a simple review CSV, SQLite table, or admin notebook.

### Phase 2: Scheduled collection, two weeks

- Add a scheduler for approved sources.
- Add unchanged-content detection.
- Add run caps, retries, and failure alerts.
- Add source-specific extractors for the first DMRE diesel source and first Eskom or municipality load-reduction source.

### Phase 3: Review and publishing, two weeks

- Build a small Streamlit or Flask admin page for review.
- Add verified-data API endpoints or downloadable CSVs.
- Add correction/supersession handling.
- Add a basic dashboard showing latest verified prices and current/recent load-reduction events.

### Phase 4: Hardening, ongoing

- Add more municipality sources only after v1 works reliably.
- Add screenshot/PDF text extraction when needed.
- Add source health monitoring.
- Add alerting for conflicting official data.
- Add unit tests with saved evidence fixtures.

## Code plan

Keep the codebase small and boring:

```text
bc_agent/
  __init__.py
  config.py
  db.py
  models.py
  sources.py
  storage.py
  collectors/
    base.py
    http.py
  extractors/
    diesel_dmre.py
    load_reduction_eskom.py
  verifiers/
    common.py
    diesel.py
    load_reduction.py
  review/
    queue.py
  publish/
    csv_export.py
  cli.py

tests/
  fixtures/
    raw_evidence/
  test_diesel_verifier.py
  test_load_reduction_verifier.py
  test_idempotency.py
```

### Recommended stack

- Python for collection, extraction, verification, and CLI.
- SQLite for v1 local development; Postgres later when publishing matters.
- SQLAlchemy or plain SQL, depending on founder comfort.
- Pydantic for draft payload validation.
- Requests/httpx for fetching.
- BeautifulSoup, pandas, and pdfplumber only where needed.
- Streamlit for the first review interface if speed matters.

## First build order

Build in this order to stay simple and auditable:

1. **Create schemas and status enums**: sources, raw evidence, draft records, verified diesel prices, verified load-reduction events, and review actions.
2. **Create Source Registry seed file**: add the first DMRE diesel source and first Eskom load-reduction source with crawl disabled until manual tests pass.
3. **Build raw evidence storage**: fetch one URL, save content, compute hash, and write `raw_evidence`.
4. **Build draft record creation**: manually parse one saved diesel file and one saved load-reduction notice into draft JSON.
5. **Build common verifier**: approved source, evidence exists, hash exists, date parseable, parser version present, duplicate check.
6. **Build diesel verifier**: validate product, grade, unit, effective date, price range, and conflict detection.
7. **Build load-reduction verifier**: validate event type, geography, dates, duration, and distinction from load shedding.
8. **Build approve/reject transition**: approved drafts insert into verified tables; rejected drafts keep reasons.
9. **Build CSV export**: export only verified diesel prices and verified load-reduction events.
10. **Add CLI commands**: `fetch-source`, `extract-evidence`, `verify-draft`, `review-draft`, and `export-verified`.
11. **Add tests with fixtures**: one happy path, one duplicate, one bad date, one missing evidence, and one load-shedding-not-load-reduction rejection.
12. **Only then add scheduling**: run with strict caps and skip unchanged evidence.

## Non-goals for v1

- No free-roaming web agent.
- No automatic publishing of unverified records.
- No machine-learning extraction until deterministic parsing is stable.
- No large municipality expansion until the founder can maintain the first two or three sources.
- No complex orchestration platform unless simple cron or scheduled jobs fail.

## Definition of done for v1

B&C v1 is done when a solo founder can:

- Add or disable a source in the Source Registry.
- Fetch official evidence and see the stored raw snapshot.
- Extract diesel prices and load-reduction events into draft records.
- See exactly why a draft passed, failed, or needs review.
- Approve a record before it reaches verified storage.
- Export verified data with evidence links and audit fields.
- Run the same job twice without duplicate records or infinite loops.
