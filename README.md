# Dscpt's Local OCR Image Converter

A 100% client-side, privacy-first single-page web application for extracting text and documents from images using **Tesseract.js** (WebAssembly) and HTML5 canvas preprocessing. No data or images are ever uploaded to external servers.

---

## 🌟 Key Features

- **Top Compact Upload Banner**: Drag and drop images, click to browse, or paste directly from your clipboard (`Ctrl+V` / `Cmd+V`) anywhere on the page.
- **Original vs. Processed Image Preview**: Toggle between the raw loaded image and the preprocessed image (upscaled, grayscale, high contrast) in real-time.
- **Advanced Preprocessing & Layout Tuning**: 
  - **Page Segmentation Modes (PSM)**: Tailor OCR layout recognition (e.g., Sparse Text / Diagrams `PSM 11`, Fully Automatic `PSM 3`, Single Block `PSM 6`, etc.).
  - **Image Enhancements**: 2x Upscaling, Grayscale conversion, High Contrast, and B&W Thresholding designed to dramatically improve OCR accuracy on flowcharts, diagrams, and screenshots.
- **Multi-Language Support**: English, French, German, Spanish, Italian, Portuguese, Dutch, Russian, Japanese, and Chinese (Simplified).
- **Interactive Output Editor**: Live word and character counts, copy to clipboard, and instant export options (.txt, .md, .html).

---

## 🚀 How to Run Locally

1. Download or clone `ocr-converter.html`.
2. Double-click the file to open it directly in any modern web browser (Chrome, Firefox, Edge, Safari).
3. (Optional) Run a local static server if required by your environment:
   ```bash
   python3 -m http.server 8000
   ```
   Then navigate to `http://localhost:8000/ocr-converter.html`.
