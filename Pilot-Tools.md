# Pilot Tools

Features for pilots and aviation fans. All the data is free and comes from the US government (FAA and NOAA), so most of it covers the US.

## ⛅ Airport weather on the map

Tick **⛅ Airport Weather** in the top bar to put a coloured dot on every airport that reports its weather (a METAR), showing its **flying conditions** right now:

| Dot | Category | Means |
|---|---|---|
| 🟢 Green | **VFR** | Good flying weather: clouds above 3,000 ft and more than 5 miles visibility |
| 🔵 Blue | **MVFR** | Marginal: clouds 1,000 to 3,000 ft, or 3 to 5 miles visibility |
| 🔴 Red | **IFR** | Poor: clouds 500 to 1,000 ft, or 1 to 3 miles visibility |
| 🟣 Purple | **LIFR** | Very poor: clouds under 500 ft, or under 1 mile visibility |
| ⚪ Grey | | The station didn't report enough to tell |

Hover a dot for the station and how old the report is; **click** it for temperature, wind, visibility, clouds, pressure and the raw report pilots read. Dots load for the area you're looking at (when zoomed in far enough to see a region) and refresh every 5 minutes. Source: NOAA's Aviation Weather Center.

## 🛬 Airport now

A panel on the right for one airport you pick (the 25 closest are in the list). It shows:

- **Runway in use**, worked out from the wind (planes take off and land into the wind).
- **Wind**, the flying conditions, and the **density altitude** (how high the air "feels" to a wing and engine once temperature and pressure are counted).
- **Wind on each runway**: the headwind or tailwind and the crosswind, with which side it comes from.
- **In the pattern**: every plane below 3,000 ft above the field and within 5 nautical miles. Click one to open it.
- **Report and forecast**: the raw weather report (METAR) and, for larger airports, the raw forecast (TAF).

It refreshes every 5 minutes. It is for fun, not for flight planning.

## ⛔ TFRs (temporary flight restrictions)

Tick **⛔ TFRs** to draw the FAA's current temporary flight restrictions as **red dashed areas**: VIP visits, stadiums during games, wildfires, space launches, disasters and more. Aircraft may not fly inside one without permission while it's active. Hover for its name, type and how far it is from home; click for the full card: type, state, control center, size, nearest edge from home, when the FAA list was last updated, and a link to the FAA's page, where the altitudes and times are (the FAA's map list doesn't include them).

## 🌙 Day/Night

Tick **🌙 Day/Night** to shade the part of the map where it's night right now, with a dashed line along the sunrise/sunset edge. Zoom out to see it sweep across the country. It's redrawn every 5 minutes.

## 📏 Distance and heading

Click the **📏** button under the zoom buttons, then click two points on the map. A dashed line joins them, labelled with the distance in **nautical miles** (and miles) and the **heading** from the first point to the second (and the way back), as a true heading. Click again to start a new measurement; click 📏 again or press **Esc** to finish.

## On airport cards

Click any airport for its [details card](The-Map#airport-and-heliport-details), which now also shows:

- **Sun today**: sunrise 🌅 and sunset 🌇 times there, in your PC's time.
- **Runway likely in use**: planes take off and land into the wind, so the app works out which runway end points most into the reported wind and shows it with the headwind and crosswind, for example **RWY 01R or 01L likely in use: 11 kt headwind, 6 kt crosswind**. With under 3 knots of wind it says it's calm. This is a good guess from the weather, not what the tower has announced (that's on ATIS: listen with 🎧).
- **AOPA airport details**: a link to AOPA's page for the airport (US).

## On planes

- **Squawk**: the plane's transponder code, with the special ones explained: 1200 (VFR, not talking to ATC), 7500 (hijack), 7600 (radio failure), 7700 (emergency).
- **Vertical speed**: how fast it's climbing or descending, in feet per minute.
- **Altitude (pressure)** and **Altitude (GPS)**: pressure altitude is what pilots and air traffic control use (it's what the altimeter shows); GPS altitude is the height above the earth's average sea level from satellites. They differ by a few hundred feet depending on the weather.

Squawk and vertical speed also show on a plane's hover card and the overhead close-up.

## Pilot units

**⚙ Settings → Display → Units**: tick **Pilot units** to show speeds in **knots** and distances in **nautical miles** everywhere, including the Tracker Radius, the overhead circle, the plane list, the stats and the voice ("280 knots"). Altitudes are always in feet.

## Charts

The FAA's VFR Sectional, Terminal Area and IFR charts can go under the map: see [The Map → Aeronautical charts](The-Map#aeronautical-charts).
