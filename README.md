<div align="center">

# Image Text Tool

### Add styled text to any image, right in your browser: no install, no upload, no sign-up

![HTML5](https://img.shields.io/badge/HTML5-Canvas-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Offline](https://img.shields.io/badge/Works-Offline-22C55E?style=for-the-badge)
![Privacy](https://img.shields.io/badge/Images-Never_uploaded-4F46E5?style=for-the-badge)

<p><a href="https://mian-basam.github.io/image-text-tool/"><b>▶ Open the live tool</b></a></p>

<img src="assets/screenshot.png" alt="Image Text Tool screenshot" width="860">

</div>

---

## Features

- **Open images** by button, drag and drop, or paste (Ctrl/Cmd + V). PNG, JPG, WebP and GIF.
- **Click to add text** anywhere on the image; add as many text layers as you like.
- **Drag to move** text, or nudge it with the arrow keys (Shift = 10 px).
- **Style each layer:** font, size, colour, bold, italic, alignment, multi-line text.
- **Outline** (stroke width and colour) for readable text on busy backgrounds.
- **Background box** with adjustable colour and opacity.
- **Rotate** text from −180° to 180°.
- **Duplicate or delete** layers, and switch between them in the layer list.
- **Download** at the image's original resolution as PNG, JPG or WebP.
- **Private by design:** everything runs locally in your browser; images never leave your computer.
- **Light and dark mode**, following your system setting. Works on desktop and mobile.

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
| 1 | Click **Open image**, drag an image onto the page, or paste one |
| 2 | Click anywhere on the image to place a new text layer |
| 3 | Type your text in the **Text** box (press Enter for a new line) |
| 4 | Adjust font, size, colour, outline, background box and rotation |
| 5 | Drag the text to position it, or use the arrow keys |
| 6 | Choose a format and click **Download** |

**Keyboard shortcuts** (when the image is focused): arrow keys move the selected text, Shift + arrows move it faster, Delete / Backspace removes it.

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

The image is drawn onto an HTML `<canvas>` at its full resolution. Each text layer is stored as a small object (text, position, font, colours, rotation) and redrawn on top of the image whenever something changes. Downloading renders the final canvas with `canvas.toBlob()`, so the output keeps the original image size. No libraries, no build step, no server.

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
