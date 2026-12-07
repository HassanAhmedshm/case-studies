# Minimalist: Reader — pure-Kotlin universal Android document reader

**Status:** Shipped APK build (`v1.0.1`, Android 8.0+ / API 26+, private repository)
**Stack:** Kotlin · Jetpack Compose · Material 3 · Native `android.graphics.pdf.PdfRenderer` · `java.util.zip` · `javax.xml.parsers`

## The problem

Universal document readers on Android routinely bundle tens of megabytes of native C++ or Java office/PDF SDKs (Apache POI, PDFium wrappers, embedded webviews) alongside ads, telemetry, and cloud-account walls just to open a `.docx`, `.xlsx`, `.pptx`, `.pdf`, or source file offline.

## What I built

A paper-first Android document reader (`com.minimalist.reader`) implemented in pure Kotlin and Jetpack Compose that opens PDFs, modern and legacy Office suites, e-books, markup, 40+ code and configuration formats, images, video, and `.cbz` comic archives **100% offline with zero ads, zero tracking, and zero heavy third-party document SDKs**.

- **Format detection & registry (`DocumentFormat.kt`, `FormatDetector`, `DocumentParserRegistry.kt`):** Resolves document types via extension, MIME type, and file header magic bytes (`OLE2`, `ZIP`, `PNG`).
- **PDF rendering + stream search (`PdfTextExtractor.kt`, `PdfViewer.kt`):** Uses Android's native `PdfRenderer` for crisp page bitmaps, paired with a pure-Kotlin stream scanner (`/FlateDecode` inflation, `BT`/`ET` text operator extraction, and `/Title` outline extraction) for offline search and TOC jumps, plus pinch/double-tap zoom with draw-time edge panning and non-destructive `ColorMatrix` Night/Sepia modes.
- **OOXML & OpenDocument engines (`DocxParser.kt`, `XlsxParser.kt`, `PptxParser.kt`, `OdfParser.kt`, `CsvParser.kt`, `XmlUtils.kt`):** Parses `.docx`/`.docm`/`.dotx`, `.xlsx`/`.xlsm`/`.xltx`, `.pptx`/`.pptm`/`.potx`, `.odt`/`.ods`/`.odp`, `.csv`, and `.tsv` directly via `java.util.zip` and DOM XML traversal — including shared-string resolution, Excel serial date formatting, virtualized spreadsheet grids with cell inspection (`SpreadsheetViewer.kt`), and a 16:9 swipeable presentation deck with collapsible speaker notes (`PresentationViewer.kt`).
- **Legacy binary Office parser (`LegacyOfficeParser.kt`):** Implements a pure-Kotlin `Ole2Reader` reading OLE2 Compound Document headers, FAT / mini-FAT / DIFAT sector chains, and UTF-16LE directory entries to parse binary `.doc`, `.xls`, and `.ppt` files without Apache POI.
- **Reflowable, code, comic & media viewers (`EpubParser.kt`, `Fb2Parser.kt`, `RtfParser.kt`, `MarkdownParser.kt`, `HtmlParser.kt`, `TextCodeParser.kt`, `ImageGalleryParser.kt`, `VideoParser.kt`, `RichTextViewer.kt`, `TextCodeViewer.kt`, `ImageGalleryViewer.kt`, `VideoViewer.kt`):** Customizable typography (`Sans`, `Serif`, `Mono`), line-numbered monochrome syntax highlighting (`SyntaxHighlighter`), JSON pretty-printing, linked SAF folder browsing (`StorageBrowser.kt`), Share/"Open With" intent handling, bookmarks, recent progress resume, and live in-document search (`DocumentSearchEngine`).
- **Four calibrated reading themes (`Theme.kt`):** `PaperLightPalette`, `SepiaPalette`, `CharcoalDarkPalette`, and `AmoledBlackPalette`.

## Decisions worth reading

**Write the container parsers instead of bundling Apache POI.** Reading OOXML/ODF containers via `java.util.zip` + `javax.xml.parsers` and binary OLE2 files via a custom 695-line `Ole2Reader` eliminates multi-megabyte dependencies, reflection-heavy startup, and ProGuard complexity while keeping every parser fast and JVM-testable.

**Separate PDF bitmap rendering from PDF text search.** `PdfRenderer` handles hardware-friendly visual page rendering without bloating the binary, while `PdfTextExtractor` inflates compressed streams in pure Kotlin so search and outlines work offline.

**Guard memory at parse boundaries.** Hard bounds in `TextCodeParser` (`MAX_LINES = 150_000`, `MAX_BYTES = 12 MB`), `XlsxParser`/`OdfParser` (`20,000` rows × `200` columns), and `PdfTextExtractor` (`24 MB` scan limit, `512 KB` stream cap) prevent oversized or malformed files from exhausting mobile heap.

**Colon-safe Gradle build routing (`build.gradle.kts`).** Because the project folder name contains a colon (`Minimalist: Reader`), `build.gradle.kts` automatically redirects Gradle build directories under `$TMPDIR/minimalist-reader-build` whenever `rootDir` contains `File.pathSeparatorChar`, preventing JVM classpath splitting on Linux.

## Verification

- **22 JVM unit tests** across 5 suites (`FormatDetectorTest` [7], `OfficeParsersTest` [7], `TextAndMarkupParsersTest` [5], `LegacyAndPdfParsersTest` [2], and `SearchEngineTest` [1]) covering magic-byte format detection, OOXML/ODF/OLE2 parsing, compressed PDF stream text & outline extraction, RTF/EPUB/FB2/Markdown/HTML parsing, and cross-document search.
