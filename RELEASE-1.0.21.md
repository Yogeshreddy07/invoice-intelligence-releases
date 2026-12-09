# Invoice Intelligence Desktop 1.0.21

Released December 9, 2026.

- JSON includes `source_document` with `file_name`, `file_path` and `file_url`.
- A single-invoice export includes it at the top level; each document and invoice row also carries its own source so batch integrations preserve the correct association.
- The path is the actual saved Completed location, including collision-safe filename suffixes. Local file URLs encode spaces and special characters. A supplied direct cloud file URL is preserved separately from the web review page.
- Completed folder paths and URLs remain available in document metadata.
- JSON appears only after originals reach their final saved location. Failed moves do not publish stale Processing paths.

Download: [Windows installer](downloads/InvoiceIntelligence-Setup-1.0.21.exe) | [Sample JSON](SAMPLE-1.0.21.json)

SHA-256: `9aecea83574e0b880f5c6d637bb4e5b9b53902e2d431823994adab4de98387e2`

Size: 84,462,379 bytes.

This is the final 1.0.21 package including the requested `source_document` structure. The installer follows the existing unsigned Windows distribution; Windows may show Unknown Publisher or SmartScreen. Install and restart the desktop app. Local file URLs reference your computer or shared network, not a publicly hosted file. The sample uses illustrative data.
