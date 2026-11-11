# Quillo — Document Editor for Android

Quillo is a native Android wrapper around a full, on-device rich-text document
editor. It writes real paginated A4 pages, imports/exports Word `.docx`, exports
print-ready PDF, and supports tables, images, headings, lists, section breaks and
per-section page numbering — all rendered inside a redesigned, icon-driven UI.

## What's inside

- `app/src/main/assets/index.html` — the complete editor (redesigned chrome:
  icon toolbar, grouped ribbon, tabbed navigation, light/dark theme toggle).
- `app/src/main/java/com/quillo/app/MainActivity.kt` — the WebView shell:
  - serves the app over the secure origin `https://appassets.androidplatform.net`
    via `WebViewAssetLoader`;
  - a file chooser that honours the editor's `accept` types (`.docx`, images);
  - a JavaScript bridge that captures the editor's `Save .docx` / `Export PDF`
    downloads and writes them to **Downloads/Quillo/**.
- `.github/workflows/android.yml` — CI that builds a debug APK in the cloud.

# Quillo – screenshots

Quillo is an Android word processor for `.docx` files: real pages, sections with their own page numbering, tables, images, an automatic table of contents, find & replace and more.


## Writing & pages

![Quillo – writing & pages](app/src/main/assets/Screenshots/screenshots/sheets/sheet-1-documents-and-pages.png)

| Screenshot | What it shows |
|---|---|
| <img src="app/src/main/assets/Screenshots/screenshots/01-document-cover-page.png" width="150"> | Real pages, margins & corner marks |
| <img src="app/src/main/assets/Screenshots/screenshots/02-table-of-contents.png" width="150"> | Automatic table of contents |
| <img src="app/src/main/assets/Screenshots/screenshots/03-body-table-and-figure.png" width="150"> | Tables and images in the page flow |
| <img src="app/src/main/assets/Screenshots/screenshots/21-section-break-and-page-numbers.png" width="150"> | Section break: roman → normal numbering |

## Formatting & selection

![Quillo – formatting & selection](app/src/main/assets/Screenshots/screenshots/sheets/sheet-2-formatting-and-selection.png)

| Screenshot | What it shows |
|---|---|
| <img src="app/src/main/assets/Screenshots/screenshots/04-home-ribbon-format.png" width="150"> | Fonts, spacing, styles, colours, alignment |
| <img src="app/src/main/assets/Screenshots/screenshots/05-home-ribbon-case-tab-find.png" width="150"> | Case, Tab and Find tools |
| <img src="app/src/main/assets/Screenshots/screenshots/06-selection-menu.png" width="150"> | Floating selection menu |
| <img src="app/src/main/assets/Screenshots/screenshots/07-selection-menu-expanded.png" width="150"> | Menu expanded: select page / section, format |
| <img src="app/src/main/assets/Screenshots/screenshots/08-highlight-toggle.png" width="150"> | Highlight – tap again to remove |
| <img src="app/src/main/assets/Screenshots/screenshots/09-selection-menu-folded.png" width="150"> | Fold the menu into one button |

## Tables & images

![Quillo – tables & images](app/src/main/assets/Screenshots/screenshots/sheets/sheet-3-tables-and-images.png)

| Screenshot | What it shows |
|---|---|
| <img src="app/src/main/assets/Screenshots/screenshots/11-table-tab-and-handles.png" width="150"> | Table tools and handles |
| <img src="app/src/main/assets/Screenshots/screenshots/12-table-column-selected.png" width="150"> | Tap a column letter to select it |
| <img src="app/src/main/assets/Screenshots/screenshots/13-table-row-selected.png" width="150"> | Tap a row number to select it |
| You can hide and edit table borders and also remove and add columns and rows|
| <img src="app/src/main/assets/Screenshots/screenshots/14-table-drag-to-move.png" width="150"> | Drag the 4-arrow handle to move a table |
| <img src="app/src/main/assets/Screenshots/screenshots/15-image-handles-and-menu.png" width="150"> | Image handles + menu |
| <img src="app/src/main/assets/Screenshots/screenshots/16-image-editor-crop-adjust.png" width="150"> | Edit image: crop & adjust |

## Find, contents & page setup

![Quillo – find, contents & page setup](app/src/main/assets/Screenshots/screenshots/sheets/sheet-4-find-contents-page-setup.png)



| Screenshot | What it shows |
|---|---|
| <img src="app/src/main/assets/Screenshots/screenshots/17-find-and-highlight.png" width="150"> | Find with live highlights |
| <img src="app/src/main/assets/Screenshots/screenshots/18-find-replace-page-range.png" width="150"> | Replace in a page range |
| <img src="app/src/main/assets/Screenshots/screenshots/20-contents-dialog.png" width="150"> | Contents dialog |
| <img src="app/src/main/assets/Screenshots/screenshots/19-page-tab-paper-margins-sections.png" width="150"> | Paper, margins, header / footer |
| <img src="app/src/main/assets/Screenshots/screenshots/19b-page-tab-numbering.png" width="150"> | Sections and page numbers |
| <img src="app/src/main/assets/Screenshots/screenshots/10-insert-tab.png" width="150"> | Insert: table, image, link, breaks, contents |

## Everyday tools & dark mode

![Quillo – everyday tools & dark mode](app/src/main/assets/Screenshots/screenshots/sheets/sheet-5-tools-and-dark-mode.png)

| Screenshot | What it shows |
|---|---|
| <img src="app/src/main/assets/Screenshots/screenshots/22-save-as-menu.png" width="150"> | Save as .docx / PDF, save folder |
| <img src="app/src/main/assets/Screenshots/screenshots/23-page-chip-while-scrolling.png" width="150"> | Page indicator while scrolling |
| <img src="app/src/main/assets/Screenshots/screenshots/24-status-panel-zoom.png" width="150"> | Status panel and zoom |
| <img src="app/src/main/assets/Screenshots/screenshots/25-keyboard-toggle-button.png" width="150"> | Keyboard toggle button |
| <img src="app/src/main/assets/Screenshots/screenshots/26-dark-mode-document.png" width="150"> | Dark mode |
| <img src="app/src/main/assets/Screenshots/screenshots/27-dark-mode-ribbon.png" width="150"> | Dark mode ribbon |

## Dark mode

| <img src="app/src/main/assets/Screenshots/screenshots/26-dark-mode-document.png" width="180"> | <img src="app/src/main/assets/Screenshots/screenshots/27-dark-mode-ribbon.png" width="180"> | <img src="app/src/main/assets/Screenshots/screenshots/28-dark-mode-selection-menu.png" width="180"> |
|---|---|---|

## Build it

### Option A — one command (needs JDK 17 + Android SDK + internet)

```bash
./gradlew assembleDebug
```

The debug APK lands at `app/build/outputs/apk/debug/app-debug.apk`.
The Gradle wrapper JAR is not committed; `gradlew` downloads the matching
version (Gradle 8.7) automatically on first run.

### Option B — Android Studio

Open the project folder, let it sync, then **Run** or **Build > Build APK(s)**.

### Option C — GitHub Actions (no local toolchain)

Push the project to a GitHub repo. The workflow builds on every push to
`main`/`master` and can be run manually from the **Actions** tab
(*Build APK > Run workflow*). Download the `quillo-debug-apk` artifact when it
finishes. A signed-release job is included, commented out, ready for keystore
secrets.

## About offline use (please read)

The editor's core — typing, formatting, tables, images, pagination, autosave
(via local storage), light/dark theme — runs **100% offline on the device**.

Four features rely on JavaScript libraries loaded from a CDN, so they need an
internet connection the first time they run:

| Feature            | Library            |
|--------------------|--------------------|
| Open `.docx`       | mammoth 1.6.0      |
| Save `.docx`       | docx 8.5.0         |
| Export PDF         | html2canvas 1.4.1 + jsPDF 2.5.1 |

This is why the app requests the `INTERNET` permission. To make these fully
offline as well, download the four scripts into `app/src/main/assets/vendor/`
and change the four `<script src="https://...">` tags at the top of
`index.html` to point at `vendor/…`. (The build sandbox had no network access,
so the libraries could not be bundled automatically.)

## Verification status

The project structure, Kotlin, Gradle config and the HTML/JS were written and
statically checked, but **no APK has actually been compiled** in this
environment (no Android SDK / blocked network). The first `./gradlew
assembleDebug` or the first CI run is the real build test.
