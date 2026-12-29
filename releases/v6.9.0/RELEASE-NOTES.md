# PeakNet Tenant Access 6.9.0

Adds ScreenConnect connection-time reporting from CSV, available from the left navigation and selected customer's workspace. No API credentials are required.

- Company totals across computers, with computer and connection detail.
- Rolling 1, 3, 6 and 12 month periods and custom inclusive dates in the configured time zone.
- Optional upward rounding to 15 minutes per connection or company total.
- Explicit technician selection. Guest/agent uptime is excluded.
- Bulk computer-to-customer assignment when the export lacks company information.
- Raw connection minutes, elapsed minutes without overlap, approved minutes and rounded billable minutes are separate measures.
- Possible forgotten connections near the configurable two-hour threshold and longer connections are held for review. Users can approve, exclude or correct duration with a reason; original data is retained.
- Imports, company assignments and review history are shared through the configured Clients storage. Same-file imports are idempotent and repeated connection rows across overlapping exports are not counted twice. Concurrent conflicting reviews and mappings require resolution.
- Danish date parsing, DST ambiguity detection, export-limit warnings and explicit coverage limitations. Partial exports never certify a complete year.

Validation: 36 targeted source-reconciliation and regression checks, 33 PowerShell source syntax checks, full main-app startup/navigation/shutdown, populated and empty customer import-workspace rendering, signed package verification, isolated full installation/rollback with a locked unchanged icon, and legacy Windows PowerShell to PowerShell 7 update handoff.

Application files only. Customer imports, mapping/review records, settings, credentials and private signing material are excluded from public release artifacts.
