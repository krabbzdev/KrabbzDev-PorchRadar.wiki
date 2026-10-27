# Exploring and Jump To

Normally the dashboard shows the sky around your home. You can also look at **anywhere in the world**, live, and find a **cruise ship by name**.

## Exploring: scroll the map anywhere

Drag the map more than **30 miles** away from home (or use **Jump to**, below) and the app loads the live planes there. If [ship tracking](Ship-Tracking) is set up, it loads the ships there too. A bar appears at the top of the map:

> 🔭 Live traffic around here · ✈ 112 planes · 🚢 20 ships   **🏠 Back to home**

- Planes look the same as at home (coloured by altitude, airline logos). **Hover** one for its card, **click** it for links to FlightAware and ADS-B Exchange.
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
| A ship name: `Carnival Breeze`, `Wonder of the Seas` | That ship, live (see Cruise Finder below) |
| `home` | Back to home |

Exploring starts by itself when you land somewhere away from home. Press **Esc** to close the results.

## Cruise Finder

Type a ship's full name in **Jump to**, like `Carnival Breeze`.

- If the ship is already on the map, it goes straight there and opens its card.
- Otherwise, the app looks up the ship's radio ID (its **MMSI**, listed in the ship's Wikipedia article) and asks AISStream to watch for **that one ship anywhere in the world**. You'll see "🔎 Looking for Carnival Breeze…" with a timer.
- As soon as the ship reports its position, the map flies to it and opens its card. Moving ships report every few seconds; ships in port every few minutes.
- If it hasn't reported in after 4 minutes, it's probably **at sea, beyond the reach of coastal receivers**. You'll get a link to VesselFinder to check its last known position. Once it comes back in range, the app keeps following it for 15 minutes.

Needs [ship tracking](Ship-Tracking) set up (a free AISStream key). Ship names must match the ship's Wikipedia article, which is almost always the ship's name.

## How it works

- **Planes:** the app asks adsb.fi for the aircraft around the middle of the map, at most every 3 to 5 seconds, alongside the normal home feed.
- **Ships:** the area on screen is added to the app's AISStream subscription for as long as you're exploring (and 2 minutes after).
- **Places:** Jump to searches OpenStreetMap worldwide, and the app's own airport list for codes.
- **Cruise Finder:** uses a second AISStream connection that follows just one ship worldwide. Your free key allows 3 connections at once.

All of this runs only while you're exploring or searching, and none of it changes the home view.
