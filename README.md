# VolaVola ✈️

**A real-time, entirely client-side flight tracker built with vanilla HTML, CSS and JavaScript.**

[![Platform](https://img.shields.io/badge/platform-Web-3ddc84)](flight-tracker/flight-tracker.html)
[![Stack](https://img.shields.io/badge/stack-HTML%2FCSS%2FJS-f7df1e)](flight-tracker/flight-tracker.html)
[![Data source](https://img.shields.io/badge/data-OpenSky%20Network-1f6feb)](https://opensky-network.org/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

🇮🇹 [Leggi in italiano](README.it.md)

VolaVola shows live air traffic on an interactive map, using data from the
[OpenSky Network](https://opensky-network.org/). There is no backend, no build step and no
dependencies to install — it's a single HTML file that runs entirely in the browser.

---

## Contents

- [Features](#features)
- [Technologies](#technologies)
- [Project structure](#project-structure)
- [Usage](#usage)
- [A note on the API](#a-note-on-the-api)
- [License](#license)

---

## Features

- 🗺️ **Interactive map** (Leaflet.js) with customizable dark/light tiles
- 📡 **Real-time data** from the OpenSky Network API, refreshed every 10 seconds
- 🎯 **Automatic demo mode**: if the API is unreachable, realistic simulated data is shown instead,
  so the app is never interrupted
- 🔍 **Search** by callsign, flight number or country
- 🎚️ **Filters** for altitude, status (airborne / on ground), country of origin
- 📍 **Geolocation**: centers the map on the user's position and shows nearby flights (within
  100 km)
- ✈️ **Flight details**: callsign, altitude, speed, heading, country of origin
- 🛤️ **Route trail**: the historical path of the selected flight
- 🌗 **Light/dark theme** toggle in the header
- 📱 **Responsive**: optimized for both mobile and desktop

---

## Technologies

| Technology | Purpose |
|---|---|
| HTML / CSS / vanilla JS | Structure, styling, logic |
| [Leaflet.js](https://leafletjs.com/) | Interactive map |
| [OpenSky Network API](https://opensky-network.org/apidoc/) | Real-time flight data |
| [CartoDB](https://carto.com/) | Map tiles (dark/light) |
| [Google Fonts](https://fonts.google.com/) | Inter + JetBrains Mono |

---

## Project structure

```
VolaVola/
├── index.html                    # Redirect to the app
└── flight-tracker/
    └── flight-tracker.html       # The full app, single-file
```

---

## Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/iAlias/VolaVola.git
   ```
2. Open `flight-tracker/flight-tracker.html` directly in your browser.

> **Note:** the app is entirely client-side and requires no backend or build step.

---

## A note on the API

The OpenSky Network API is public and free, but subject to rate limits and occasional
unavailability. When the API cannot be reached (e.g. due to the browser's CORS restrictions or
downtime), the app automatically switches to **Demo Mode**: 60 simulated flights over the Italian
area are shown so you can still explore the interface.

---

## License

Distributed under the [MIT](LICENSE) license.
