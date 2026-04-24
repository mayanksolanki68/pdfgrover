<p align="center">
  <img src="./logo.svg" alt="PDFGrover logo" width="96" height="96">
</p>

<h1 align="center">PDFGrover</h1>

<p align="center">
  <strong>PDF tools, rooted in privacy.</strong><br>
  38 PDF tools that run in your browser. No upload for most operations. No signup. Free forever.
</p>

<p align="center">
  <a href="https://pdfgrover.com"><strong>→ Visit pdfgrover.com</strong></a>
</p>

---

## What is PDFGrover?

PDFGrover is a free, privacy-first PDF toolkit at **[pdfgrover.com](https://pdfgrover.com)**.

Unlike Smallpdf, iLovePDF, PDF24, and Sejda — which upload every file to their servers, even for simple operations — PDFGrover runs most tools **100% in your browser** using `pdf-lib`. Your files never leave your device for those operations.

For heavier work that genuinely needs server-side processing (Office format conversions, OCR), files are automatically deleted within 30 minutes, never analyzed, and never shared.

## The 38 tools

### Core
- [Merge PDF](https://pdfgrover.com/merge-pdf)
- [Split PDF](https://pdfgrover.com/split-pdf)
- [Compress PDF](https://pdfgrover.com/compress-pdf)

### Convert
- [PDF to Word](https://pdfgrover.com/pdf-to-word)
- [Word to PDF](https://pdfgrover.com/word-to-pdf)
- [PDF to Excel](https://pdfgrover.com/pdf-to-excel)
- [PDF to PowerPoint](https://pdfgrover.com/pdf-to-ppt)
- [PowerPoint to PDF](https://pdfgrover.com/ppt-to-pdf)
- [PDF to JPG](https://pdfgrover.com/pdf-to-jpg)
- [JPG to PDF](https://pdfgrover.com/jpg-to-pdf)
- [PDF to PNG](https://pdfgrover.com/pdf-to-png)
- [PNG to PDF](https://pdfgrover.com/png-to-pdf)
- [PDF to HTML](https://pdfgrover.com/pdf-to-html)
- [HTML to PDF](https://pdfgrover.com/html-to-pdf)

### Edit
- [Edit PDF](https://pdfgrover.com/edit-pdf)
- [Sign PDF](https://pdfgrover.com/sign-pdf)
- [Fill PDF Forms](https://pdfgrover.com/fill-pdf-forms)
- [Add Watermark](https://pdfgrover.com/add-watermark)
- [Add Page Numbers](https://pdfgrover.com/add-page-numbers)

### Page operations
- [Rotate PDF](https://pdfgrover.com/rotate-pdf)
- [Delete Pages](https://pdfgrover.com/delete-pdf-pages)
- [Reorder Pages](https://pdfgrover.com/reorder-pdf-pages)
- [Extract Pages](https://pdfgrover.com/extract-pdf-pages)
- [Crop PDF](https://pdfgrover.com/crop-pdf)
- [Resize Pages](https://pdfgrover.com/resize-pdf-pages)
- [Organize PDF](https://pdfgrover.com/organize-pdf)

### Security
- [Protect PDF](https://pdfgrover.com/protect-pdf)
- [Unlock PDF](https://pdfgrover.com/unlock-pdf)

### Utility
- [Extract Text](https://pdfgrover.com/extract-text-from-pdf)
- [Extract Images](https://pdfgrover.com/extract-images-from-pdf)
- [OCR PDF](https://pdfgrover.com/ocr-pdf)
- [PDF to Grayscale](https://pdfgrover.com/pdf-to-grayscale)
- [Edit Metadata](https://pdfgrover.com/pdf-metadata-editor)
- [Flatten PDF](https://pdfgrover.com/flatten-pdf)
- [Repair PDF](https://pdfgrover.com/repair-pdf)
- [Compare PDFs](https://pdfgrover.com/compare-pdf)
- [Redact PDF](https://pdfgrover.com/redact-pdf)

## Why PDFGrover vs competitors

| | PDFGrover | Smallpdf | iLovePDF | PDF24 | Sejda |
|---|---|---|---|---|---|
| **Free tier limits** | Unlimited | 2 tasks/hr | Daily caps | Unlimited | 3 tasks/hr |
| **Watermarks** | Never | After free limit | No | No | No |
| **Signup required** | No | For saved files | For saved files | No | No |
| **Files upload to server?** | Only for Office conversions + OCR | Every file | Every file | Every file | Every file |
| **Server retention** | 30 min | Up to 1 hr | Up to 2 hrs | Varies | 2 hrs |
| **Max file size** | 220 MB (server) / browser RAM (client) | 5 GB (paid) | 100-500 MB (tier) | ~25 MB default | 100 MB |

## Tech stack

- **Backend**: ASP.NET Core 9 (C#) on Windows Server / IIS
- **Frontend**: Vanilla JavaScript + Tailwind CSS
- **Client-side PDF processing**: pdf-lib, PDF.js, JSZip
- **Server-side libraries**: PdfSharpCore, UglyToad.PdfPig, QuestPDF, ClosedXML
- **Server-side binaries**: LibreOffice (Office conversions), Ghostscript (compression), qpdf (structure repair), Tesseract (OCR)
- **Database**: SQL Server with Entity Framework Core

## Privacy commitment

- **No file-content logging**. Usage metrics (tool name, file size, processing time) are captured for operational monitoring; file contents are never stored beyond temporary processing.
- **Server files auto-delete within 30 minutes** — enforced by a background cleanup service that runs every 5 minutes.
- **No third-party APIs** touch your file contents. OCR runs on our server via Tesseract, not Google Vision or AWS Textract.
- **No signup, no account, no email** required for any tool.
- **No tracking pixels, no retargeting.** Only anonymous GA4 pageviews.

## Project home

- **Live site**: [pdfgrover.com](https://pdfgrover.com)
- **Issues / feedback**: Open an issue on this repo or email via the Contact page on the site.

---

<p align="center">
  <em>PDFGrover is a solo side project. If it's useful, a star here or a share helps.</em>
</p>
