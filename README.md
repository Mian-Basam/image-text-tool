<div align="center">

# Image Text Tool

### Add richly formatted text to any image, with Google Docs-style editing, right in your browser

![HTML5](https://img.shields.io/badge/HTML5-Canvas-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Offline](https://img.shields.io/badge/Works-Offline-22C55E?style=for-the-badge)
![Privacy](https://img.shields.io/badge/Images-Never_uploaded-4F46E5?style=for-the-badge)

<p><a href="https://mian-basam.github.io/image-text-tool/"><b>▶ Open the live tool</b></a></p>

<img src="assets/screenshot.png" alt="Image Text Tool screenshot" width="860">

</div>

---

## Features

### Edit text like a document (Google Docs-style)

- **Rich text editor:** select any words and style just those, or style the whole text when nothing is selected.
- **Bold, italic, underline, strikethrough**, text **colour** and **highlight** colour, per selection.
- **20+ fonts**, including Google Fonts (Montserrat, Poppins, Playfair Display, Bebas Neue, Pacifico…) and **Urdu / Arabic** (Noto Nastaliq Urdu, Noto Naskh Arabic).
- **Per-selection size** (50% to 300%) on top of a base size.
- **Bulleted and numbered lists** with proper hanging indents.
- **Alignment:** left, centre, right and justify.
- **Line spacing, letter spacing, text case** (UPPER, lower, Title) and **right-to-left** direction.
- **Text boxes that wrap** at a width you choose.

### Design on the image

- **Click to add** text anywhere, **drag** to move, **double-click** to edit.
- **Handles:** corner to resize, side to change the wrap width, top to rotate (Shift snaps to 15°).
- **Outline**, **drop shadow** (colour, blur, offset) and a **background box** (fill, opacity, padding, rounded corners, border).
- **Layer opacity**, rotation, and a **layers panel** to reorder, hide, lock, duplicate and delete.

### Workflow

- **Undo / redo** (Ctrl+Z / Ctrl+Y) and keyboard shortcuts.
- **Open images** by button, drag and drop, or paste; or start from a **blank canvas** with social-media presets.
- **Zoom** (fit, 25% to 200%).
- **Save project** to a file and **open it later** to keep editing.
- **Download** at full resolution as PNG, JPG or WebP.
- **Private:** everything runs in your browser; images never leave your computer. Works offline (Google Fonts need internet the first time; system fonts always work).

## Quick start

### Option 1: Use it online

Open **https://mian-basam.github.io/image-text-tool/**. That's it.

### Option 2: Run it offline on your computer

1. Download this repository: click the green **Code** button → **Download ZIP**, then unzip it.
   (Or clone it: `git clone https://github.com/Mian-Basam/image-text-tool.git`)
2. Double-click **`index.html`**. It opens in your default browser and works without internet.

The whole app is a single file with no dependencies, so you can also copy `index.html` anywhere (a USB stick, your desktop) and it will still work.

### Option 3: Serve it locally (optional)

If you prefer a local web server:

```bash
cd image-text-tool
python -m http.server 8000
# then open http://localhost:8000
```

## How to use

| Step | Action |
|---|---|
| 1 | Click **Open image** (or drag / paste one), or **Blank canvas** to start fresh |
| 2 | Click anywhere on the image to place a new text box, then type in the **Text** editor |
| 3 | Select words in the editor and use the toolbar to style them, just like Google Docs |
| 4 | Set alignment, spacing, wrap width, outline, shadow and background box |
| 5 | Drag to move; use the handles to resize, set the width or rotate |
| 6 | **Save project** to continue later, or choose a format and **Download** |

**Keyboard shortcuts**

| Keys | Action |
|---|---|
| Ctrl/Cmd + B / I / U | Bold / italic / underline (in the editor) |
| Ctrl/Cmd + Z, Ctrl/Cmd + Y | Undo, redo |
| Ctrl/Cmd + D | Duplicate the selected text |
| Arrow keys (Shift = 10 px) | Move the selected text |
| Enter | Edit the selected text |
| Delete / Backspace | Delete the selected text |
| Esc | Leave the editor |

## Project structure

```text
image-text-tool/
├── index.html          # the complete app (HTML, CSS and JavaScript in one file)
├── assets/
│   └── screenshot.png  # README screenshot
├── .nojekyll           # serve the files as-is on GitHub Pages
├── LICENSE
└── README.md
```

## How it works

The image is drawn onto an HTML `<canvas>` at its full resolution. Each text layer stores its rich text as HTML (from a `contenteditable` editor) plus layer settings (position, width, spacing, effects). To draw a layer, the tool reads the formatted text into "runs" (pieces of text with the same style), wraps them into lines at the chosen width, and paints them onto the canvas with outlines, shadows, highlights and decorations. Downloading renders the final canvas with `canvas.toBlob()`, so the output keeps the original image size. Projects are saved as JSON (image + layers). No libraries, no build step, no server.

## Browser support

Works in current versions of Chrome, Edge, Firefox and Safari, on desktop and mobile.

## Responsible use

Please use this tool for your own images: thumbnails, social posts, slides, memes, annotated screenshots and similar. Don't use it to alter official documents such as certificates, letters, IDs or receipts.

## License

Released under the **Mian Basam Ahmad License**; see [LICENSE](LICENSE).

---

<div align="center">

**Built by [Mian Basam Ahmad](https://github.com/Mian-Basam)** · Software Engineer & Tech Lead

[![Blog](https://img.shields.io/badge/Blog-mian--basam.github.io-222222?style=flat-square&logo=githubpages&logoColor=white)](https://mian-basam.github.io) [![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mian-basam-ahmad-68b997147/) [![GitHub](https://img.shields.io/badge/GitHub-Mian--Basam-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Mian-Basam)

<sub>If this tool helped you, consider giving it a ⭐</sub>

</div>
