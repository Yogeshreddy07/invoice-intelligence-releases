# Invoice Intelligence Desktop 1.0.25

Released December 10, 2026.

- Approved invoices are saved to the Output Folder, and the original moved to Completed, shortly after approval without waiting for a schedule. Manual uploads work the same way as folder invoices. This does not read the Raw Invoice Folder or use credits.
- Invoices uploaded in the browser are also copied to this computer: to Processing until they are exported, or to Completed if they already were.
- All four folders (Raw Invoice, Processing, Completed and Output) are now required before automation runs.
- JSON exports: `file_url` opens the original invoice after sign-in and works from any computer; `local_file_url` points to the copy on this computer. Unknown locations are left out rather than written as `null`.
- The installed version is shown as a badge.

Download: [Windows installer](downloads/InvoiceIntelligence-Setup-1.0.25.exe)

SHA-256: `a45612c9c8eae157c82ca6b1d3b06e7b33b2507ab36833580d2e917334063558`

Size: 84,464,737 bytes.

This Windows installer is unsigned; Windows may show Unknown Publisher or SmartScreen. Install and restart the desktop app.
