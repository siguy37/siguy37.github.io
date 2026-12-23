# Revel Kitchen tools

- `customer/`: public, no PIN. Holds a copy of the nutrition PDF from the `nutrition-guides` repo; replace it here when the guide changes. Menu PDFs are in `customer/menus/`; keep the same file names when replacing one, and update its first-page preview in `customer/img/`.
- `team/`: staff tools, opened with a store PIN.
- `owner/`: owner tools, costing and company map, opened with an owner PIN.

The team and owner pages are encrypted and generated; the PINs are not stored here.

`team/scan/` is the document scanner. `index.html` is the same file in both tools repos; `data.js` holds the site (rk or mt) and the encrypted Drive addresses, and the store keys are read from `team/maintenance/`, so keep that page in place. Scans go to the Carly workflow "Document scans (team tools) → filed in Google Drive", which names each PDF and files it under Team Scans in Drive. The scanner tile was added by hand to the tool list in `team/index.html`; keep it if that page is generated again.
