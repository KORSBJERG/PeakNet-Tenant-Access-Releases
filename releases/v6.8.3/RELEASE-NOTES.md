# PeakNet Tenant Access 6.8.3

Fixes update failures from older installed launchers that start the updater in Windows PowerShell with incompatible module discovery. The updater now explicitly hands off to PowerShell 7 and calculates package/file SHA-256 through .NET streams without depending on the Get-FileHash command. Signed feed validation, publisher pinning and package/file hash checks remain required.

Update destination checks recognize Microsoft Cloud Files placeholders used by OneDrive. Junctions, symbolic links and unknown reparse tags remain rejected. This fixes compatibility with OneDrive installation directories while keeping path redirection checks.

Unchanged installed files are retained, allowing an unchanged icon to remain in place while another process has it open. Rollback attempts all affected files even when one restoration fails, and reports any remaining failures.

Validation: 51 targeted regression assertions, parsing of 30 PowerShell scripts/modules, pinned CMS signatures, all 38 packaged file hashes, full isolated installation with a locked unchanged icon, injected-failure rollback with Get-FileHash deliberately unavailable, and actual Windows PowerShell 5-to-PowerShell 7 child-process installation. OneDrive placeholder recognition, junction rejection and rollback continuation after a file failure were tested. No live customer API calls were needed.

Includes all 6.8.2 security and reliability changes. Customer data, credentials and private signing material are excluded from this release.

Existing installations with the old failing updater need the local updater repaired once, or the new application package installed into the existing application folder. Do not copy customer data into the release repository.

Reference for Cloud Files reparse tags: [Microsoft Windows protocol documentation](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-fscc/c8e77b37-3909-4fe6-a4ea-2b9d423b1ee4).
