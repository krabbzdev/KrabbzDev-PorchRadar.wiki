# Dashboard Tour

**On a phone**, a bar at the bottom switches between four sections: **Map**, **Planes** (the list and your favorites), **Log** (the numbers and today's log) and **More** (feeder stats, ATC radio, Airport now and ships). Tapping a plane in the list jumps to the map.

A walk through everything on the screen, top to bottom.

On a computer or tablet the **map fills the screen** under the top bar. The stats are one slim strip, and the aircraft list (left) and the side panels (right) float over the map as see-through panels. On a phone the same parts are stacked: map, list, then panels.

## Top bar

| Control | What it does |
|---|---|
| **✈ KrabbzDev's Porch Radar** | The title. |
| **● Live via adsb.fi · time** | Shows the data is live and when it last updated. adsb.fi is the free public data source (see [Data Sources and Privacy](Data-Sources-and-Privacy)). |
| **🌐 address** | When this PC has a network address, it's shown here as a link (like `http://10.3.40.188:8090`). With [network access](Settings#-network) on, it opens the dashboard at that address, the one to type on a phone or tablet. While it's off the address is greyed with "(network access off)", and clicking it takes you to the switch in Settings → More. |
| **Tracker Radius** slider | How far from home to track, 1 to 57 miles, shown as up to 50 nm (18 nm to start). Planes inside it get listed, coloured, labelled and logged. |
| **🗺 Map Options** | A menu of everything about what the map shows (below). |
| **Overhead Plane Alert** | Turn the full-screen overhead alert on or off. |
| **🔔 Sound** | Turn the chime and spoken announcement on or off. |
| **⚙ Settings** | Open all [settings](Settings). |

Your choices are remembered by each browser.

### 🗺 Map Options menu

To keep the top bar short, everything about what the map shows is in the **🗺 Map Options ▾** menu (it says how many are on, for example "· 1 on"). Click it to open. Everything except **Show outside radius**, **Show Airports** and **🚢 Show Ships** starts **off**:

- **Show on the map**: Show outside radius, Show Airports, ⛅ Airport Weather, ⛔ TFRs, 🌙 Day/Night, 🌧 Show Weather, 📡 Radar sweep, 🚢 Show Ships

**📡 Radar sweep** draws a radar beam that turns round your Tracker Radius, with a fading trail behind it. It is off to start, follows your theme's colour, and is in the tray Settings menu too.
- **Look**: 🌍 Map style and 🗺 Chart

Click anywhere else, or press **Esc**, to close it. Tracker Radius, Overhead Plane Alert, 🔔 Sound, the volume slider and ⚙ Settings stay in the top bar.

## 🚨 The emergency bar

If any plane the app is tracking squawks an emergency code, a **red bar pulses across the very top of the page**, above everything else, with one entry per plane:

- **7700**: general emergency (the bar says EMERGENCY)
- **7600**: radio failure
- **7500**: hijack
- or an emergency status the data feed reports: medical emergency (lifeguard), minimum fuel, radio failure, hijack, downed aircraft

Each entry shows the flight (or tail number), the aircraft type, its altitude, speed, how far it is from home and which way, and the squawk. **Click an entry** to open that plane. The bar only shows planes within **40 nautical miles** (the default) of home (change it in **⚙ Settings → Alerts → Emergency bar distance**, from 5 to 40 nm; it doesn't need to be inside your Tracker Radius). It disappears when the emergency ends or the plane flies out of range. Most 7700 squawks are brief and turn out fine: it doesn't mean a crash.

**🔔 Alerts menu** in the top bar holds the Overhead Plane Alert switch, the Sound switch and the volume. The panels on the right start minimized: click a heading to open one, and the app remembers.

## Stat strip

Hover a pill and it pops out bigger, with its detail line underneath.
nOne row of small pills under the top bar (on a phone they are larger tiles with a second line of detail). Click one to jump to what it describes.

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

## Cards along the top

Eight cards sum up what's happening, each with an icon and centered text: the four live ones, which end in **Now**: 👀 **Overhead Now**, 🎯 **Closest Now**, 🪂 **Lowest Now** and ⚡ **Fastest Now**; then today's 🛫 **Aircraft today** (with yesterday's count), 🔥 **Busiest hour**, 🏆 **Top type today** (the most-seen aircraft type, with how many and the runner-up) and 🚀 **Fastest today** (the fastest plane seen, with its flight and type). Speeds follow your [units](Pilot-Tools#pilot-units).

**Click a card** to go to what it shows: Closest, Lowest and Fastest open that plane; Overhead now shows the aircraft list; Aircraft today and Busiest hour open Today's log; Top type today and Fastest today open it on the Types and Fastest tabs.

## Left column

Each aircraft in the list has a **flight strip**: **ALT** (altitude, with an arrow when climbing or descending), **GS** (ground speed), **HDG** (heading, with a small arrow pointing the way it is flying) and **DIST** (distance and direction from home). The colored edge of each card shows its altitude, using the same colors as the map. The same strip is on the card that appears when you hover a plane on the map.

The aircraft list, closest first, with **⭐ Favorite planes** under it (see [Favorite Planes](Favorite-Planes)). The **◀** button at its top right hides the whole column to give the map more room; click **▶ Aircraft** to bring it back.

## Right-hand panels

The **▶** button at the top right of this column hides it the same way.


- **FlightAware feeder stats**: a collapsible panel with your ADS-B feeder's stats from FlightAware.
- **Today's log**: a by-hour chart and leaderboards.
- **🎧 Listen to ATC**: pick a nearby airport and listen to its air traffic control.
- **🚢 Cruise ships**: cruise ships within about 40 miles, nearest first (see [Ship Tracking](Ship-Tracking)).

See [Today's Log and Feeder Stats](Todays-Log-and-Feeder-Stats) and [Listen to ATC](Listen-to-ATC).

## Pop-up notifications (toasts)

Small cards that slide in at the bottom right, for example when a **military** or **interesting** aircraft enters your radius, or any aircraft squawks an **emergency** code. Click one to open that plane. They disappear after about 12 seconds.

## Bottom-right corner

The **version and build number** (for example `v1.0 · build 67 · 2026-10-30 · 244ce3b`), the **build code** (a link to the exact code it was built from on GitHub), **⬆ Update now**, and links to the website, wiki and GitHub. See [Updates and Releases](Updates-and-Releases).

To send an idea or report a bug, use **💡 Send feedback…** in Settings → Help, or in the tray icon's right-click menu: see [Feedback](Settings#-feedback-and-help).

Next: [The Map](The-Map)
