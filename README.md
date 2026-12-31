<h1 align="center">AfterDark</h1>

<p align="center">
  Compare routes by what's around them at night.<br>
  A single-file web app that scores walking and driving routes by nearby activity after dark.
</p>

<p align="center">
  <a href="https://uzzielaslam05-maker.github.io/AfterDark/"><b>Open the live app</b></a>
</p>

<p align="center">
  <img src="docs/screenshot.png" alt="AfterDark comparing three routes at night, with scores, a score breakdown and activity dots on a dark map" width="100%">
</p>

---

## What it does

Pick a start, a destination and a departure time. AfterDark fetches alternative routes and shows how each one looks at that hour: how many places are open along the way, where help points are, what kinds of roads it uses, and where the quiet stretches are.

Walking and driving use different weightings. Drivers care about road type and turns, while walkers care about open places and public transport.

> **Important:** the Night Activity Score is an estimate of environmental activity and accessibility from open map data. It is **not** a safety rating, crime prediction or guarantee of personal safety. A quiet stretch may simply be an unmapped one. Always use your own judgement.

## Features

- **Place search as you type**, with suggestions, plus a "use my current location" button.
- **Route comparison** with up to three alternatives, each with time, distance, turn count and score.
- **Night Activity Score (0 to 100)** with an honest low-to-high range, and a full breakdown of how it was reached.
- **Opening hours checked against your departure time**, so a shop that closes at 9 pm doesn't count at 11 pm.
- **Quiet-stretch finder** that highlights parts of a route with little confirmed activity and lets you zoom to them.
- **Help points** such as pharmacies, hospitals, police, petrol stations and emergency phones, shown on the map and filterable by category.
- **Data-confidence banners** when the map data in an area is thin (for example, few opening hours are mapped).
- **Roadwork warning**, using construction ways in OpenStreetMap, and a link to open the route in Google Maps for live traffic.
- **Dark map** with a brightness slider and a light-map toggle.

## How the score works

The score is built from components, and any component with no data is left out rather than counted as zero:

| Component | What it looks at |
| --- | --- |
| Open places | Listings confirmed open at your departure time near the route |
| Spread of activity | Whether activity is steady along the route or in one clump |
| Help-point gaps | Distance between help points |
| Road types | Main roads, residential streets, service roads and paths |
| Turns | Fewer, simpler turns |
| Cameras | Mapped surveillance cameras |
| Lighting | Mapped street lighting |
| Transit | Nearby stops (walking only) |

When opening hours are missing, the app shows a range (low to high) instead of one falsely precise number.

## Data and services

| Purpose | Source |
| --- | --- |
| Map rendering | [MapLibre GL JS](https://maplibre.org/) |
| Base map tiles | Esri (no key needed), or Geoapify when a key is set |
| Place search | Photon / Nominatim, or Geoapify when a key is set |
| Routing | OSRM, or Geoapify when a key is set |
| Places, roads, hours, cameras | [OpenStreetMap](https://www.openstreetmap.org/) through the Overpass API |

Map data © OpenStreetMap contributors.

## Running it yourself

There is no build step. The whole app is one `index.html`.

1. Download or clone this repo.
2. Open `index.html` in a browser, or serve it with any static host.

It works without any key. The optional Geoapify key gives sharper tiles, better search and more reliable routing.

### Using your own Geoapify key

1. Create a free key at [geoapify.com](https://www.geoapify.com/).
2. In the app, open **Map provider & API key** and paste it in. It is stored encrypted in your browser and locked with a passphrase you choose.
3. Alternatively, set `DEFAULT_GEOAPIFY_KEY` near the top of the script. A key written into the file is readable by anyone who can see the page, so restrict it by HTTP origin in the Geoapify dashboard.

## Known limitations

- Opening hours are missing for many places in many cities, so scores can have a wide range.
- The free Overpass servers can be slow or busy. The app retries across several servers, but a first search can still take a while.
- Results depend on OpenStreetMap coverage in your area.
- This is a decision aid, not a safety tool. It cannot see crowds, lighting conditions, police presence or anything not on the map.

## Built with

HTML, CSS and vanilla JavaScript in one file. Designed with Claude.
