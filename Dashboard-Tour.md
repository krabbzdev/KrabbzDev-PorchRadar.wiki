# Dashboard Tour

A walk through everything on the screen, top to bottom.

## Top bar

| Control | What it does |
|---|---|
| **✈ Krabbz9999 - Look A Plane!** | The title. |
| **● Live via adsb.fi · time** | Shows the data is live and when it last updated. adsb.fi is the free public data source (see [Data Sources and Privacy](Data-Sources-and-Privacy)). |
| **Tracker Radius** slider | How far from home to track, 1 to 25 miles (20 by default). Planes inside it get listed, coloured, labelled and logged. |
| **Show outside radius** | Off by default. Turn on to also show planes beyond your radius, greyed out. |
| **Show Airports** | Show or hide airport markers on the map. |
| **🌧 Show Weather** | Show or hide the rain radar overlay. |
| **🚢 Show Ships** | Show or hide ships and boats (once [ship tracking](Ship-Tracking) is set up). |
| **Overhead Plane Alert** | Turn the full-screen overhead alert on or off. |
| **🔔 Sound** | Turn the chime and spoken announcement on or off. |
| **⚙ Settings** | Open all [settings](Settings). |

All the checkboxes except **Show outside radius** start **on**. Your choices are remembered by each browser.

### 🗺 Map layers menu

To keep the top bar short, everything about what the map shows is in the **🗺 Map layers ▾** menu (it says how many layers are on, for example "· 6 on"). Click it to open:

- **Show on the map**: Show outside radius, Show Airports, ⛅ Airport Weather, ⛔ TFRs, 🌙 Day/Night, 🌧 Show Weather, 🚢 Show Ships
- **Look**: 🌍 Map style and 🗺 Chart

Click anywhere else, or press **Esc**, to close it. Tracker Radius, Overhead Plane Alert, 🔔 Sound, the volume slider and ⚙ Settings stay in the top bar.

## The overhead banner

When a plane is **within 1 mile** of home, a red-and-orange banner scrolls across the top with its details. Click it to open that plane's popup. See [Overhead Alerts](Overhead-Alerts).

## Stat tiles

| Tile | Meaning |
|---|---|
| **Overhead now** | How many aircraft are inside your Tracker Radius right now (and how many are tracked in total, including outside it). |
| **Closest** | The nearest aircraft: distance and direction from home. |
| **Lowest** | The lowest aircraft in your radius that's flying (not on the ground). |
| **Fastest** | The fastest aircraft in your radius, in mph (and knots). |

## Aircraft list (left of the map)

"**Within 20 mi of home · closest first**". One card per aircraft, nearest at the top. Each card shows:

- a **photo** (a real photo of that plane, or a stock "Model photo" of its type)
- **callsign** and **tail number** (registration)
- **aircraft model** and **airline**
- **route** (from → to), or "Likely landing ..." when it's worked out from the flight path, or "Route not published"
- **owner**
- **altitude** (with ↑ climbing / ↓ descending), **speed** in mph, **distance and direction** from home, and **how long it's been in range**
- an **ADSBx** button to see it on ADS-B Exchange
- badges like **NEAR**, **OVERHEAD**, **MILITARY**, **INTERESTING** or **EMERGENCY**

Click a card to open the [Aircraft Details Popup](Aircraft-Details-Popup).

## The map

The big map in the middle. Everything about it is on [The Map](The-Map).

## Right-hand panels

- **FlightAware feeder stats**: a collapsible panel with your ADS-B feeder's stats from FlightAware.
- **Today's log**: today's count, busiest hour, a by-hour chart and leaderboards.
- **⭐ Favorite planes**: the planes you've starred, flying now or where they were last seen. See [Favorite Planes](Favorite-Planes).
- **🎧 Listen to ATC**: pick a nearby airport and listen to its air traffic control.
- **🚢 Cruise ships**: cruise ships within about 40 miles, nearest first (see [Ship Tracking](Ship-Tracking)).

See [Today's Log and Feeder Stats](Todays-Log-and-Feeder-Stats) and [Listen to ATC](Listen-to-ATC).

## Pop-up notifications (toasts)

Small cards that slide in at the bottom right, for example when a **military** or **interesting** aircraft enters your radius, or any aircraft squawks an **emergency** code. Click one to open that plane. They disappear after about 12 seconds.

## Bottom-right corner

The **version and build number** (for example `v1.0 · build 28 · 2026-10-25`) and a **GitHub ↗** link to the project.

Next: [The Map](The-Map)
