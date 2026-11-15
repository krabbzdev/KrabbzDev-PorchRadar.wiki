# Overhead Alerts

The headline feature: when a plane flies **inside the overhead circle** around home (the red dashed circle on the map, **2 nautical miles** to start), the app lets you know two ways.

**Change the distance** in **⚙ Settings → Alerts → Overhead distance**: anything from ¼ mile to 5 miles. Drag the slider and the circle on the map changes as you go; each browser remembers its own setting.

## 1. Full-screen takeover

(Turn on/off with **Overhead Plane Alert** in the top bar.)

The whole screen switches to a close-up of the plane:

- **Big map** zoomed in on home and the plane
- **Flight path**: a solid line where it has been, and a **dashed line** where it's heading for the next 2 minutes
- **Closest point**: where it will pass nearest to your home, labelled with the distance ("Closest: 0.42 mi")
- **Details**: photo, model, airline, **from and to** airports, altitude, speed, distance
- The red 1-mile circle and your home pin

It closes by itself a few seconds after the plane leaves the zone (it stays up at least 20 seconds, since a jet crosses the 1-mile circle in about that long). Close it sooner with **× Close**.

If several planes are inside the zone, the closest one is shown.

The close-up map is a **satellite picture**, and every airport on it has a bold gold name tag, so you can see at a glance where the plane is coming from or heading.

### The dials

The close-up is headed **Traffic overhead** and has three cockpit-style dials:

- **Speed**: an airspeed dial in knots (the numbers are hundreds).
- **Heading**: a compass card that turns so the plane's heading is at the top. The blue dot points toward your home.
- **Altitude**: the altitude in a box, inside a dial whose needle shows climbing (up) or descending (down), up to 4,000 ft a minute.

The exact numbers are written under each dial, with the distance from home, squawk and time tracked below.

### More on the close-up

Scroll the panel on the right for more:

- **Route bar**: where it came from and where it is going, with how far along the flight is. An estimated route says so.
- **More photos of this plane**: up to three more photos of that exact aircraft from Airport-Data.com, each with its photographer. Click one to open it there. Many small private planes have none.
- **About this aircraft**: the year it was built and its age, its weight class, how many times it has visited in the last 30 days, and how it was heard.
- **How big is it?**: its length and wingspan beside a 45 ft school bus. Sizes are approximate, and only the common types are covered.
- **Wind and weather**: the wind and outside temperature at the plane, when it reports them (many airliners do, small planes usually do not), and the weather at the airport picked in **Airport now**.

## 2. Chime and announcement

(Turn on/off with **🔔 Sound**; set how loud with the **🔉 volume slider** beside it. Letting go of the slider plays the chime at the new volume. Each browser remembers its own.)

A three-note "ding-dong-ding" **chime**, then an upbeat, TikTok-style voice says something like:

> "Look, a Plane! Spirit Airlines Airbus A321, traveling at 543 miles per hour, and is flying at 3,500 feet, going to Fort Lauderdale from Tampa."

- **Airline**: when it's an airline flight.
- **Type**: the plane's maker and model.
- **Speed**: the current ground speed in mph.
- **Altitude**: how high it is, in feet.
- **Destination**: said when the route is known. The app waits up to about 6 extra seconds for the route lookup so it can include it. Private flights usually don't have a published route, so they skip it.

Anything the app doesn't know for a plane is simply left out, with the words around it: a private Cessna with no route just gets "Look, a Plane! Cessna 172, traveling at 120 miles per hour, and is flying at 1,500 feet."

### Change what it says

