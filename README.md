# 📚 Library Information System

A modern, responsive library catalog interface built with vanilla HTML, CSS, and JavaScript. Designed to support digital transformation and service automation for book discovery and management.

---

## ✨ Features

- **Book Catalog Display** — Grid-based card layout showcasing books with cover gradients, title, author, category, and year
- **Live Search** — Real-time filtering of books by typing in the search bar
- **Category Filter** — Filter books by genre: Fiksi, Romantis, Fantasi, Inspiratif
- **Favorites System** — Right-click any book card to mark/unmark it as a favorite (persisted via `localStorage`)
- **Book Detail Modal** — Click a card to view a popup with detailed book information
- **Smart Recommendation** — Automatically suggests a book based on your first favorited category
- **Export & Import** — Save and load your favorites data as a `.json` file
- **Hover Sound Effect** — Subtle audio feedback on card hover
- **Parallax Background** — Scroll-linked background movement for a dynamic feel
- **Animated UI** — Fade-in animations on page load and card appearance

---

## 🗂️ Project Structure

```
project/
└── index.html       # Single-file application (HTML + CSS + JS)
```

---

## 🚀 Getting Started

No build tools or dependencies required. Simply open the file in a browser:

```bash
# Clone or download the project
open index.html
```

Or serve it locally with any static server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js (npx)
npx serve .
```

Then open `http://localhost:8000` in your browser.

---

## 📖 Book Catalog

The system currently includes the following books:

| # | Title | Author | Category | Year |
|---|-------|--------|----------|------|
| 1 | Laskar Pelangi | Andrea Hirata | Fiksi | 2005 |
| 2 | Bumi | Tere Liye | Fantasi | 2014 |
| 3 | Dilan 1990 | Pidi Baiq | Romantis | 2014 |
| 4 | Negeri 5 Menara | Ahmad Fuadi | Inspiratif | 2009 |
| 5 | Perahu Kertas | Dee Lestari | Romantis | 2009 |

---

## 🎮 Usage Guide

| Action | How To |
|--------|--------|
| Search a book | Type in the search bar at the top |
| Filter by category | Click one of the filter buttons |
| View book details | Left-click on any book card |
| Mark as favorite | Right-click on any book card |
| Export favorites | Click the 💾 Export button |
| Import favorites | Click the 📂 Import button and select a `.json` file |

---

## 🛠️ Tech Stack

| Technology | Usage |
|------------|-------|
| HTML5 | Page structure |
| CSS3 | Styling, animations, backdrop-filter, grid layout |
| Vanilla JavaScript | Interactivity, localStorage, file I/O |
| Unsplash | Background image |
| Mixkit | Hover sound effect |

---

## 💾 Data Persistence

Favorites are stored in the browser's `localStorage` under the key `favoriteBooks` as a JSON array of book indices. This data persists across page refreshes and can be backed up using the Export feature.

---

## 🔮 Possible Improvements

- Add a form to insert new books dynamically
- Integrate a backend API for persistent server-side storage
- Add pagination for larger catalogs
- Implement user authentication for personal libraries
- Support for book cover images (URLs)
- Reading progress tracker

---

## 📄 License

This project is open source and free to use for educational and personal purposes.
