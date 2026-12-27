<div align="center">

# 📚 LibraryIQ

**Personal library manager: books, reading progress, wishlist, goals and spending, all in your browser.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-1f5c45?style=for-the-badge)](https://biseshkrmahato.github.io/Home-Library/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
![Client-side](https://img.shields.io/badge/Architecture-Client--side-orange?style=for-the-badge)
![Chart.js](https://img.shields.io/badge/Charts-Chart.js-ff6384?style=for-the-badge)

[Live Demo](https://biseshkrmahato.github.io/Home-Library/) · [Features](#features) · [Getting Started](#getting-started) · [Setup Guides](#setup-guides) · [Roadmap](#roadmap)

</div>

<!-- Add a screenshot:
<p align="center"><img src="docs/screenshot.png" alt="LibraryIQ dashboard" width="800"></p>
-->

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Getting Started](#getting-started)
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

LibraryIQ is a lightweight, browser-based library tracker. It needs no application server, stores your data in your browser and can sync it to your own Google Drive.

---

## Features

### 📊 Dashboard & Analytics

| Area | Details |
|------|---------|
| **KPIs** | Total books, completed against annual goal, pages read, library value |
| **Charts** | Pages by month, genre distribution, status breakdown, format split, top authors, spending by genre |

### 📖 Catalog

- Add, edit and delete books with title, author, genre, format, rating, price and month
- Search by title, author or genre, and filter by status or genre
- Switch between grid and table view
- Update progress with quick **-10p** and **+20p** buttons

### ✨ Wishlist & 🎯 Reading Goal

Keep a queue of books to read next, and set a target number of books per year.

### ☁️ Google Drive Sync

- Sign in with Google, with no Client ID to type
- Changes sync automatically while you’re signed in, and **Sync to Drive** does it on demand
- Uses the `drive.file` scope
- A new Google user starts with an empty library, unless sample books were changed first

### 🔎 ISBN, Lending & Offline

- Look up a book by ISBN or scan its barcode (Open Library, with Google Books as backup)
- Record who borrowed a book and filter by **Lent out**
- Each Google account has a separate library on a shared browser
- Installable, and works offline after the first visit

### 📁 Import / Export

JSON and CSV export and import, including Goodreads CSV

### 🌙 Responsive UI

Desktop and mobile layouts, mobile bottom navigation, and light and dark themes.

---

## Getting Started

Open the [live app](https://biseshkrmahato.github.io/Home-Library/), then choose **Sign in with Google** or **Use without signing in**. The second option starts with sample books.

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

Export a JSON backup from **Sync & Data → Export JSON** now and then.

---

## Roadmap

- [ ] Due dates and reminders for lent books
- [ ] Reading streaks

---

## License

Released under the **MIT License**. See [`LICENSE`](LICENSE).

Copyright © 2026 biseshkrmahato

---

## Author

**Bisesh Kumar Mahato**
LibraryIQ: Personal Library Manager
