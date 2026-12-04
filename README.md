# Participant QR Generator

A static web page that makes a unique QR code for each participant from a CSV or Excel list. You can download each QR code as a PNG, or all of them as one ZIP file.

Everything runs in the browser. The participant list is never uploaded to any server.

## How to use

1. Open the page and upload a `.csv`, `.xlsx` or `.xls` file (the first sheet is used).
2. Check the **ID column** and **Name column**. They are detected automatically, and First name + Last name columns are combined.
3. Pick what the QR code contains. The default is `ID: 1023 | Name: Jane Doe`.
4. Click **Download PNG** on a card, or **Download all (ZIP)**.

The ZIP contains a `qr-codes/` folder with one PNG per participant, plus `participants.csv`, which lists each file name next to its ID, name and exact QR text.

Rows with no ID and no name are skipped. If two participants would get identical codes (for example, the same name with no ID), they are outlined in red. Tick **Add row number to duplicate codes** to make those codes unique.

## Hosting on GitHub Pages

1. Create a new repository and upload `index.html` and the whole `lib/` folder, keeping that folder structure.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, then pick the `main` branch and the `/ (root)` folder, and click **Save**.
4. After a minute or so the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Files

```
index.html            the app
lib/qrcode.js         qrcode-generator 1.4.4 (MIT) - QR encoding
lib/jszip.min.js      JSZip 3.10.1 (MIT) - ZIP creation
lib/xlsx.core.min.js  SheetJS 0.18.5 (Apache-2.0) - CSV/Excel reading
```

The libraries are bundled locally, so the page works without any CDN and also works offline once loaded.
