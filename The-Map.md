# The Map

The map shows the sky around your home on a dark street map. It refreshes every **2 seconds**.

## Legend

The **altitude colour bar** (0 to 40,000 ft) always shows at the bottom left of the map. Click **▸ Full legend** under it for a key to everything else: helicopters, special aircraft, the circles, airport types and ship types. Click **▾ Show less** to fold it away again; it stays the way you left it.

## Planes

Planes outside your Tracker Radius circle are drawn smaller and dimmer, so the ones inside stand out. When the side panels are showing, the circle is centered in the space between them.

Each aircraft is a small icon **pointing the way it's flying**: an **airliner** (a swept-wing jet), a **private or small plane** (a smaller straight-wing propeller plane), or a **helicopter** (rotor blades crossed over the body, with a tail boom). Helicopters are recognised from the aircraft category they broadcast, or from their type.

Airliners are flights with an airline callsign (like SWA1809) or an ADS-B size category of large or bigger. Light planes always count as private, as do the fractional and charter jet operators (NetJets, Flexjet and similar). Military aircraft keep the jet shape and are marked with their green MIL halo.

### Colour = altitude

The colour shows how high it is, from warm to cool:

| Colour | Altitude |
|---|---|
| Orange / yellow | Low (near the ground) |
| Green | Around 10,000 to 15,000 ft |
| Blue | Around 25,000 ft |
| Purple | 35,000 ft and above (airliner cruising height) |
| Grey | On the ground, or outside your radius |

### Labels and trails

- Planes inside your radius show their **callsign** (or tail number) next to them.
- A thin **trail** behind each plane shows where it has flown since it came into range.

### Airline logos

Airline flights show a small **airline logo** just left of the plane. The airline comes from the first three letters of the callsign: `AAL1373` is American Airlines, `SWA4489` is Southwest, `DAL...` is Delta. Private planes (whose callsign is their tail number), military and airlines missing from the logo set don't show one.

### Hover card

**Hover** the mouse over any plane to see a card with:

