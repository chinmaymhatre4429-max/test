# E-waste Identifier (static demo)

This is a minimal static web app that accepts an image or a short text description and attempts to identify common e-waste items, then shows guidance on how to recycle them.

How it works
- Uses TensorFlow.js MobileNet in the browser for image labelling.
- Maps labels and keywords to simple recycling guidance stored in `data/recycling.json`.

New chat UI
- The app now includes a WhatsApp-like chat interface. Open the page, send a text or attach an image and the bot will reply with predictions and recycling guidance.
- Messages and mappings are stored in your browser's localStorage so your history persists across reloads.

Exporting and applying mappings
- In Settings export the label map (`label_map.json`). To permanently add mapped labels to `data/recycling.json` so they are shared with the repo, run:

```powershell
node scripts/apply_label_map.js label_map.json
```

This creates a backup `data/recycling.json.bak` and updates the keywords.

Run locally
1. Start a static server from the project root. For example with Python 3:

```powershell
python -m http.server 8000
```

2. Open http://localhost:8000 in your browser and load `index.html`.

Notes and next steps
- MobileNet is a generic model and may not reliably identify all electronic components; for production use consider training a custom classifier or using an object-detection model.
- Add better UI, more recycling categories, and region-specific disposal instructions.

Bundle TFJS & MobileNet locally (recommended for GitHub Pages)
-----------------------------------------------
If you plan to publish this repository to GitHub Pages, bundling the TensorFlow.js and MobileNet vendor files locally makes the app more reliable (avoids CDN/network failures).

1. Run the helper script to download vendor files into `vendor/` (Windows PowerShell):

```powershell
.\scripts\fetch_vendors.ps1
```

2. Commit the created `vendor/` folder to the repo. `chat.html` prefers local `vendor/tf.min.js` and `vendor/mobilenet.min.js` and will fall back to CDN if the local files are missing.

3. Deploy to GitHub Pages. If the model still fails to load on the published site, open Developer Tools → Network and Console, copy errors, and paste them into an issue here.

Download Mobilenet model artifacts (fully offline model)
-----------------------------------------------------
Some TFJS models (including mobilenet) fetch additional binary weight files at runtime. To fully bundle the mobilenet model for offline use, run:

```powershell
.\scripts\fetch_mobilenet_model.ps1
```

This creates `vendor/mobilenet-model/model.json` and weight files under `vendor/mobilenet-model/`. Commit the `vendor/` folder so the site can load the model entirely from local files on GitHub Pages.

Applying label mappings to the repo mapping file
1. Use the web UI -> "Label mappings manager" -> Export label map. This downloads `label_map.json`.
2. In your project root run (requires Node.js):

```powershell
node scripts/apply_label_map.js label_map.json
```

This will back up `data/recycling.json` to `data/recycling.json.bak` and add mapped labels into the appropriate category's `keywords` array. Commit the updated `data/recycling.json` to make mappings permanent and shareable.
