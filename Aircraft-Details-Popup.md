# Aircraft Details Popup

Click any plane (on the map, in the list, in a notification or in a leaderboard) to open its details window. Close it with **×** in the corner, the **Close** button at the bottom, or by clicking outside it. The window scrolls if it's taller than your screen.

## Photo

- A **real photo of that exact plane** from Planespotters.net, with the photographer credited.
- If there's no photo of that plane (common for private jets, whose owners often have photos withheld), a **stock photo of the aircraft model** from Wikipedia, clearly labelled "Model photo" so you know it's not the actual plane. The app finds the right model from the plane's **type code** (like `C550`, which Wikipedia's list of aircraft type designators maps to the Cessna Citation II), or by searching the model name.

The app checks that a photo really matches (tail numbers get reused, so a registration can belong to a different plane in an old photo). If the maker in the photo's description doesn't match, it's not shown.

## Links (just under the photo)

| Link | Opens |
|---|---|
| **FAA Registry ↗** | The official FAA record for US (N-number) planes |
| **FlightAware ↗** | The flight's page on FlightAware |
| **Flightradar24 ↗** | The plane's page on Flightradar24 (opens in your browser; the app does not pull data from Flightradar24)  |
| **Planespotters ↗** | More photos of the plane |
| **ADS-B Exchange** | A live map of just this plane, opened inside the app |
| **🎧 ATC** | Air traffic control for its origin and destination airports (see [Listen to ATC](Listen-to-ATC)) |
| **Share to Facebook** | Shares the flight's FlightAware page on Facebook and copies a ready-made caption to your clipboard to paste in |

## Tail number and age

The registration (tail number) in big letters, with an **age badge** worked out from the year it was built: "Brand new", "1 year old", "12 years old".

## Right now

Live stats that keep updating while the window is open: **altitude** (with ↑ climbing / ↓ descending), **speed** in mph, **distance and direction** from home, **heading** (in degrees and compass direction), **climb rate** in feet per minute, and **squawk** code.

Below that are the aircraft's identity details: manufacturer, model, year built, ICAO hex and type code (plus serial number, seats and engines when the FAA data is loaded).

## Flight path

A small map of everywhere the plane has flown **since the app first heard it**, updating every 5 seconds. Hover the start dot to see when it was first seen and at what altitude.

## Owner and registration

- By default, owner details come from the live feed and the adsbdb database.
- For **US planes** you can get the full official FAA record: owner name, type of owner (individual, LLC, corporation...), city and state, co-owners, serial number, year built, engine, and registration dates.

### Turning on full FAA data (optional)

1. Download **ReleasableAircraft.zip** from the FAA: https://registry.faa.gov/database/ReleasableAircraft.zip (about 60 MB).
2. Put it in the **same folder** as Krabbz9999-FlightTracker.exe.
3. Restart the app.

The first time it reads the zip and builds a fast lookup file (`faa-index.json`). To refresh the data later, download a newer zip and drop it in; the app notices it's newer and rebuilds. For privacy, **street addresses are never shown**, only city and state.

## Share to Facebook

The caption it copies looks like:

> ✈ Overhead now: Boeing 737-800 (SWA4489 / N8642E) · Southwest Airlines, Tampa → Denver. Tracked with KrabbzDev's Porch Radar 🛩️ flighttracker.loves3d.com

("Overhead now" when the plane is within a mile, otherwise "Flying near home".)

Facebook doesn't let apps fill in your post text, so paste it in yourself.

Next: [Today's Log and Feeder Stats](Todays-Log-and-Feeder-Stats)

## What do the numbers mean? (the ⓘ buttons)

Every number in a plane's **Right now** cards (and on the overhead close-up) has a small **i** beside it. Hover it for a quick explanation, or **click** it to show the explanation inside the card in simple words, for example:

- **Squawk**: a 4-number code the plane's radio box sends out, like a name tag, so air traffic controllers can tell which dot on their screen is which plane.
- **Vertical speed**: how fast it's going up (a plus number) or down (a minus number).
- **Altitude (pressure)** and **Altitude (GPS)**: two ways of measuring how high it is, from the air around it or from satellites.

An explanation you've opened stays open while the numbers update. Click the **i** again to close it.

## Planned route on the map

When you click a plane, its route is drawn on the map (it stays while the plane is selected, and follows it):

- a **faint solid line** from its departure airport (🛫) to where it is now,
- a **dashed line** on to its destination (🛬), labelled with the **distance to go**.

Both follow the curve of the earth, which is the shortest way and roughly how planes fly, so long routes look curved on the map. Zoom out to see the whole thing.

The route is the one the airline publishes (from adsb.lol and adsbdb), or, for private flights, the one the app worked out from where the plane took off or is landing (marked **(likely)**). Full filed flight plans, with every waypoint, aren't available for free, so the line goes straight between the airports.

## Where the photos come from

1. **Planespotters.net**: a photo of this exact plane, by its tail number.
2. **Airport-Data.com**: if Planespotters has none, another real photo of this exact plane.
3. Otherwise a **stock photo** of the same model from Wikipedia, marked **Model photo**.

Real photos credit the photographer and the site in the corner; click the credit to see the original.

## Route: where it's going

At the top of a plane's card, above **Right now**, the **Route** section shows:

- **From**: the airport it took off from
- **Going to**: where it's flying, from the route the airline publishes (marked **(likely)** when the app is only guessing, for example for a private plane, from where it took off or where it's heading)
- **Distance to go**: how far it still has to fly, in a straight line
- **Arrives in about**: a rough guess from that distance and its current speed (winds and slowing down to land change it)

Private planes and some flights don't share a flight plan, so the card says **Not published for this flight**. The route is also drawn on the map while the plane is selected. Full filed flight plans, with every waypoint, aren't available for free.

At the top of the Route section a big **from → to** header shows both airport codes with a progress bar for how far along the flight is.

### Real flight plans with your own FlightAware key (optional)

Paste a FlightAware **AeroAPI** key in **Settings → Flights** (get one at flightaware.com/aeroapi; it is separate from a FlightAware website membership). The Route section then uses FlightAware's real plan and adds the **departure** and **arrival** times (actual, estimated or scheduled) and the **flight status**. AeroAPI bills per request, so the app asks about a flight only when you open its card, at most once every 10 minutes. The key stays on your PC in settings.json and is never shown to other computers on your network.

## More data

Under **Right now** the **More data** section shows: **Control center** (the FAA air traffic control center over the plane, low or high altitudes), **Selected altitude** (what the autopilot is set to), **Altimeter setting**, **Data source** (how the plane was heard), **ICAO address** and **Position**. Each only appears when the plane sends it. Ground speed is shown; true and indicated airspeed, Mach, wind and temperature aren't in the free feed.

The links row of the tail-number panel also has **Photos** (this exact plane on JetPhotos) and **Flight history** (its recent flights on FlightAware).
