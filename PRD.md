# ReaderSync — Product Requirements Document

**Status:** Draft v1
**Date:** 2026-07-18
**Owner:** Lior

---

## 1. Overview

ReaderSync is a browser-based web app for getting ebooks onto a Kindle e-reader connected via USB cable. It lets the user collect books from multiple sources (files they already own, free/public-domain catalogs, direct URLs), keeps a lightweight local library, converts books to Kindle-compatible formats, and copies them onto the device — all without installing desktop software.

The core promise: **plug in your Kindle, open a web page, and your books are on the device in a couple of clicks.**

## 2. Problem statement

Getting a book onto a Kindle without going through Amazon's store is unnecessarily painful:

- Amazon's Send-to-Kindle requires an Amazon account round-trip, email size limits, and cloud upload of files that are already sitting next to the device.
- Calibre is powerful but heavyweight — a desktop install with a dated UI, overkill for "put this EPUB on my Kindle."
- Manual USB copying requires knowing which folder to use, which formats the Kindle actually reads (EPUB does **not** work over USB), and doing conversion separately.

There is no lightweight, zero-install tool that handles *find → convert → transfer* in one flow.

## 3. Goals

1. Transfer a book from the user's computer to a USB-connected Kindle in under a minute, end to end.
2. Search and download public-domain books (Project Gutenberg, Standard Ebooks, Open Library) without leaving the app.
3. Automatically deliver a format the Kindle reads natively over USB (AZW3/MOBI/PDF), converting when needed.
4. Show the user what's already on the device and let them manage it (add/remove).
5. Zero installation: works as a web page in a modern browser.

### Non-goals (v1)

- No DRM removal or circumvention of any kind. Only DRM-free files are supported.
- No pirated-content sources. Built-in catalogs are limited to legal, public-domain / openly-licensed sources.
- No Send-to-Kindle / Wi-Fi / email delivery — USB only.
- No reading-progress or annotation sync.
- No metadata *editing* UI, collections, or series management (see "Light library" scope below).
- No mobile support — desktop browsers only (USB + file-system access assumed).

## 4. Target user

A single primary persona: a technically comfortable reader who owns a Kindle and acquires DRM-free ebooks outside the Kindle store — public-domain classics, Humble Bundle / Story Bundle purchases, technical PDFs, self-published EPUBs. They know what an EPUB is; they don't want to babysit a conversion pipeline.

Assumed environment: desktop Chrome or Edge (File System Access API required), Windows/macOS/Linux, Kindle e-reader with USB cable.

## 5. User stories

### Device
- **U1.** As a user, I connect my Kindle via USB, click "Connect device" in the app, pick the Kindle's drive/documents folder once, and the app remembers it for future sessions.
- **U2.** As a user, I see the device's name, free space, and a list of books currently on it.
- **U3.** As a user, I can delete a book from the device.
- **U4.** As a user, I get a clear, actionable error if the Kindle isn't reachable (not plugged in, mounted as MTP, permission not granted).

### Library
- **U5.** As a user, I drag-and-drop (or file-pick) EPUB/MOBI/AZW3/PDF files into the app and they appear in my library with title, author, and cover extracted from the file.
- **U6.** As a user, I search built-in free catalogs by title/author, see results with covers, and add a book to my library with one click.
- **U7.** As a user, I paste a direct URL to an ebook file and the app fetches it into my library.
- **U8.** As a user, my library persists across sessions on the same browser/machine.
- **U9.** As a user, I can see at a glance which library books are already on the connected device.
- **U10.** As a user, I can remove a book from my library.

### Transfer & conversion
- **U11.** As a user, I click "Send to Kindle" on a library book and it lands on the device, converted if necessary, with a progress indicator.
- **U12.** As a user, I can select multiple books and send them in one batch.
- **U13.** As a user, if a conversion fails, I'm told why and the original file is left untouched in my library.

## 6. Functional requirements