In [⚙ Settings → Alerts](Settings#alerts), the **What it says** box holds the sentence. Write anything you like and click the fill-in words to add them:

| Fill-in | Says, for example |
|---|---|
| `{type}` | Boeing 737 |
| `{speed}` | 280 miles per hour |
| `{altitude}` | 3,500 feet |
| `{destination}` | going to Orlando, M C O (the city, then the airport code spelled out so the voice doesn't read it as a word) |
| `{from}` | Tampa, T P A (write "from {from}") |
| `{airline}` | Southwest Airlines |
| `{distance}` | 0.4 miles away |
| `{direction}` | to the north east |
| `{tail}` | N 2 1 9 N V (spelled out, one character at a time) |
| `{heading}` | flying south east (the way the plane is heading) |
| `{vertical}` | climbing at 1,200 feet per minute (or descending; left out when it's level) |
| `{owner}` | owned by NetJets |
| `{age}` | 3 years old |
| `{arrival}` | arriving in about 12 minutes (needs a known destination; left out on the ground). It already says "arriving in about", so a "to" written just before it is dropped |

The default is `Look, a Plane! {airline} {type}, traveling at {speed}, and is flying at {altitude}, {destination} from {from} to {arrival}.` When every fill-in between two commas is unknown, that whole phrase is left out ("traveling at {speed}" goes completely). Otherwise a missing fill-in takes the word right before it ("at", "from", "to", "near"…) with it. Hanging commas and dashes are tidied away, and a new sentence always starts with a capital.

For example: `Look up! A {type} is flying {destination} at {altitude}.` Press **▶ Test the voice** to hear it, or **Reset to default** to go back. Each browser keeps its own.

### The voice

Pick it in **⚙ Settings → Alerts → Voice**. The list has every English voice your browser offers, with the natural-sounding ones first; picking one says a test sentence straight away.

- **TikTok style (automatic)** (the default) picks the most upbeat-sounding US voice: in **Microsoft Edge**, one of its natural online voices (Ava, Emma, Jenny, Aria…); elsewhere, Windows' Zira.
- **Upbeat** (on by default) makes any voice a little higher and faster, for that lively TikTok-style delivery. Untick it for the voice's normal pitch and speed.

| Voices | Sound | Needs |
|---|---|---|
| **Kokoro** (Heart, Bella, Nova, Sky, Nicole, Sarah, Aoede, Kore, Michael, Adam, Puck, Eric, Liam, Onyx, Echo) | The most natural. Made right on your PC | A one-time download the first time you pick one: about 300 MB on PCs with a graphics card (then about ½ second per sentence) or 90 MB without (10 to 15 seconds per sentence) |
| **Edge "Natural"** (Ava, Emma, Jenny, Aria…) | Natural | Microsoft's speech service. They don't work on every PC or network; if one fails, the app says so and marks it **⚠ not working here** |
| **Windows** (Zira, David, Mark) | Plainer, robotic | Nothing. Always work |

Because Kokoro can be slow without a graphics card, the app **makes the announcement ahead of time** for any plane it predicts will pass overhead, so it plays the moment the plane arrives. If Kokoro can't load (for example you're offline), the browser's voice says it instead. Kokoro runs inside your browser, so the words being spoken never leave your PC.

After **▶ Test the voice**, a line underneath says which voice actually spoke. Each browser remembers its own choice.

(The real TikTok voice belongs to TikTok and isn't available to other apps.)

### "Sound is off until you click this page"

Web browsers don't let a page play any sound (the chime **or** the voice) until it has been clicked at least once, and that resets every time the page reloads, including after an automatic update.

While that's the case, a bar at the top says **"🔇 Sound is off until you click this page"**. Click it (or anywhere on the page) and it plays a test chime and disappears.


## 👀 Watch list

In **⚙ Settings → Alerts → Watch list**, type words separated by commas: an aircraft type or code (`747`, `B52`, `blimp`), an owner or airline (`Coast Guard`, `NASA`), a flight or tail number, or the words `military` or `helicopter`. When a matching plane is anywhere in range you get a pop-up and, with 🔔 Sound on, a chime and a spoken "Watch list" line. Each plane alerts once an hour at most.

Emergencies (squawk 7500, 7600, 7700 or an emergency status) are spoken too, as well as shown in the red bar.

## Once per visit, no repeats

Before that: **Quiet hours**. In **⚙ Settings → Alerts → Quiet hours** you can set two times (10 PM to 7 AM to start, off until you tick it). Between them there is no chime and no voice, including watch-list and emergency lines. The full-screen close-up and the pop-ups still show.

Each plane is announced **once**. It won't trigger the takeover or announcement again until it has been **outside your Tracker Radius for 2 minutes** (so a helicopter circling nearby doesn't keep setting it off). The browser remembers this even if the page reloads (for example after an update).

## How it works (for the curious)

Every 2 seconds the page gets every aircraft's position, works out its **distance from home** using the haversine formula (the standard way to measure distance on a globe), and checks whether any are inside the overhead distance. For the takeover's predicted path and closest point, it projects the plane forward in a straight line from its current speed and heading. See [How It Works](How-It-Works).

Next: [Aircraft Details Popup](Aircraft-Details-Popup)
