# Exploring and Jump To

Normally the dashboard shows the sky around your home. You can also look at **anywhere in the world**, live, and find a **cruise ship by name**.

## Exploring: scroll the map anywhere

Drag the map more than **30 miles** away from home (or use **Jump to**, below) and the app loads the live planes there. If [ship tracking](Ship-Tracking) is set up, it loads the ships there too. A bar appears at the top of the map:

> 🔭 Live traffic around here · ✈ 112 planes · 🚢 20 ships   **🏠 Back to home**

- Planes look the same as at home (coloured by altitude, airline logos), with **trails** that build up while you watch. **Hover** one for its card, **click** it for links to FlightAware and ADS-B Exchange.
- The aircraft list, today's log and overhead alerts **stay about home**; explored planes are only shown on the map.
- The **Cruise ships** panel switches to the cruise ships in the area you're looking at.
- If you zoom out too far (wider than about 500 nautical miles across), it asks you to zoom in. That's the biggest area the free data source can send at once.
- Click **🏠 Back to home**, or scroll back near home, to stop exploring.

Coverage depends on volunteers' receivers. Busy areas like Miami or New York show hundreds of planes; remote places like the Bahamas may show only a few, and ships far out at sea don't show at all.

## Jump to

The search box at the **top right of the map**. Type and press **Enter**:

| Type | Goes to |
|---|---|
| A city or place: `Miami`, `NYC`, `Nassau`, `London` | That place (if there are several matches, pick one from the list) |
| An airport code: `MIA`, `JFK`, `KTPA`, `NAS`, `LHR` | That airport |
| A tail number: `N1932K`, `G-EUPT` (or a 6-character ICAO code) | That plane, live or where it was last seen (see [Favorite Planes](Favorite-Planes#finding-a-plane-by-tail-number)) |
| A ship name, any capitals: `Carnival Breeze`, `carnival pride`, `Wonder of the Seas` | That ship, live or where it was last seen (see Cruise Finder below) |
| A cruise line: `Carnival`, `MSC`, `NCL`, `Royal Caribbean`, `Disney`… | A list of that line's ships: the ones on the map now first, then the rest of the fleet |
| `home` | Back to home |

Exploring starts by itself when you land somewhere away from home. Press **Esc** to close the results.

## Cruise Finder

Type a ship's name in **Jump to**, like `Carnival Breeze`, or a cruise line like `Carnival` and pick a ship from the list.

| What you see | When |
|---|---|
| The ship **live**, with its card open | It's in range of a coastal receiver right now |
| A **faded ship** labelled "last seen 9 h ago", with a card saying when and where (for example "near Galveston · Docked · heading to COZUMEL") | It's out of range now, but the app heard it before |
| "🔎 Looking for…" with a timer | The app hasn't heard it yet |

Every card and message also has **Where is it now? CruiseMapper ↗ · VesselFinder ↗** links. Those sites pay for satellite tracking, so they can show ships out at sea.

### The cruise watch

AISStream only hears ships near a coast, and keeps no history. So the app keeps its own:

- In the background it builds a list of the big cruise lines' ships (about 180) and their radio IDs (MMSI), from Wikipedia. That takes a couple of minutes the first time, then it's saved (`cruise-fleet.json`) and refreshed weekly.
- It watches **all of those ships worldwide**, all the time, with one AISStream connection.
- Every time a coastal receiver anywhere hears one, its position, speed, destination and time are saved (`cruise-last-seen.json`).

Cruise ships are in or near a port every day or two, so "last seen" is usually recent. The app only knows what it has heard **since you installed this version and while it's running**, so for the first day or two some ships won't have a sighting yet. The **Cruise ships** panel shows progress, for example "🌍 Watching 178 cruise ships worldwide · 42 seen so far".

Choose which cruise lines to watch in [Settings](Settings#more) (for example only Carnival, MSC and Norwegian). A ship you search for that isn't on the list is added to the watch as well.

Needs [ship tracking](Ship-Tracking) set up (a free AISStream key).

## How it works

- **Planes:** the app asks adsb.fi for the aircraft around the middle of the map, at most every 3 to 5 seconds, alongside the normal home feed.
- **Ships:** the area on screen is added to the app's AISStream subscription for as long as you're exploring (and 2 minutes after).
- **Places:** Jump to searches OpenStreetMap worldwide, and the app's own airport list for codes.
- **Cruise Finder and watch:** a second AISStream connection follows the cruise fleet (up to 200 ships) worldwide. Your free key allows 3 connections at once, so you can run the app on one PC with room to spare.

Exploring and searching run only while you use them. The cruise watch runs all the time in the background (it's one connection and uses very little). None of it changes the home view.
