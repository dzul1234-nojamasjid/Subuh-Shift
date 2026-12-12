# 🌙 Subuh Duty · Masjid Al-Khair

A Progressive Web App (PWA) for managing daily Subuh duty tasks at Masjid Al-Khair. Track checklists, shift times, prayer times, earnings, and personal expenses — all offline-capable.

**Version:** 3.4  
**Author:** dzul art  
**Stack:** Vanilla HTML/CSS/JS + Service Worker

---

## ✨ Features

- **📋 Daily Checklist** — Sections A–J covering mosque opening, cleaning, AV checks, jemaah relations, and end-of-shift tasks.
- **🕌 Prayer Times Strip** — Shows today's six prayer times with live countdown to the next prayer.
- **⏱️ Shift Timer** — Visual progress bar for the 4:30 AM – 9:00 AM duty shift (green for work day, orange for off day).
- **📅 Week Navigation** — Browse past/future weeks; each day shows shift status and times.
- **💰 Budget Tracker** — Log monthly expenses and bills; see total and net balance.
- **🖨️ Print Modes**
  - **A:** Checklist only
  - **B:** Timesheet (for mosque)
  - **C:** Personal expenses + net balance
- **💾 Backup / Restore** — Export to JSON or CSV; restore from a JSON file.
- **🎨 Theme Toggle** — Green (default) and Blue themes.
- **📱 QR Share** — Generate a QR code to share the app URL.
- **📝 Notes** — Free-text area with auto-save for handover remarks.
- **📴 Offline Support** — Service worker caches the app for offline use.

---

## 🚀 Getting Started

### Run Locally
1. Download `index.html` and `sw.js` into the same folder.
2. Open `index.html` in any modern browser.
3. For PWA features (service worker), serve via a local HTTP server:

```bash
# Python 3
python -m http.server 8000

# Node.js (http-server)
npx http-server -p 8000