- photo
- callsign, tail number, and airline (or owner)
- aircraft model
- route (marked "likely" if it's a guess from the flight path)
- altitude (with ↑ climbing / ↓ descending), speed in mph
- distance and direction from home
- status (military, interesting, emergency)

The card stays live while it's open. **Click** the plane to open the full [Aircraft Details Popup](Aircraft-Details-Popup).

### Special aircraft

| Look | Meaning |
|---|---|
| Pulsing **green** halo, `MIL` | Military |
| Pulsing **purple** halo, `★` | "Interesting" (government, celebrity, unusual aircraft, as flagged in the public database) |
| Pulsing **red** halo, `SOS` | Emergency: squawking 7500 (hijack), 7600 (radio failure) or 7700 (general emergency) |

Special aircraft stay visible and in colour **even outside your radius**.

## 〰 Flight history, ↝ Plane tails and ⏪ Replay

- **Flight history** (🗺 Map Options): faint lines showing where every plane has flown recently (15 minutes to 3 hours, 1 hour to start, set in Settings → Display), coloured by altitude. The arrival and departure paths show up clearly.
- **Plane tails** (🗺 Map Options): the short tail behind each plane inside your circle, showing where it has just been.
- **Replay** (button at the bottom right of the map): a slider to scrub back through the last 3 hours of traffic. Each dot is a plane; hover for its flight and altitude. **✕ Live** goes back to now.

Both start counting when the app starts, so right after a restart there is little to show.

## Circles around home

| Circle | Meaning |
|---|---|
| **Solid blue circle** with a "20 mi" label | Your **Tracker Radius** |
| Faint **dashed blue rings** | Distance rings (every 1, 2 or 5 miles depending on the radius) |
| **Red dashed circle** labelled "Overhead 2.0 nm" | The **overhead zone**: planes inside it trigger the [overhead alerts](Overhead-Alerts). Change its size in ⚙ Settings → Alerts |

## Places (POIs)

- **🏠 Home pin**: your home, labelled "Our Home" by default. Rename it in [Settings](Settings). Click it to change your home location.
- **🏢 Office pin** (optional): a second place you add in Settings. Hover it to see how far it is from home.
- **Airports** (toggle with **Show Airports**): hover one for its name and distance from home. **Click** one (airport, heliport or seaplane base) for its details card; see [Airport and heliport details](#airport-and-heliport-details) below.

  | Marker | Type |
  |---|---|
  | Large amber square | Major airport (like TPA) |
  | Medium yellow square | Regional airport |
  | Small grey square | Small airfield |
  | Blue square | Seaplane base |
  | Purple **H** | Heliport (mostly hospital pads), appears once you zoom in |

  Names of smaller fields appear as you zoom in.

## Airport and heliport details

Click any airport, heliport (the purple **H**, mostly hospital pads) or seaplane base and a card opens with everything the app can find:

| Section | What's in it |
|---|---|
| **Top** | A photo (for airports with a Wikipedia article), the kind of field, its name, city and state |
| **Basics** | Its codes (IATA like TPA, ICAO like KTPA, FAA like FL38), elevation, distance and direction from home, whether airlines fly from it, exact position |
| **🌤 Weather** | The latest pilot weather report: a good / marginal / poor flying weather badge, temperature, wind and gusts, visibility, clouds and pressure, plus the raw report pilots read (METAR). Fields without a weather station of their own (most heliports) show the closest one and how far away it is |
| **🛬 Runways / 🅷 Helipads** | Each runway's name, length and width (helipads: their size), surface (asphalt, concrete, grass, rooftop...), whether it's lit, and any that are closed |
| **📻 Radio** | Tower, ground, approach, ATIS and other frequencies |
| **📡 Right now** | Planes on the map arriving there (or just landed), ones that left from there, and others low and close by |
| **📖 About** | A short Wikipedia summary, when there is one |
| **Links** | 🎧 Listen to ATC, AOPA airport details (US), AirNav (US), SkyVector chart, FlightAware, 🛰 satellite view on Google Maps, and the field's own website when it has one |

Runways, helipads, radio and codes come from OurAirports (downloaded once a month and kept in the app's folder). The weather comes from the US government's Aviation Weather Center and is checked when you click, at most every 10 minutes.

## Exploring and Jump to

Scroll the map more than 30 miles from home and it shows the live planes (and ships) wherever you're looking. The **Jump to** box at the top right takes you to a place, airport code or ship by name. See [Exploring and Jump To](Exploring-and-Jump-To).

## Ships

With [ship tracking](Ship-Tracking) set up, cruise ships (big, white, named) and other boats (small, coloured by type) appear on the map too. Hover or click one for details. Toggle them with **🚢 Show Ships**.

## Map style

Pick how the map looks with **🌍 Map** in the top bar (each browser remembers its choice):

| Style | Looks like |
|---|---|
| **Dark** (default) | Dark grey, so the coloured planes stand out |
| **Light** | Light grey |
| **Streets** | A normal road map |
| **Topographic** | Terrain, parks and contours |
| **Satellite** | Aerial photos, with place names on top |

All come from Esri's free maps. A [chart](#aeronautical-charts) shows on top of whichever style you pick.

## Aeronautical charts

Charts are drawn from tiles one level more detailed than the map (four small tiles where one used to be), so the small print is sharper.

Pick a chart from **🗺 Chart** in the top bar to show the FAA's own aeronautical charts under the planes (US only):

| Chart | What it is | Clearest at |
|---|---|---|
| **VFR Sectional** | The standard pilot's map for flying by sight: airports, airspace (the blue and magenta rings), towers, terrain, landmarks | Most zoom levels around home |
| **VFR Terminal Area** | A close-up version for busy airspace around big airports like Tampa, with more detail | Zoomed in |
| **IFR Low Enroute** | The "roads in the sky" (airways) that planes flying on instruments use below 18,000 ft | Zoomed in to mid-zoom |
| **IFR High Enroute** | Jet routes above 18,000 ft, covering big areas | Zoomed out |

Each chart is drawn for certain zoom levels; outside them the nearest one is stretched or shrunk to fit, so it may look blurry. The map's own place names are hidden while a chart shows (the chart has its own). Pick **None** to go back. The charts come from the **FAA's Aeronautical Information Services** (public domain) and are for interest only: **not for navigation**.

## Weather radar

Tick **🌧 Show Weather** to show live **rain radar** over the map:

- It's the US National Weather Service **NEXRAD** radar, provided by Iowa State University's Iowa Environmental Mesonet.
- It refreshes every **5 minutes**.
- It's semi-transparent so you can still see planes and streets.
- It covers the **United States only**. Elsewhere it's blank.
- When there's no rain nearby, nothing shows. That's normal.

## Zoom

- Use the **+** and **−** buttons. The **mouse wheel doesn't zoom** the map on purpose, so scrolling the page never zooms it by accident.
- The **percentage** beside the buttons shows the zoom level:
  - **100%** = your whole Tracker Radius fits on screen
  - each **+** doubles it (200%, 400%, 800%), each **−** halves it (50%, 25%)
- Zoom with the **mouse wheel** over the map, or the **+ / −** buttons.
- **🏠** (under the zoom buttons) goes straight back to home at 100%, and stops exploring somewhere else.
- The map opens at **100%**, centred on home, showing your whole Tracker Radius.
- **Click the percentage** to jump back to 100% on home.

## Map credits

Map tiles: Esri World Dark Gray. Map library: Leaflet. Shown in the bottom-right corner of the map.

Next: [Overhead Alerts](Overhead-Alerts)
