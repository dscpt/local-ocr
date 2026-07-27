# Instructions for AI Agents (AGENTS.md)

This file provides architectural context and guidelines for any AI agent modifying or updating **Dscpt's Local OCR Image Converter**.

---

## 🏗️ Project Architecture

The project is structured as a zero-dependency, single-file HTML application (`ocr-converter.html`) containing embedded HTML, Tailwind CSS (via CDN), Lucide Icons, and vanilla JavaScript driving **Tesseract.js v5** via WebAssembly.

### Key Files in Workspace:
- `ocr-converter.html`: The core self-contained web application.
- `README.md`: User-facing documentation and usage guide.
- `AGENTS.md`: This file (guidelines for AI maintainers).
- `technical-overview.html`: Technical architecture, data flow, and Mermaid.js diagrams.

---

## 🛠️ Code Structure & Conventions (`ocr-converter.html`)

1. **Styling & UI Framework**:
   - Uses Tailwind CSS CDN for styling (`https://cdn.tailwindcss.com`).
   - Uses dark mode theme (`bg-slate-950`, `text-slate-150`, `bg-slate-900/60`, etc.).
   - Icons powered by Lucide (`https://unpkg.com/lucide@latest`).

2. **DOM Layout Order**:
   - **Header**: App title (`Dscpt's Local OCR Image Converter`).
   - **Section 1**: Compact top upload banner (drag & drop, file input, clipboard paste listener).
   - **Section 2 (Side-by-Side Grid)**:
     - *Left*: Loaded Document preview with Original / Processed toggle buttons and Remove button.
     - *Right*: OCR & Preprocessing options (Language select, PSM layout mode select, Preprocessing checkboxes, Extract Text button).
   - **Section 3**: Bottom Output section (Textarea, word/char counts, copy button, multi-format download dropdown).

3. **Core Processing Logic**:
   - **Clipboard & Drag/Drop**: Handled globally (`window.addEventListener('paste'`, etc.).
   - **Preprocessing Pipeline**: Uses HTML5 Canvas (`generatePreprocessedImage()`) to upscale (2x), grayscale, adjust contrast, and binarize before sending to Tesseract.
   - **Tesseract Worker**: Created via `Tesseract.createWorker(lang, 1, { logger })`, configured with `tessedit_pageseg_mode`, and terminated after recognition.

---

## ⚠️ Guidelines for Future Updates

1. **Maintain Self-Containment**: Do not introduce backend servers or external build steps unless explicitly requested. Keep the app working as a local static HTML file.
2. **Preserve Visual Flow**: Keep the top upload banner, middle side-by-side preview/options, and bottom output sections intact.
3. **Keep Documentation Synchronized**: Whenever you modify features, UI layout, or workflows in `ocr-converter.html`, remember to update `README.md`, `AGENTS.md`, and `technical-overview.html` accordingly.
4. **Cleanup Rule**: Never leave temporary uploaded user files or directories (such as `/home/user/uploads/`) in the workspace. Clean them up immediately after inspection.
