<div align="center">

# 📚 LibraryIQ

**Scan your shelves, track your reading and see what your library is worth, all in your browser.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-1f5c45?style=for-the-badge)](https://biseshkrmahato.github.io/LibraryIQ/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
![Client-side](https://img.shields.io/badge/Architecture-Client--side-orange?style=for-the-badge)
![Chart.js](https://img.shields.io/badge/Charts-Chart.js-ff6384?style=for-the-badge)

[Live Demo](https://biseshkrmahato.github.io/LibraryIQ/) · [Features](#features) · [Getting Started](#getting-started) · [Setup Guides](#setup-guides) · [Roadmap](#roadmap)

</div>

<!-- Add a screenshot:
<p align="center"><img src="docs/screenshot.png" alt="LibraryIQ dashboard" width="800"></p>
-->

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Getting Started](#getting-started)
- [Adding Books](#adding-books)
- [Data Storage & Sync](#data-storage--sync)
- [Setup Guides](#setup-guides)
- [Technology](#technology)
- [Project Structure](#project-structure)
- [Privacy & Security](#privacy--security)
- [Backup Recommendation](#backup-recommendation)
- [Roadmap](#roadmap)
- [License](#license)
- [Author](#author)

---

## Overview

LibraryIQ is a lightweight tracker for your books and magazines. It needs no application server, stores your data in your browser and can sync it to your own Google Drive.

---

## Features

### 📊 Dashboard

- Number of books you own and their total value, shown per currency (Wishlist excluded)
- Books read against your yearly goal, and what you are reading now
- Charts for pages by month and genre distribution
- **Pick my next read**: a random book from your To Be Read pile, optionally by genre

### 📖 Catalog

- Four statuses: **To Be Read** (default for new books), **Reading**, **Read** and **Wishlist**
- Title, author, genre, format, pages, rating, price, month, shelf location and magazine issue
- Search by title, author, genre, shelf or issue
- Filter by genre, status, **Lent out**, **Lent over 30 days** or **Needs price**
- Update progress with a quick **+20 pages** button

### 🔎 Scanning & Auto-fill

- Fill details from a typed ISBN, a barcode or a photo of the cover (Open Library and Google Books)
- Read cover text in English and Indian languages (choose **Language on the cover**); adding a cover photo also reads it while the title is empty
- **Search by name**: type a title and pick from the matches
- Price is filled in when Google Books has one, and can be in any of the listed currencies
- Genre is detected from book data; if it can't be, you pick it from a pop-up
- **Bulk scan**: scan books one after another, each saved as To Be Read
- Magazine barcodes (ISSN, starting 977) are recognised
- Take a cover photo with the camera or choose one from the gallery

### 🤝 Lending

Record who borrowed a book. After 30 days, the number of days is highlighted on its card.

### ☁️ Google Drive Sync

- Sign in with Google, with no Client ID to type
- Changes sync automatically while you’re signed in, and **Sync to Drive** does it on demand
- Uses the `drive.file` scope
- Each Google account has a separate library on a shared browser
- A new Google user starts with an empty library, unless sample books were changed first

### 📁 Import / Export

JSON and CSV export and import, including Goodreads CSV (`to-read` becomes To Be Read).

### 🌙 Responsive & Offline

Desktop and mobile layouts, light and dark themes, and installable. It works offline after the first visit, though lookups and sync need a connection.

---

## Getting Started

Open the [live app](https://biseshkrmahato.github.io/LibraryIQ/), then choose **Sign in with Google** or **Use without signing in**. The second option starts with sample books.

---

## Adding Books

Tap **Add book ▾**, then choose:

| Option | How it works |
|--------|--------------|
| **Add one book** | Type or scan an ISBN, or use a photo, check the details and save |
| **Bulk scan** | Set an optional shelf, then scan barcodes one by one (or type each ISBN and press Enter) |

**Scanning tips**

- Use good light and hold the barcode so it nearly fills the scan box.
- Allow camera access when the browser asks.

**Good to know**

- In bulk scan, a book with no detected genre is saved as **Uncategorised**.
- Add the first issue of a magazine with **Add one book**. Later issues can then be bulk scanned.
- Magazines are treated as duplicates only when both title and issue match, so fill in the issue.
- Many books have no price online. Use the **Needs price** filter to complete them.

---

## Data Storage & Sync

```mermaid
flowchart LR
    A[Browser localStorage] <-->|optional sync| B[(Google Drive<br/>libraryiq_db.json)]
    A -->|Export| C[JSON / CSV files]
```

- **Local by default:** your library lives in browser `localStorage`.
- **Optional cloud layer:** signing in keeps a copy in your Drive, so you can use it on other devices.

---

## Setup Guides

### Google Drive Sync

On the hosted app, click **Sign in with Google** and approve the permission.

> [!IMPORTANT]
> The built-in Client ID is for `https://biseshkrmahato.github.io`. To host your own copy, enable the Google Drive API, create a Web application OAuth Client ID, add your origin to **Authorised JavaScript origins** and replace `CLIENT_ID` in `index.html`.

### GitHub Pages Deployment

1. Push `index.html` to your repository.
2. Open **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save.

---

## Technology

| Layer | Tools |
|-------|-------|
| **Core** | HTML5, CSS3, JavaScript, `localStorage` |
| **Visualization** | Chart.js |
| **Google integration** | Google Identity Services, Google Drive REST API |

---

## Project Structure

```text
.
├── index.html   # UI, styling and JavaScript
├── sw.js, manifest.webmanifest, icon-*.png   # Offline install
├── LICENSE      # MIT License
└── README.md
```

---

## Privacy & Security

- There is no LibraryIQ server.
- The app can’t see the rest of your Drive.
- Signing out does **not** erase the library saved in the browser. Avoid using LibraryIQ on a shared browser profile.

> [!WARNING]
> Never commit private data or API secrets to the repository.

---

## Backup Recommendation

Export a JSON backup from **Settings → Export JSON** now and then.

---

## Roadmap

- [ ] Custom due dates and notifications for lent books
- [ ] Reading streaks

---

## License

Released under the **MIT License**. See [`LICENSE`](LICENSE).

Copyright © 2026 biseshkrmahato

---

## Author

**Bisesh Kumar Mahato**
LibraryIQ: Personal Library Manager
