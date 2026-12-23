<p align="center">
  <img src="assets/icon.png" width="96" alt="Notera app icon" />
</p>

<h1 align="center">Notera</h1>

<p align="center">
  A local-first personal notes app with rich Markdown editing, nested folders, and optional encrypted sync.
</p>

<p align="center">
  Notera, hesap açmaya gerek kalmadan cihazda yerel olarak çalışan sade ve hızlı bir not uygulamasıdır. Zengin Markdown editörü, iki seviyeli klasör düzeni, Türkçe karakter duyarlı tam metin araması ve isteğe bağlı, cihazda şifrelenen senkronizasyon sunar. Mobil ve masaüstü istemcileri aynı SQLite çekirdeğini ve tasarım dilini paylaşır.
</p>

> **Note:** This is a showcase repository containing screenshots and an architectural overview. The source code is private.

## Screenshots

<p align="center">
  <img src="screenshots/01-home.png" width="195" alt="Notera home screen showing pinned notes, folders, and recent notes" />
  <img src="screenshots/02-editor.png" width="195" alt="Notera rich-text Markdown editor displaying a recipe with checklist and highlights" />
  <img src="screenshots/03-folder.png" width="195" alt="Notera folder view showing subfolders and notes with breadcrumbs" />
  <img src="screenshots/04-search.png" width="195" alt="Notera offline full-text search results ranked with SQLite FTS5" />
  <img src="screenshots/05-dark-editor.png" width="195" alt="Notera dark mode editor showing a travel packing checklist" />
</p>

## Features

- **Local-first storage and offline search:** Notes and folders live in local SQLite (`WAL` mode) with an FTS5 index, BM25 title/body weighting, and Turkish diacritic and dotless-`ı` folding; no account is required.
- **Rich Markdown editor:** Powered by TipTap 3 with headings, bold/italic/underline/strikethrough, amber highlights, nested task checklists, blockquotes, and in-note find with match navigation.
- **Two-level folders and pinning:** Organize notes into top-level folders and subfolders ordered with fractional indexing, recursive folder note counts, breadcrumb headers, and horizontal pinned quick-access chips.
- **Encrypted image and file attachments:** Photos (with separate thumbnail and full-resolution variants) and files are encrypted locally with per-attachment data keys, cached offline, and queued for upload before referencing notes sync.
- **Optional encrypted sync:** When signed in, note bodies, titles, folders, and attachments are encrypted client-side with XChaCha20-Poly1305 before upload, using three-way field merging and automatic conflict copies.
- **Locked note and folder vault:** Sensitive notes and entire folder trees can be locked behind a separate Argon2id-derived vault key with Face ID / Touch ID unlock, inactivity and background auto-locking, and FTS index scrubbing.
- **Editorial light and dark themes:** Shared design tokens define two paired themes—*Kâğıt & Mürekkep* (Newsreader + Inter) in light mode and *Gece Lambası* (Fraunces + Instrument Sans) in dark mode—synced live to native screens and the embedded editor.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Mobile | Expo `~57.0.31`, React Native `0.86.3`, React `19.2.3`, Expo Router `~57.0.29` |
| Desktop | Tauri `2`, Vite `^8.0.16`, React `19.2.3`, Rust (Edition 2024) |
| Editor | TipTap `3.32.0`, `react-native-webview` `13.16.1`, `vite-plugin-singlefile` `^2.3.3` |
| Storage & Search | SQLite (`expo-sqlite` `~57.0.4`, `@tauri-apps/plugin-sql` `^2.5.0`), SQLite FTS5 |
| Cryptography & Sync | `@noble/ciphers` `^2.4.0`, `@noble/hashes` `^2.4.0`, `@supabase/supabase-js` `^2.117.3` |
| Typography | Newsreader, Inter, Fraunces, Instrument Sans (`@expo-google-fonts`, `@fontsource-variable`) |
| Core & Tooling | TypeScript `~6.0.3`, `fractional-indexing` `^4.0.0`, Vitest `^5.0.4`, npm workspaces |

## How It Works

```mermaid
flowchart LR
  Mobile["Mobile App (Expo)"] --> Core["Core Package (SQLite + FTS5 + Crypto)"]
  Desktop["Desktop App (Tauri 2)"] --> Core
  Mobile --> Editor["Shared TipTap Editor (Inline WebView / DOM)"]
  Desktop --> Editor
  Tokens["Design Tokens (Themes & Fonts)"] --> Mobile
  Tokens --> Desktop
  Tokens --> Editor
  Core --> LocalDB["Local SQLite Database"]
  Core -. "Optional Sync, Encrypted on Device" .-> Cloud["Encrypted Remote Sync"]
```

### One Editor Across Mobile and Desktop

Rather than maintaining separate rich-text editors for iOS and desktop, the shared editor package bundles TipTap 3 and variable fonts with `vite-plugin-singlefile` into an inline HTML asset loaded by `react-native-webview` on mobile, while mounting directly in the DOM on Tauri desktop. A generation-numbered JSON bridge coordinates Markdown updates, live theme CSS variables, formatting toolbar state, and on-demand decrypted attachment URLs so iOS WebView reloads or out-of-order messages cannot overwrite newer edits.

### Conflict-Safe Local-First Sync

Open notes edit against a tracked base snapshot and persist to SQLite conditionally (compare-and-swap on the note body). During sync, revision-checked pushes and three-way field merges compare local, remote, and last-synced base states: non-overlapping changes (such as pinning on one device while editing text on another) merge cleanly, while concurrent body edits save the local text as a separate conflict copy so nothing is lost.

### Two-Layer Encryption and Turkish-Aware Search

Optional cloud sync seals fields in XChaCha20-Poly1305 envelopes bound to per-record associated data, while locked notes add an inner vault layer derived with Argon2id and kept only in memory while the app is active. Search indexes normalize Turkish dotted/dotless `I` alongside SQLite's Unicode diacritic folding, while recursive folder queries exclude locked subtrees and scrub locked bodies from FTS5.

## Development

- **Started:** 19 October 2026
- **Platforms:** iOS, Android, macOS, Windows
- **Status:** In active development, not publicly released yet

© 2026 Alp. All rights reserved.
