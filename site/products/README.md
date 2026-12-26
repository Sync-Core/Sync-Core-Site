# Product screenshots

Real screens of each product, used by the product page slider and the
product cards. Each screen is saved twice: `<file>-800.webp` and
`<file>-1280.webp` (same file name as in `src/data/products.ts`).

Rules: demo or sample data only, never a customer's records; captions say
plainly what the screen shows; no edits that add features the product does
not have.

Where the current screens came from (Dec 2026):

- vitaan-erp: frames from the VITAAN ERP demo video (desktop app with demo
  data), cropped to the app window.
- savitashi-printing-studio: the app run from the main branch with its local
  test profile and the built-in phone stand and tray templates.
- cinelvora: the app run from the main branch. Only setup screens so far:
  story, image and video screens need real AI providers to show real output.
- fullsnap-pro: the demo screenshots from the FullSnap Pro website.

Product logos (`logo.svg` or `logo-128.png`, set by `logo` in
`src/data/products.ts`) are copied unchanged from each product's own
repository and shown in the home page hero:

- cinelvora: `public/brand/cinelvora-icon.svg` in Sivamani-18/Cinelvora.
- savitashi-printing-studio: `public/mark.svg` in
  Sync-Core/Savitashi-Printing-Studio.
- fullsnap-pro: `extension/icons/icon-128.png` in TigerDev-Studio/FullSnap-Pro.
- vitaan-erp: uses the SyncCore mark itself, by choice.
