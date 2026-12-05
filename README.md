<h1 align="center">🖼️ PixelShrink</h1>

<p align="center"><b>Resize photos to an exact KB size, make passport and visa photos in 40+ official sizes, and remove backgrounds with AI. All on your phone.</b></p>

<p align="center">
  <a href="https://imtiazkarim.com/tools/pixelshrink/"><img src="https://img.shields.io/badge/Open_the_tool-imtiazkarim.com-e2552c?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open the tool"></a>
  <img src="https://img.shields.io/badge/AI-on_device-1f9d55?style=for-the-badge" alt="AI on device">
  <img src="https://img.shields.io/badge/Uploads-none-16203f?style=for-the-badge" alt="No uploads">
</p>

<p align="center">
  <img src="docs/mobile.png" alt="PixelShrink on a phone" width="300">
</p>

## Why I built it

Online forms in Bangladesh often ask for a photo "under 100 KB" or "300 × 300 pixels", and passport and visa sites each have their own size rules. Most resizer sites are full of ads and upload your photo to their server. PixelShrink does it all in the browser.

## What it does

**Resize**
- Hit an exact file size in KB, or exact pixel dimensions
- 40+ ready-made passport and visa photo sizes, from Bangladesh and India to the US, UK and Schengen
- Works on several photos at once, including iPhone HEIC photos

**Edit and colour**
- Filters, one-tap auto fix and alignment

**Remove background**
- AI cut-out at full size, running on the phone itself

## How it works

| Job | Technology |
|---|---|
| Background removal | [IS-Net](https://github.com/xuebinqin/DIS) model running with [ONNX Runtime Web](https://onnxruntime.ai/) (WebAssembly) |
| iPhone HEIC photos | [heic-to](https://www.npmjs.com/package/heic-to) |
| Resizing and editing | Canvas API |

The AI model (about 47 MB) downloads once on first use and is then cached by the browser, so later visits work fast and offline.

```bash
# run locally
python3 -m http.server 8000
# then open http://localhost:8000
```

## Author

Built by **[Mohd Imtiaz Karim](https://imtiazkarim.com)**, Direct Channel Manager at Robi Axiata, as part of my move into business analytics. More of my work is on my [GitHub profile](https://github.com/imtiaz99000).

## License

© 2026 Mohd Imtiaz Karim. All rights reserved.

This code is shared publicly so you can see how it works and use the live tool. It is not open source: please do not copy, modify, redistribute or use it in your own projects without written permission. The third-party libraries it uses keep their own licenses.
