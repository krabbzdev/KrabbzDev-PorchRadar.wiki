# Overhead Alerts

The headline feature: when a plane flies **inside the overhead circle** around home (the red dashed circle on the map, **1 mile** to start), the app lets you know three ways.

**Change the distance** in **⚙ Settings → Alerts → Overhead distance**: anything from ¼ mile to 5 miles. Drag the slider and the circle on the map changes as you go; each browser remembers its own setting.

## 1. Scrolling banner

A red-and-orange banner scrolls across the top of the page with the plane's details: callsign, model, airline, route, altitude, speed and distance. If several planes are within a mile, they all scroll by. Click one to open its [details popup](Aircraft-Details-Popup).

## 2. Full-screen takeover

(Turn on/off with **Overhead Plane Alert** in the top bar.)

The whole screen switches to a close-up of the plane:

- **Big map** zoomed in on home and the plane
- **Flight path**: a solid line where it has been, and a **dashed line** where it's heading for the next 2 minutes
- **Closest point**: where it will pass nearest to your home, labelled with the distance ("Closest: 0.42 mi")
- **Details**: photo, model, airline, **from and to** airports, altitude, speed, distance
- The red 1-mile circle and your home pin

It closes by itself a few seconds after the plane leaves the zone (it stays up at least 20 seconds, since a jet crosses the 1-mile circle in about that long). Close it sooner with **× Close**.

If several planes are inside the zone, the closest one is shown.

## 3. Chime and announcement

(Turn on/off with **🔔 Sound**.)

A three-note "ding-dong-ding" **chime**, then a voice says something like:

> "Overhead now! Airbus A321, going to Fort Lauderdale, at 543 miles per hour."

- **Model**: always said.
- **Destination**: said when the route is known. The app waits up to about 6 extra seconds for the route lookup so it can include it. Private flights usually don't have a published route, so they skip it.
- **Speed**: the current ground speed in mph.

Choose the voice in [Settings → Alerts](Settings#alerts). There are four kinds:

| Voice type | Sounds | Speed | Download |
|---|---|---|---|
| **Built-in** (default: "TikTok style (upbeat)") | Your PC's own voices, made a little brighter and faster | Instant | None |
| **Kokoro** | The most natural, with lively voices like Heart, Bella and Nova | About ½ second with a graphics card; 10 to 15 seconds without | About 300 MB with a graphics card, 90 MB without, once |
| **Piper** | Natural, a little calmer | 1 to 2 seconds | About 60 MB per voice, once |
| **eSpeak NG** | Classic robot computer voice | Instant | Tiny |

Kokoro, Piper and eSpeak NG run **entirely inside your browser**: their files download once and are kept, and the words being spoken never leave your PC. Because Kokoro can be slow on PCs without a graphics card, the app **prepares the announcement in advance** for any plane it predicts will pass within a mile, so it plays the moment the plane arrives. If a voice can't load (for example, you're offline), the built-in voice is used instead.

(The real TikTok voice belongs to TikTok and isn't available to other apps.)

### "Sound is off until you click this page"

Web browsers don't let a page play any sound (the chime **or** the voice) until it has been clicked at least once, and that resets every time the page reloads, including after an automatic update. While that's the case, a bar at the top of the page says **"🔇 Sound is off until you click this page"**. Click it (or anywhere on the page) and it plays a test chime and disappears.

## Once per visit, no repeats

Each plane is announced **once**. It won't trigger the takeover or announcement again until it has been **outside your Tracker Radius for 2 minutes** (so a helicopter circling nearby doesn't keep setting it off). The browser remembers this even if the page reloads (for example after an update).

## How it works (for the curious)

Every 2 seconds the page gets every aircraft's position, works out its **distance from home** using the haversine formula (the standard way to measure distance on a globe), and checks whether any are under 1 mile. For the takeover's predicted path and closest point, it projects the plane forward in a straight line from its current speed and heading. See [How It Works](How-It-Works).

Next: [Aircraft Details Popup](Aircraft-Details-Popup)