### 6.1 Device connection
- **F1.** Use the File System Access API (`showDirectoryPicker`) to obtain a handle to the Kindle's mounted volume (or its `documents` folder directly).
- **F2.** Validate the selection is plausibly a Kindle (presence of `documents/` and/or `system/` folders; warn but allow override).
- **F3.** Persist the directory handle in IndexedDB and re-request permission on return visits (`queryPermission`/`requestPermission`) so reconnecting is one click, not a re-pick.
- **F4.** Enumerate `documents/` (recursively, one level of subfolders) and parse sideloaded books' metadata (filename fallback; embedded metadata where cheaply readable).
- **F5.** Report device free space if obtainable; degrade gracefully if the API can't provide it.
- **F6.** Detect the MTP case: if no suitable drive can be picked (typical for newer Kindle firmware on Windows), show a dedicated help screen explaining the limitation and workarounds (see Risks, R1).

### 6.2 Library
- **F7.** Store books and metadata locally in the browser: IndexedDB for book binaries and covers, with metadata (title, author, format, size, source, date added, content hash).
- **F8.** On import, extract metadata and cover from EPUB (OPF) and PDF (info dict / first page render); fall back to filename parsing.
- **F9.** Deduplicate by content hash; importing an identical file is a no-op with a notice.
- **F10.** "On device" status computed by matching library books against the device listing (by filename + size, or embedded hash marker).
- **F11.** Surface storage usage and browser quota; warn when approaching quota.

### 6.3 Sources
- **F12. Local files:** drag-and-drop and file-picker import of `.epub`, `.mobi`, `.azw3`, `.pdf`, `.txt`.
- **F13. Catalogs:** integrated search over:
  - Project Gutenberg (via the Gutendex API),
  - Standard Ebooks (OPDS/Atom feed),
  - Open Library (search API; download only where an open, DRM-free file is available).
  Each result shows cover, title, author, and available formats; "Add to library" downloads the best available format.
- **F14. URL download:** fetch an ebook from a user-supplied direct URL. Validate content type/extension; show a clear CORS-failure message with guidance when the origin blocks browser fetches (see R3).

### 6.4 Conversion
- **F15.** Transfer target format policy: AZW3 preferred; MOBI acceptable; PDF and TXT pass through unchanged. **EPUB must never be copied to the device over USB** (Kindle ignores it) — it is always converted.
- **F16.** Conversion runs client-side in the browser (Web Worker / WASM), keeping the app backend-free. See R2 for the build-vs-adopt risk here.
- **F17.** Conversion preserves cover image, title, author, and table of contents.
- **F18.** Conversion failures are non-destructive (original stays in library) and produce a user-readable error.

### 6.5 Transfer
- **F19.** Copy the (converted) file into the device's `documents/` folder via the stored directory handle, streaming writes to keep memory bounded for large files.
- **F20.** Batch send with a per-book progress list; a failure on one book doesn't abort the rest.
- **F21.** Verify after write (size match) and instruct the user to safely eject before unplugging.

## 7. UX outline

Single-page app, three panes:

1. **Device bar** (top): connection status, device name, free space, Connect/Refresh buttons.
2. **Library** (main): grid of covers with on-device badges; drag-and-drop target; multi-select; per-book actions (Send, Remove, Download original).
3. **Add books** (secondary tab or side panel): catalog search with source tabs, URL input, file-picker button.

Empty states do the teaching: first run walks through connecting the Kindle and adding a first book (e.g., a one-click "Try it with a free classic" suggestion).

## 8. Technical architecture

**Stack (proposed):** static SPA — TypeScript + React + Vite; no backend server. Hosted as static files (or run locally). All data stays in the browser.

| Concern | Approach |
|---|---|
| Device I/O | File System Access API; handles persisted in IndexedDB |
| Storage | IndexedDB (book blobs, covers, metadata, settings) |
| Conversion | WASM/JS pipeline in a Web Worker (see R2) |
| Catalog APIs | Direct browser `fetch` to Gutendex / Standard Ebooks / Open Library |
| Metadata parsing | EPUB: unzip + OPF parse (e.g. fflate + DOMParser); PDF: pdf.js |

**Why browser-only:** zero install, trivially distributable, nothing to keep running. **Accepted costs:** Chromium-only, no MTP access, conversion and CORS constraints handled client-side (Risks R1–R3).

