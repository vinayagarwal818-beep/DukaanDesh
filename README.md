# DukaanDesk — Offline Shop Inventory & Billing Desktop App

DukaanDesk is an offline-first Windows desktop application built with **Electron** and **SQLite** using the DukaanDesk design system. It requires no internet connection for daily counter billing, inventory tracking, customer/dealer ledgers, reports, or backups.

## Quick Commands

```bash
# Install dependencies
npm install

# Run the desktop app in development
npm start

# Run automated backend & 10,000-item performance tests
npm test

# Build an installable Windows .exe (NSIS installer in dist/)
npm run build
```

## Folder Structure

```text
dukaandesk/
├── package.json
├── README.md
├── design/
│   └── dukaandesk_design_system.md
├── src/
│   ├── main/
│   │   ├── main.js                   # Electron main process, media protocol, PDF/PNG rendering
│   │   ├── preload.js                # Context-isolated window.api IPC bridge
│   │   ├── db.js                     # SQLite schema, WAL mode, indexes
│   │   └── services/                 # Modular backend services (items, stock, bills, parties, reports, share, backup)
│   └── renderer/
│       ├── index.html
│       ├── styles/                   # DukaanDesk design tokens & styles (light/dark)
│       └── js/                       # Bilingual EN/HI strings, modals, camera, views
└── tests/
    └── core-flows.test.js
```

## Where Data Is Stored (Windows)

All persistent shop data lives in your Windows user data directory (`%APPDATA%\dukaandesk`, shown inside **Settings → Database Backup & Restore** with quick **Open** buttons):

- **SQLite Database:** `%APPDATA%\dukaandesk\data\dukaandesk.db` (single-file database with WAL mode)
- **Product Photos & Shop Logo:** `%APPDATA%\dukaandesk\images\`
- **Automatic Daily & Manual Backups:** `%APPDATA%\dukaandesk\backups\`
- **Saved Share Cards, PDFs, Excel & Browser Catalogues:** `%APPDATA%\dukaandesk\exports\`
