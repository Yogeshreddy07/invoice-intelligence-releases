# Invoice Intelligence Desktop 1.0.29

Released December 11, 2026.

- Manual Processing checks this computer's Raw, Processing, Completed and Output folders before uploading, including under All organizations. Missing or unwritable folders open setup and hold queued uploads until ready.
- Single and selected-bundle desktop exports wait for originals to reach Completed. An unavailable local original produces a clear retry message instead of an export with a missing file path.
- Fixed stale Processing paths when multiple invoice records share the same original.
- Review actions refresh after extraction completes. Review decisions follow invoices moved to their correct organization, and opening an older invoice can reconcile its review entry directly.
- JSON keeps the actual file path and online links; folder metadata and the saved_on_computer flag are omitted.

Download: [Windows installer](downloads/InvoiceIntelligence-Setup-1.0.29.exe)

SHA-256: `ed17bfd090adc6784fd668778114646bbc4e83c30195e71b29a4ea54719321be`

Size: 84,465,690 bytes.

Validation: 489 web-console tests, 414 desktop tests and 152 relevant API tests passed. The production web build and packaged endpoint/content checks passed.

This Windows installer is unsigned; Windows may show Unknown Publisher or SmartScreen. Install and restart the desktop app. Existing credentials and customer folders are preserved.
