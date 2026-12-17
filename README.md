# Countercheck

[Download the source, tests and evaluation code](countercheck-source.zip). Unzip the archive and run the commands below from the extracted folder.

Invoice review for independent grocers. Reconciles extracted invoice lines against an uploaded catalog, flagging unit-price differences and unknown SKUs. Includes a synthetic sample. No model provider is called by this version.

Run `python -m app.server`, visit `http://127.0.0.1:8000`, then load the sample or upload both files. PDF extraction requires Poppler's `pdftotext`. Catalog columns: `sku,name,unit_price`. Input assumes USD prices and matching units; review results against the original before relying on them. Only layout-preserving selectable-text PDFs with supported SKU table headings and recognized columns are currently supported. Missing or unsupported extraction is not a clean report. Run `python -m unittest discover -s tests`.

Do not put private data, provider credentials, or restricted benchmark assets in this repository. Future evaluation must keep extraction evaluation separate from catalog reconciliation, report the exact split and scorer, and report measured results even if they miss the target. No benchmark scores claimed yet.
