# PeakNet Tenant Access 6.8.2

Security and reliability maintenance release, including the customer workspace and Branding Studio improvements from 6.8.1.

- Protect CSV text and column headers against spreadsheet formula interpretation in access reports, time exports, Huntress billing and Microsoft 365 licensing exports. Numeric amounts remain numeric.
- Validate authenticated API destinations for Huntress, Crayon and the MSP Graph catalog; do not follow redirects on those authenticated collection requests.
- Launch the updater using the app's PowerShell host, preserving PowerShell 7 support.
- Validate update inventory paths, reject reparse-point destinations and parse PowerShell modules before installation.
- Roll back changed files and remove files introduced by a failed update. Clean up temporary files and report rollback failures accurately.

Validation: 44 targeted regression assertions, syntax parsing of 30 PowerShell scripts/modules, Huntress and Crayon self-tests, mocked access-report traversal/escaping/redaction, Graph batch tests, isolated full-app startup/navigation/shutdown, publisher-pinned CMS signature verification, full package installation and injected-failure rollback. All passed. No live customer API calls were performed by these tests.

A targeted static security review found one low-severity spreadsheet-export issue, fixed in this release. The review was not an exhaustive audit or an independent penetration test.

The release contains application files only. Customer catalogs, credentials, reports, audit logs, time entries and private signing material are excluded.
