# Revel Kitchen tools

- `customer/`: public, no PIN. Holds a copy of the nutrition PDF from the `nutrition-guides` repo; replace it here when the guide changes. Menu PDFs are in `customer/menus/`; keep the same file names when replacing one, and update its first-page preview in `customer/img/`.
- `team/`: staff tools, opened with a store PIN.
- `owner/`: owner tools, costing and company map, opened with an owner PIN.

The team and owner pages are encrypted and generated; the PINs are not stored here.
