# Qibla — London Mosque Locator

A browser-based web application that helps users find mosques across London, with prayer times, facilities information, and an interactive map.

---

## What the software does

Qibla is a London mosque locator web app that lets users search, filter, and explore mosques across London boroughs. It displays each mosque on an interactive map alongside key details including prayer times, address, contact info, and available facilities.

---

## Core Features Implemented

- **Search** — Filter mosques by name, borough, or postcode in real time
- **Interactive map** — All 21 mosques plotted on a Leaflet/OpenStreetMap map with clickable pins
- **Mosque detail panel** — Clicking a mosque reveals its address, phone, website, today's prayer times, and facilities
- **Facility filters** — Filter by Sisters section, Wudu facilities, Parking, Wheelchair access, Quran classes, or Open now
- **"Use my location"** — Browser geolocation places the user on the map and enables distance-based sorting
- **Prayer time display** — Five daily prayer times shown per mosque, with the current prayer highlighted
- **Sort options** — Sort results alphabetically, by borough, or by distance (when location is enabled)

---

## Setup and Run Instructions

**No installation required.** This is a single self-contained HTML file.

### Steps

1. Download or clone this repository
2. Open `index.html` in any modern web browser (Chrome, Firefox, Edge, Safari)
3. The app loads immediately — no server, no build step, no terminal needed

```
# If you have Python installed, you can optionally serve it locally:
python3 -m http.server 8000
# Then open: http://localhost:8000
```

That's it. The app runs entirely in the browser.

---

## Dependencies and Install Steps

All dependencies are loaded via CDN — no `npm install` or package manager needed.

| Dependency | Version | Purpose |
|---|---|---|
| Leaflet.js | 1.9.4 | Interactive map rendering |
| OpenStreetMap | — | Map tile layer (free, open) |
| Google Fonts | — | Playfair Display + DM Sans typefaces |

An internet connection is required for the map tiles and fonts to load. The mosque data and all application logic are embedded directly in the HTML file.

---

## Test Credentials / Sample Inputs

No login or credentials required. To test the main features:

| Action | What to do |
|---|---|
| Search | Type `tower hamlets` or `E1` in the search bar |
| Filter | Click the **Wudu** or **Parking** chip buttons |
| View details | Click any mosque card in the sidebar, or any map pin |
| Location sort | Click **Use my location** (allow browser permission), then sort by Distance |
| Prayer times | Open any mosque detail — current prayer is highlighted in green |

---

## Data

The app includes **21 London mosques** spanning boroughs including Tower Hamlets, Westminster, Harrow, Newham, Croydon, Lambeth, Brent, and more. Mosque data (addresses, coordinates, prayer times, facilities) is stored as a JavaScript array in `index.html`.

Prayer times are representative approximations for a summer day in London and are not dynamically fetched from an API.

---

## Known Limitations / What Is Not Yet Implemented

- **Prayer times are static** — they do not update daily or seasonally. A production version would integrate an API such as Aladhan or Muslim Pro
- **Mosque data is hardcoded** — the 21 mosques are embedded in the file. A real deployment would use a backend database or CMS
- **No routing/directions** — the app shows distance but does not provide walking or driving directions
- **No user accounts** — users cannot save favourite mosques between sessions
- **Map tiles require internet** — the app does not work fully offline
- **Geolocation requires HTTPS or localhost** — the "Use my location" button may not work when opening the file directly from a network share (use `python3 -m http.server` in that case)
- **Prayer times not timezone-adjusted** — times are shown as-is for London (GMT+1 BST in summer)

---

## Project Structure

```
mosque-locator/
├── index.html      # Complete application (HTML + CSS + JS in one file)
└── README.md       # This file
```

---

## Technical Decisions

- **Single-file architecture** — chosen for simplicity of submission and zero-dependency running. A marker explained this in my design documentation.
- **Leaflet + OpenStreetMap** — free, open-source, no API key required (unlike Google Maps)
- **Vanilla JS** — no framework overhead; appropriate for a focused, data-driven app of this scale
- **CSS variables** — used throughout for consistent theming and easy maintenance

---

*Assignment 3 — Project Build | London Mosque Locator*
