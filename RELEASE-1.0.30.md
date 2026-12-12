# Invoice Intelligence Desktop 1.0.30

Released December 12, 2026.

- Every newer desktop release is mandatory. A popup blocks the workspace until the update is installed; there is no skip or remind-later option.
- Updates are checked before opening the workspace and every five minutes. Known required updates remain required after restarting the app or a failed download. Retry and Quit remain available.
- Original invoices for interactive exports are downloaded and SHA-256 verified for the selected organization, including manually uploaded invoices in a second organization without its own background watcher.
- Excel, CSV and JSON use the existing configured output format for every authorized organization. JSON includes the verified original file path.
- Existing accounts, credentials, and invoice folders are preserved.

Download: [Windows installer](https://github.com/Yogeshreddy07/invoice-intelligence-releases/releases/download/desktop-v1.0.30/InvoiceIntelligence-Setup-1.0.30.exe)

SHA-256: `8e57201b5f5754a7373ecccf9e541c09a2bbbe7d0fb09b28729f54164d240274`

Size: 84,467,639 bytes.

Validation: 494 console tests, 419 desktop tests and 145 relevant API tests passed. The console production build, native mandatory-update dialog and install-button smoke test, packaged Excel export, and packaged endpoint/content checks passed.

This Windows installer is unsigned; Windows may show Unknown Publisher or SmartScreen, as with the previous release. Install and restart the desktop app.
