# PDF, Image & Document Combiner

A small browser app that combines PDFs, images, and documents into one PDF. Everything happens on your device: no server, no uploads.

## Use it

Open the app at https://vlageez.github.io/simple-pdf-combiner/, or open `index.html` in a modern browser. The app uses pdf-lib (`pdf-lib.min.js`) to read and assemble PDF pages. Keep `index.html` beside that library when using the repository files, or use **Download standalone HTML** in the app to create one self-contained file. The standalone file includes the library and works offline; it is larger because the PDF library is embedded.

1. Drop files onto the box (or click to choose them).
2. Drag rows — or use the ↑ / ↓ buttons — to set the output order.
3. Optionally narrow a PDF or document to selected pages.
4. Click **Combine & download** to save `combined.pdf`, or **Download standalone HTML** to save a single-file copy of the app.

## Supported files

| Type | Formats | What you get |
|---|---|---|
| PDF | PDF, AI (saved with PDF compatibility) | Original pages, unchanged |
| Images | JPG, PNG, APNG, GIF, WebP, AVIF, BMP, ICO, SVG | One page per image (first frame if animated) |
| Images, some browsers only | HEIC, TIFF, JPEG XL | Works where the browser can open them (such as Safari); otherwise the row says so |
| Word | DOCX, DOCM, DOTX, DOTM | Text |
| PowerPoint | PPTX, PPTM, POTX, PPSX and similar | Text, one page per slide, in presentation order |
| Excel | XLSX, XLSM, XLTX, XLTM | Cell values, each visible sheet starting on a new page |
| LibreOffice | ODT, ODP, ODS, ODG, their templates, and flat FODT/FODP/FODS/FODG | Text |
| Apple | Pages, Keynote, Numbers | The preview stored in the file: a full PDF in older files, often only a first-page picture in newer ones |
| Books and web pages | EPUB, HTML, MHTML ("Webpage, Single File"), or a web address | Text with headings, bold and italics, lists, pictures, and working links; EPUB also keeps its cover and table of contents |
| Rich text | RTF | Text |
| Plain text | TXT, Markdown, CSV, JSON, XML, YAML, logs, subtitles, and most source code | Text in a fixed-width font |

The old binary formats DOC, XLS, and PPT are not supported; save those as DOCX, XLSX, PPTX, or PDF first.

### Document conversion

Most documents are converted from their **text only** (EPUB and HTML keep more, see below). Fonts, styling, pictures, charts, headers and footers, footnotes, and speaker notes are left out, and table rows become `cell | cell` lines. Page numbers refer to the converted pages, not the original's. If appearance matters, export the document to PDF first and add that.

The text stays searchable and selectable. Pages with characters outside the standard PDF fonts (Chinese, Arabic, Cyrillic, emoji, and so on) are added as pictures instead, so those pages can't be searched.

### EPUB and HTML

- **Headings** keep their size and weight.
- **Links** stay clickable, both to websites and to other places in the book, such as footnotes. A link to a page you left out with a page range becomes plain text.
- **Table of contents:** an EPUB's contents list becomes the PDF's bookmarks panel. If the book has no contents page of its own, a linked one is added at the start. Without a contents list, bookmarks are made from the headings.
- **Cover:** an EPUB's cover fills the first page.
- **Pictures** appear where they are in the book, shrunk to fit the page if needed. A picture that can't be read is replaced by its description in brackets, and the file's row says how many are missing.
- HTML files only bring pictures stored inside the file itself. Pictures kept in separate files or on a website are not fetched, except when you add a page by its address.
- The book's own fonts, colors, and page layout are not kept.

### Pages from a website

Paste one or more web addresses into the box under the drop area and choose **Add web page**. The page joins the list like any other file, and the ⤓ button on its row saves it as a single HTML file with its pictures inside. Direct links to PDFs, pictures, and documents work too.

Browsers only allow this for websites that permit it, and **most don't**. There is no server here to get around that, so for those pages save a copy yourself and drop it in:

- **Chrome or Edge:** press Ctrl+S (⌘S on a Mac) and choose *Webpage, Single File*. This keeps the most pictures.
- **Other computer browsers:** drag the **Save page** button from the app to your bookmarks bar, then click it on the page you want. It downloads the page as one HTML file, including pages you are signed in to. Pictures hosted on another site may be missing, and some websites block bookmark buttons.

For pages from a website, menus, sidebars, and footers are left out of the PDF when the page marks its main content. Scripts are removed from saved pages.

## Page ranges

Leave the page box blank to include every page. Otherwise enter a comma-separated list:

| Input | Pages taken |
|---|---|
| *(blank)* | all |
| `3` | page 3 only |
| `1-4` | pages 1 through 4 |
| `5-` | page 5 to the end |
| `-3` | start through page 3 |
| `1-2, 7, 9-` | combinations of the above |

Out-of-range or malformed input turns the field red and disables the Combine button until it is fixed. Page ranges work for PDFs and documents.

Each image becomes one page, sized to the image and scaled down if it is very large. Tiny images are enlarged so their page is at least 4 inches long.

## Features

- Drag-and-drop or file picker
- Photos keep their correct rotation; SVGs are drawn at higher resolution
- Reorder by dragging, sort alphabetically, remove individual files, or clear all
- Live count of output pages
- A damaged file is flagged on its own row and left out instead of stopping the whole merge
- Light and dark themes follow your system setting; works on mobile widths

## Privacy

The only time the app contacts another website is when you add a web address: your browser then asks that site for the page and its pictures. Input files are read and processed in the browser. The app has no backend and does not transmit your files. The standalone HTML embeds pdf-lib and needs no external library request. When using the repository's separate files, `pdf-lib.min.js` must be beside `index.html` (or the CDN fallback needs internet access).

## Limitations

- Password-protected documents and very large archives are not supported. Spreadsheets stop at 20,000 rows per sheet.
- Opening most document types needs a current browser.
- Large files are held in memory; processing may be slow or hit browser memory limits.
- Output PDFs are unencrypted, even if an input PDF was protected.
- PDF form fields, annotations, and bookmarks are not guaranteed to survive merging.

## License

Public domain. Open-source.