## 9. Risks & mitigations

- **R1 — MTP-mounted Kindles (HIGH).** Newer Kindle firmware mounts as MTP on Windows rather than USB mass storage; the File System Access API cannot see MTP devices, which would make the core flow impossible on those devices. *Mitigation:* validate against the actual target Kindle model **before building anything else** (this is the go/no-go spike). Fallbacks if MTP is the reality: instruct Windows users on drive-mode workarounds where they exist, scope v1 to devices/OSes that mount as a drive, or revisit the architecture decision and add a small optional local helper for MTP.
- **R2 — In-browser conversion (HIGH).** There is no mature "Calibre in WASM." Options, in rough order of preference: (a) adopt/port an existing JS/WASM EPUB→MOBI/AZW3 converter if a viable one exists; (b) implement a constrained EPUB→AZW3/KF8 converter covering mainstream EPUBs, accepting fidelity limits on exotic layouts; (c) fallback: integrate a conversion Web API service (compromises the "all local" property — flag to user). Spike required before committing (M0).
- **R3 — CORS on catalog/URL downloads (MEDIUM).** Some catalog file hosts and most arbitrary URLs won't send CORS headers, so browser fetches fail. *Mitigation:* verify CORS behavior per catalog during M0; for URL download, detect the failure and guide the user to download the file manually and drop it in (graceful degradation); optionally offer a public CORS-proxy toggle with a clear privacy warning.
- **R4 — Browser support (LOW, accepted).** File System Access API is Chromium-only. v1 explicitly targets Chrome/Edge; the app detects unsupported browsers and says so up front.
- **R5 — Browser storage quota (LOW).** Large libraries can hit IndexedDB quota. Mitigate with `navigator.storage.persist()`, usage display (F11), and an option to keep metadata but evict binaries after successful transfer.
- **R6 — Legal exposure (LOW by design).** Only DRM-free sources and files; no DRM stripping; built-in catalogs are public-domain/openly-licensed only. URL download is user-directed, like a browser download.

## 10. Milestones

- **M0 — Feasibility spikes (gate).** (1) Confirm the target Kindle mounts as a drive accessible to `showDirectoryPicker` on the target OS; (2) prove an EPUB→AZW3/MOBI conversion path in the browser on 3 sample EPUBs; (3) confirm CORS posture of the three catalogs. **Outcome: go/no-go + architecture confirmation.**
- **M1 — Core transfer.** Connect device, import local files, pass-through transfer of already-compatible formats (MOBI/AZW3/PDF), device listing, delete from device.
- **M2 — Conversion.** EPUB→Kindle conversion in the transfer pipeline, with covers and metadata preserved.
- **M3 — Library polish.** Persistent library, covers, dedupe, on-device badges, batch send, storage management.
- **M4 — Catalogs & URL.** Gutenberg, Standard Ebooks, Open Library search + one-click add; URL import with CORS fallback UX.
- **M5 — Hardening & first release.** Error states (U4, U13), first-run onboarding, cross-OS testing (Windows/macOS/Linux Chrome), docs.

## 11. Success metrics

- Time from "cold plug-in" to "book readable on Kindle" ≤ 60 s for an already-imported book; ≤ 3 min including a catalog search.
- ≥ 95% of mainstream EPUBs (Gutenberg/Standard Ebooks corpus sample) convert with correct cover, TOC, and body rendering on device.
- Zero data-loss incidents: a failed transfer or conversion never corrupts the device's contents or the library.
- Reconnecting a previously used Kindle requires ≤ 1 click.

## 12. Open questions

1. **Which Kindle model(s) and firmware are we targeting first?** This decides R1's severity — needs an answer during M0.
2. Target format: is AZW3-only acceptable, or do very old Kindles (MOBI-only) need support?
3. Should transferred books be organized into a `documents/ReaderSync/` subfolder on the device, or dropped flat into `documents/`?
4. Is a public CORS proxy (R3) acceptable from a privacy standpoint, or strictly no third-party relay?
5. PWA install (offline shell, icon) — worth it for v1?
