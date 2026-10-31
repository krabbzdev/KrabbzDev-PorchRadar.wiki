# Glossary

## Aviation terms

| Term | Meaning |
|---|---|
| **ADS-B** | *Automatic Dependent Surveillance–Broadcast*. Most aircraft broadcast their position, altitude, speed and identity by radio about once a second. Anyone with a cheap receiver can pick it up, which is what makes free flight tracking possible. |
| **ADS-B feeder** | A home receiver that shares the planes it hears with networks like FlightAware or adsb.fi. |
| **ATC** | Air traffic control: the people who direct aircraft by radio. |
| **ATIS** | A recorded airport broadcast with weather and runway information. |
| **Callsign** | The name a flight uses on the radio, like `AAL1373` (American Airlines flight 1373). Private planes usually use their tail number. |
| **Tail number / registration** | The aircraft's "licence plate", painted on it. US ones start with N (like `N367FX`). |
| **ICAO hex code** | A unique 6-character code built into each aircraft's transponder (like `a8b297`). The app uses it to tell planes apart. |
| **ICAO airline code** | A 3-letter airline code (`AAL` American, `SWA` Southwest, `DAL` Delta). The start of an airline callsign. |
| **ICAO / IATA airport codes** | 4-letter (`KTPA`) and 3-letter (`TPA`) airport codes. |
| **Squawk** | A 4-digit code the pilot sets on the transponder. 7500 = hijack, 7600 = radio failure, 7700 = emergency. |
| **Ground speed** | Speed over the ground (in knots; the app also shows mph). 1 knot ≈ 1.15 mph. |
| **Nautical mile (nm)** | 1.15 regular miles. Aviation's distance unit. |
| **MLAT** | *Multilateration*: working out the position of planes that don't broadcast it, by timing their signals at several receivers. |
| **NEXRAD** | The US weather radar network, used for the rain overlay. |
| **FAA** | US Federal Aviation Administration, which keeps the official US aircraft registry. |

## Tech terms

| Term | Meaning |
|---|---|
| **API / endpoint** | A URL that returns data (not a web page) for programs to use. See [How It Works](How-It-Works#the-api-endpoints). |
| **Back end / front end** | The back end (`server.js`) runs on your PC behind the scenes; the front end (`index.html`) is what you see in the browser. |
| **Node.js** | A program that runs JavaScript outside a web browser. The app's server runs on it. |
| **JavaScript, HTML, CSS** | The languages of the web: behaviour, structure and style. |
| **C#** | A Microsoft programming language, used for the small tray icon helper. |
| **localhost** | "This computer". `http://localhost:8090` means the app running on your own PC. |
| **Port** | A numbered "door" a program listens on. The app uses 8090, or the next free one if another program already has it (it remembers the one it picked). |
| **JSON** | A simple text format for data, like `{"build": 28}`. The settings and log files use it. |
| **Leaflet** | A free JavaScript library for interactive maps. |
| **Haversine formula** | The standard formula for the distance between two points on a globe. |
| **CORS** | A browser security rule that stops web pages fetching data from other sites freely, one reason the app has its own server. |
| **localStorage** | Storage inside your browser where a web page can remember small preferences. |
| **Git / GitHub** | Git tracks every change to code; GitHub hosts the code online. |
| **Commit** | A saved snapshot of changes in Git. |
| **Tag / Release** | A named version (like `v1.0.28`); a GitHub Release is a tag with downloadable files. |
| **GitHub Actions** | GitHub's free computers that build and publish each release automatically. |
| **Single Executable Application (SEA)** | A Node.js feature that bakes an app into a copy of `node.exe`, so it runs without installing anything. |
| **SHA-256 checksum** | A fingerprint of a file. If even one byte changes, the fingerprint changes, so it's used to check downloads. |
| **Code signing** | A digital signature that proves who published a program, so Windows trusts it. |
| **System tray** | The icons by the clock in the Windows taskbar. |
