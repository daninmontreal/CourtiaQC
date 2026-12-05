# Client Intake Form / Formulaire client

A single-file, client-facing intake form for insurance clients (drivers / vehicles / properties).
The client fills it in on their own phone or computer, taps **Copy**, and pastes the text into a
message (WeChat, SMS, email) to their broker. The broker pastes that text into the Insurance
Intake Assistant, which turns it into filled cards automatically.

- **Files:** `index.html` + `licence.js` (licence parsing) + `vin.js` (VIN decoding) + `libs/`
  (Tesseract OCR engine) — no build step, no server code. Upload ALL of them, keeping the
  folder structure.
- **Built-in parsing (on the client's device):** the driver section scans a licence photo
  (OCR) and fills the fields; the vehicle section decodes the VIN online. A checkbox at the
  top — “Auto-parse” — decides whether parsing runs automatically or only via the buttons.
- **Privacy:** everything stays in the client's browser. Nothing is uploaded, stored, or tracked.
  The page works fully offline once loaded.
- **Languages:** Français (default) / English / 中文 — the client picks; the copied text uses the
  labels of the chosen language, and the broker's tool understands all three.
- **Fields:** drivers (licence photo scan or typing: name, date of birth, licence no., sex,
  address), vehicles (VIN with auto-decode, model, year purchased — no plate), properties
  (address, heating, oil-tank year, roof year, mortgage lender). Clients can add several
  drivers / vehicles / properties.
- **Default language:** Chinese; clients can switch to Français / English at the top. The
  copied text uses the labels of the chosen language; the broker's tool reads all three.

## Deploy on GitHub Pages

1. Create a **public** repository (suggested name: `client-intake-form`).
2. Upload `index.html`, `licence.js`, `vin.js` and the whole `libs/` folder (and this README if you like) to the repository root.
3. Settings → Pages → Deploy from a branch → `main`, `/(root)` → Save.
4. After a minute the form is live at `https://<username>.github.io/client-intake-form/`.
   Send that link to clients.

## Updating

Replace `index.html` with the new version and push — Pages redeploys automatically.
Note: GitHub Pages caches files for up to 10 minutes; clients may see the previous
version briefly after an update.
