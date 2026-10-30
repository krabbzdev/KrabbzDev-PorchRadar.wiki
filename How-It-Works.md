# How It Works

This page explains how the app is built, in plain language. If you're new to code (like I was when I started this), read it top to bottom; each section builds on the last.

## The big picture

The app is two programs that talk to each other, packed into one file:

1. **The server** (`server.js`): runs on your PC, fetches flight data from the internet, keeps the log, and serves the web page.
2. **The web page** (`index.html`): runs in your browser, draws the map, list and alerts.

```mermaid
flowchart LR
  subgraph Internet
    A[adsb.fi<br/>live planes]
    P[Planespotters / adsbdb /<br/>adsb.lol / Wikipedia]
    G[GitHub Releases<br/>updates]
  end
  subgraph "Your PC - Krabbz9999-FlightTracker.exe"
    S[server.js<br/>Node.js]
    F[(settings.json<br/>daily-log.json)]
    T[Tray icon helper]
  end
  B[Your browser<br/>index.html]
  A -->|every 5 s| S
  P -->|photos, routes, owners| S
  G -->|new versions| S
  S <--> F
  B <-->|every 2 s: /api/aircraft| S
  T -->|Open / Quit| S
```

Why a server *and* a page? Browsers block web pages from freely fetching data from other websites (a security rule called CORS), and a page can't save files or keep running when it's closed. The server does those jobs; the page does the drawing.

## The server: `server.js`

Written in **JavaScript** and run by **Node.js** (a program that runs JavaScript outside a browser). It uses **no extra libraries**, only what comes with Node, which keeps it small and simple.

What it does:

- **Fetches live aircraft** from adsb.fi for a 40-nautical-mile area around home. It checks every 2 seconds but only actually asks adsb.fi at most once every 5 seconds, to stay well within adsb.fi's limits.
- **Remembers each plane**: when it was first seen, where it first appeared, and its flight path (a point every ~20 seconds).
- **Keeps the daily log** of every aircraft and their personal bests, saved to `daily-log.json` every minute.
- **Looks up details** for a plane when asked: photo, owner, route, stock photo.
- **Reads the FAA registry** if you've added the zip (it includes its own small zip reader).
- **Serves the web page** and a set of **API endpoints** (URLs the page calls to get data).
- **Checks GitHub for updates** and installs them.
- **Starts the tray icon.**

### The API endpoints

An API endpoint is just a URL that returns data instead of a web page. The page calls these:

| Endpoint | Returns |
|---|---|
| `/api/aircraft` | Every aircraft nearby, with position, altitude, speed and more |
| `/api/lookup/<hex>` | Photo, owner and route for one aircraft |
| `/api/track/<hex>` | One aircraft's flight path since first seen |
| `/api/log` | Today's log and leaderboards |
| `/api/registry/<tail>` | FAA record for a US tail number |
| `/api/airports` | Airports near home |
| `/api/fastats` | FlightAware feeder stats |
| `/api/settings` | Read or save settings |
| `/api/geocode` | Turn an address into coordinates |
| `/api/version`, `/api/update` | Version info; check for and install updates |
| `/api/quit` | Stop the app (only accepted from the tray icon on the same PC) |

Try one: with the app running, open http://localhost:8090/api/aircraft in your browser to see the raw data.

## The web page: `index.html`

One file containing three languages:

- **HTML**: the structure (top bar, list, panels, dialogs)
- **CSS**: the look (colours, layout, dark theme)
- **JavaScript**: the behaviour

It uses **Leaflet**, a popular free library for interactive maps.

Every **2 seconds** the page asks the server for `/api/aircraft`, then for each plane it:

1. works out the **distance and direction from home** (with the *haversine formula*, the standard way to measure distance on a sphere),
2. decides if it's inside your **Tracker Radius** or the **1-mile overhead zone**,
3. moves its icon on the map, colours it by altitude and updates its card in the list,
4. triggers the **overhead alerts** if needed.

Things like photos and routes are fetched once per plane (`/api/lookup`) and remembered.

