# <img src="assets/logo.svg" width="36" alt=""> Filenubo · 纸沐工具箱

[Open the English site](https://filenubo.pages.dev/en/) · [简体中文](README.md) · [Release history](CHANGELOG.md)

Convert documents, prepare PDFs and resize photos in your browser. Free, with no sign-up or watermark. Files are processed locally. Cloudflare Web Analytics measures site visits and performance. Read the [privacy policy](https://filenubo.pages.dev/en/privacy/).

![File tools and conversion shortcuts](assets/home-en-desktop.png)

## Choose a workflow

- [Convert documents](https://filenubo.pages.dev/en/markdown-studio/?mode=convert). Upload MD, TXT, DOCX, HTML or PDF, or paste text, then choose Word, PDF, Markdown, HTML, TXT, Excel or JSON output.
- [Move files](https://filenubo.pages.dev/en/#file-move) in desktop Chrome or Edge. Expand **Move files**, choose one file, authorize its containing folder and select a destination on the same drive or another drive.
- [Convert PDF to Word](https://filenubo.pages.dev/en/markdown-studio/?mode=pdf-to-docx). Check the extracted text, then choose **Generate and download**. Scans need a text layer. Images, columns and complex tables are not reconstructed.
- [Convert Word to PDF](https://filenubo.pages.dev/en/markdown-studio/?mode=docx-to-pdf). Set margins and export A4 image pages. Keep the editable original because the PDF text is not selectable.
- [Paste text into Word or PDF](https://filenubo.pages.dev/en/markdown-studio/?mode=md-to-docx). Paste plain text or Markdown, or choose a `.docx` source, inspect the preview and export Word or PDF. Plain-text line breaks are kept. Use `.docx` when complex Word tables or layout must be preserved.
- [Write in Docs](https://filenubo.pages.dev/en/markdown-studio/). Preview Markdown, equations, diagrams and mind maps. Export DOCX, HTML, JSON or tables as XLSX. Back up drafts before clearing browser storage.
- [Compress a PDF](https://filenubo.pages.dev/en/tools/compress-pdf/). Try structural optimization first. Raster modes can remove selectable text. Review the result before sharing.
- [Change a photo background](https://filenubo.pages.dev/en/tools/id-photo-bg/) using color matching and manual corrections. Check fine edges before resizing or printing.

**Back up important files first.** After confirmation, the mover writes file contents into a new subfolder, compares bytes and removes the original. Removal may bypass the recycle bin. Permissions and extra metadata may not transfer. Keep both drives connected and the files unchanged until completion. Check both folders after any interruption. Avoid installed apps, system files and files being synced.

![Markdown workspace](assets/docs-editor-zh.png)
![PDF compression and preview](assets/pdf-compress.png)
![Paste text and convert](assets/paste-word.png)

## How it works

Astro serves static pages through Cloudflare Pages. React and TypeScript handle interactions. Web Workers run selected heavy jobs. PDF.js reads PDFs and pdf-lib produces them. Docs combines CodeMirror, KaTeX, Mermaid and Markmap. File moves use the browser's File System Access API with explicit permission.

Explore 20 utilities, one unified document converter and local file moves; legacy direct links still work. See the [guides](https://filenubo.pages.dev/en/guides/) for practical examples. The application source stays private.

[Test results and limitations](CHANGELOG.md) · [简体中文](README.md)
