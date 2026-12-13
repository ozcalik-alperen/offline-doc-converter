# Offline Document Converter, PDF Editor & Local Neural Translator — Showcase

A privacy-first Windows desktop utility (**Electron** + **React**) built to convert, edit, OCR, and translate technical documents locally on a workstation — eliminating third-party cloud uploads and file-size quotas.

![Offline Document Converter Demo](docs/converter_demo.gif)

---

## Problem & Motivation

While working with large engineering reports, scanned technical standards, and datasheets, web-based PDF and translation services repeatedly imposed strict page/file-size limits and required uploading files to external servers. I built this offline desktop application for daily personal use so the entire document workflow stays on the local machine.

---

## Key Capabilities

* **Multi-Format Document Conversion:** Local conversion across `PDF`, `DOCX`, `PPTX`, `XLSX`, `JPG`, `PNG`, and `WebP` with embedded Unicode font rendering (full Turkish character coverage).
* **Built-in PDF Workspace:** Merge multiple documents, split or compress PDFs, highlight passages, and edit text directly inside PDF pages.
* **Offline OCR for Scanned Documents:** Extracts selectable text from scanned PDFs and images locally using bundled `Tesseract` language data (`TR` / `EN`) without internet access.
* **Offline Local Neural Translation (`NLLB-200`):** Runs a downloadable local translation model via `Transformers.js` to translate documents offline while preserving layout.
* **Code-to-Doc Report Builder:** Renders structured Python/HTML document scripts directly into formatted `PDF`, `DOCX`, or `PPTX` technical summaries with plots and tables.

---

## Architecture Summary

* **Desktop Runtime:** Electron (`contextIsolation: true`, `nodeIntegration: false`, isolated IPC bridge)
* **Frontend:** React 18 + Webpack 5
* **Local Processing Engines:** `pdf-lib`, `@pdf-lib/fontkit`, `pdfjs-dist`, `tesseract.js`, `docx`, `mammoth`, `pptxgenjs`, `xlsx`, `@huggingface/transformers`

---

> *This repository is a visual project showcase. Source code is kept private and available for live demonstration upon request.*
