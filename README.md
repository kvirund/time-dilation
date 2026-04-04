# Space-Time Dilation Visualizer

Interactive web app for visualizing relativistic time dilation during interstellar travel. Choose a destination, set acceleration and coasting parameters, and see how time passes differently for the ship crew vs. observers on Earth.

## Features

- **Preset destinations** — from the Moon to Andromeda galaxy, plus custom distances
- **Adjustable flight profile** — acceleration (in g) and coasting fraction
- **Real-time charts** — velocity, Lorentz factor, and distance over mission progress
- **Journey statistics** — peak velocity, Earth/ship time, time saved, birthdays missed
- **Fuel calculator** — estimates fuel mass for chemical, fission, fusion, and antimatter drives
- **Narrative summary** — human-readable description of the journey

## Running locally

Open `index.html` in a browser — no build step required.

### With Docker

```bash
docker compose up -d
```

This serves the app via nginx on the `gateway` network.

## Tech stack

Single-file HTML/CSS/JS app using [Chart.js](https://www.chartjs.org/) for graphs. All physics calculations run client-side.