The predicted path and "closest point" in the takeover come from projecting the plane forward in a straight line using its speed and heading, and finding where that line passes nearest your home.

## One file to run: the single executable

Normally you'd need Node.js installed to run `server.js`. To avoid that, the app uses a Node.js feature called **Single Executable Applications (SEA)**: a copy of `node.exe` with the app's files baked inside it. So `Krabbz9999-FlightTracker.exe` contains:

- Node.js itself
- `server.js`
- `index.html` and `version.json`
- the tray icon helper

That's why the .exe is about 90 MB: most of it is Node.js.

## The tray icon helper

Node.js can't put an icon in the Windows system tray, so there's a tiny separate program for it, `tray/Tray.cs`, written in **C#** (a Microsoft language). It's about 100 lines and compiles to a 7.5 KB file.

When the app starts, it unpacks the helper next to itself and runs it, telling it the port and the app's process number. The helper:

- shows the ✈ icon (drawn by code, so there's no image file to ship)
- opens the dashboard on click, by asking the app to open it (`/api/open`)
- **Email debug log...** in its right-click menu: asks the app to gather its log; the app then starts the helper again with `--email <file>`, which opens a new email with the file attached using Windows' Simple MAPI (the same way as the BusyLightz app)
- **☕ Buy me a coffee** in its right-click menu
- **Settings** in its right-click menu: every setting, grouped like the dashboard (Map, Map options, Alerts and sound, Display, App). The dashboard sends the app its list of settings (anything on the page marked with a `data-pref` label), the helper builds the menu from it each time it opens, and what you pick goes back through the app to any open dashboard, so a new setting only needs that label to appear in the tray too. The app's own settings (updates, network access, own window) are listed directly. Open the dashboard once after installing so the list is complete.
- **Build details** at the bottom of its right-click menu: the build number, build code and date; click it to open that build on GitHub
- **Check for updates** in its right-click menu: asks the app to check GitHub (`/api/update`) and, if there's a newer build, install it; a Windows notification says what happened
- on **Quit**, asks the app to save and stop (`/api/quit`)
- watches the app and removes itself when the app stops

### The dashboard window

Browsers block sound until a page is clicked. If you turn on **Settings → Display → Dashboard window** (it's off by default), the app starts **Microsoft Edge** (or Chrome) as a small app window with three settings:

- `--app=http://localhost:8090/`: a window with no address bar or tabs
- `--autoplay-policy=no-user-gesture-required`: lets the page play sound without a click first
- `--user-data-dir=…\browser-window`: its own browser profile in the app's folder. The sound setting only applies to a browser that isn't already running with your normal profile, so this keeps it separate from your everyday browser

The page notices it's allowed to play sound (its sound player starts "running" instead of "suspended") and hides the "click to turn on sound" bar.

It's off by default because Edge's natural online voices fail in a window with its own profile ("synthesis-failed"), leaving only Windows' built-in voices. In a normal tab, the natural voices work.

## Self-updating

See [Updates and Releases](Updates-and-Releases) for the full story. In short: the app asks GitHub "what's the latest release?", downloads the new .exe if it's newer, checks it isn't corrupted, swaps it in and restarts.

## Files in the project

| File / folder | What it is |
|---|---|
| `server.js` | The server (back end) |
| `index.html` | The dashboard page (front end) |
| `version.json` | Version and build number |
| `tray/Tray.cs` | The tray icon helper (C#) |
| `sea-config.json` | Tells Node which files to bake into the .exe |
| `installer/FlightTracker.iss` | The installer recipe (Inno Setup): no admin, installs to C:\Users\Public\Apps |
| `build-exe.cmd` | Builds the .exe on your PC, for testing |
| `release.cmd` | Publishes a new version |
| `.github/workflows/release.yml` | The GitHub Actions recipe that builds and publishes releases |
| `docs/` | The website, flighttracker.loves3d.com |
| `README.md` | The project's front page on GitHub |

Next: [Updates and Releases](Updates-and-Releases)
