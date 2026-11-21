# Data Sources and Privacy

## Where the data comes from

Everything comes from free, public sources. No account or API key is needed.

| What | Source | Notes |
|---|---|---|
| Live aircraft positions | [adsb.fi](https://adsb.fi) open data | A community network of volunteer ADS-B receivers. Free for personal, non-commercial use. The app asks at most once every 5 seconds. |
| Aircraft photos | [Planespotters.net](https://www.planespotters.net) | Photographer credited on every photo |
| More aircraft photos | [Airport-Data.com](https://airport-data.com) photo API | Used when Planespotters has no photo; photographer credited |
| Stock model photos | [Wikipedia](https://www.wikipedia.org) | Used when there's no photo of the actual plane. Found by the plane's type code using Wikipedia's *List of aircraft type designators*, or by searching the model name |
| Aircraft and owner info, routes | [adsbdb](https://www.adsbdb.com), [adsb.lol](https://adsb.lol) route data | |
| Full US owner records | FAA Releasable Aircraft database | Optional, you download it yourself (see [Aircraft Details Popup](Aircraft-Details-Popup#turning-on-full-faa-data-optional)) |
| Airports, runways, helipads, radio frequencies | [OurAirports](https://ourairports.com) | Public domain, downloaded once and cached (details refreshed monthly) |
| Airport weather | [Aviation Weather Center](https://aviationweather.gov) (NOAA) | US government, public domain. Only when you click an airport |
| Airport photos and summaries | [Wikipedia](https://www.wikipedia.org) | Only when you click an airport that has an article |
| ZIP code search | [Zippopotam.us](https://www.zippopotam.us) | Only when you search a ZIP code in Settings |
| Address search | [OpenStreetMap Nominatim](https://nominatim.org) | Only when you search an address in Settings |
| Feeder stats | [FlightAware](https://www.flightaware.com) public stats page | Only if you enter a username |
| Aeronautical charts | [FAA Aeronautical Information Services](https://www.faa.gov/air_traffic/flight_info/aeronav/digital_products/) | US government, public domain. Only when you pick a chart. Not for navigation |
| Airport weather dots (METARs) | [Aviation Weather Center](https://aviationweather.gov) (NOAA) | US government, public domain. For the area the map is showing |
| Temporary flight restrictions | [FAA TFR list](https://tfr.faa.gov) | US government, public domain |
| Weather radar | NWS NEXRAD via [Iowa Environmental Mesonet](https://mesonet.agron.iastate.edu) | US only |
| Ships | [AISStream.io](https://aisstream.io) live AIS data | Optional, with your own free key. See [Ship Tracking](Ship-Tracking) |
| Cruise ship details and radio IDs | [Wikipedia](https://www.wikipedia.org) | Photo, summary and MMSI from the ship's article |
| Cruise line logos | Google's website icon service | Logos are trademarks of their cruise lines |
| Jump to (places) | [OpenStreetMap Nominatim](https://nominatim.org) worldwide | Only when you search |
| Kokoro voices | [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) via kokoro-js (Apache 2.0) | Optional. Downloaded once from jsDelivr and Hugging Face when you pick one; runs in your browser |
| Airline logos | [sexym0nk3y/airline-logos](https://github.com/sexym0nk3y/airline-logos) via jsDelivr | Logos are trademarks of their airlines |
| Map | Esri World Dark Gray tiles, [Leaflet](https://leafletjs.com) | |
| ATC audio | [LiveATC.net](https://www.liveatc.net) | Opens on their site |
| Plane viewer | [ADS-B Exchange](https://globe.adsbexchange.com) | Only when you open it |

## What leaves your PC

- Your **home coordinates** go to **adsb.fi**, so it can return the planes around you. (That's how any flight tracker works.)
- **Aircraft identifiers** (tail numbers, callsigns, ICAO codes) go to Planespotters, adsbdb, adsb.lol and Wikipedia to look up photos, owners and routes.
- A **ZIP code or address** you search for in Settings goes to Zippopotam.us or OpenStreetMap, only when you click **Search**.
- Your **FlightAware username** goes to FlightAware only if you entered one.
- If you add a ship tracking key, **AISStream.io** receives your key and the **area around your home** (about 40 miles), so it can send the ships there. While you're exploring, it also receives the area you're looking at, and the cruise watch asks it for the cruise fleet's radio IDs worldwide.
- **Tail numbers** you search for, and your [favorite planes](Favorite-Planes)' codes, go to adsb.fi (live position) and adsbdb (type and owner).
- **Jump to** searches go to OpenStreetMap (places) or Wikipedia (ship names), only when you search.
- Map and radar tiles, logos and photos are loaded from their providers like any web page.
- When you click an airport, its **code or position** goes to the Aviation Weather Center for its weather report, and its Wikipedia article name (if it has one) to Wikipedia.
- If you pick a **Kokoro** voice, its files are downloaded once from jsDelivr and Hugging Face; the speech is made on your PC, so the words never leave it. Edge's "Natural" voices are made by Microsoft's speech service, so with those the words go to Microsoft. Windows' own voices (Zira, David, Mark) stay on your PC.

Nothing is sent to the app's author, and there's no tracking, analytics or account.

## Where your data is stored

Everything is on **your PC**, in the **app's folder** (`C:\Users\Public\Apps\KrabbzDev-PorchRadar` when installed with the installer):

| File | Holds |
|---|---|
| `settings.json` | Home, home pin name, office, FlightAware username, photo contact, auto-update setting, favorite planes |
| `app.log`, `app.old.log` | The debug log: what the app has been doing, for **Email debug log** |
| `planes-last-seen.json` | Where each plane the app has heard was last seen, and when (30 days; favorites kept longer) |
| `daily-log.json` | Today's log and past days' totals |
| `airports-cache.json` | The airport list (rebuilt automatically if deleted) |
| `cruise-fleet.json` | The cruise lines' ships and their radio IDs (built from Wikipedia, refreshed weekly) |
| `cruise-last-seen.json` | Where each watched cruise ship was last heard, and when |
| `aircraft-types-cache.json` | Which Wikipedia article matches each aircraft type code, for stock photos (refreshed weekly) |
| `faa-index.json` | The FAA owner lookup, only if you added the FAA zip |
| `KrabbzDev-PorchRadar-Tray.exe` | The tray icon helper (unpacked by the app) |
| `KrabbzDev-PorchRadar.exe.old` | The previous version, briefly, after an update (safe to delete) |
| `settings.json.bad` | Only if settings ever got damaged: a copy of the unreadable file |

Your **browser** also stores its own preferences (checkboxes, radius, UI scale, what the voice says and so on) in its local storage.

Photos, routes and live positions are **not saved to disk**: they're kept in memory while the app runs.

### Moving or backing up

Copy the .exe together with `settings.json` and `daily-log.json`. The cache files rebuild themselves (except `faa-index.json`, which needs the FAA zip again).

The photo strip on the overhead close-up asks Airport-Data.com for up to five photos of the plane overhead, by tail number. Each photo shows its photographer and links back to their page.

## Who can talk to the app

Since build 73 the app only takes commands from its own dashboard and its tray icon. Another website open in your browser cannot change your settings, and text that arrives from the outside data feeds is shown as plain text, never as page code. Other devices on your network can still watch when Network access is on, and still cannot change anything.
Since build 73.1 it also only answers at `http://localhost`, at this PC's number address, or at this PC's name. If you reach the app through a custom name you set up yourself (for example in a hosts file or on your router), use the number address shown under Settings, Network.
