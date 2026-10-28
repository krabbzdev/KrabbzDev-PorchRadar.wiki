# Krabbz9999 - Look A Plane!

*(Formerly "Krabbz9999 - FlightTracker". The program file, install folder, GitHub repo and website address still use "FlightTracker", so existing copies keep updating.)*

**See every plane flying over your home, live, with photos, routes and alerts when one passes right overhead.**

Krabbz9999 - Look A Plane! is a free Windows app. Double-click it, tell it where you live, and it opens a live dashboard in your web browser: a map of the sky around your home, a list of every aircraft nearby, and a full-screen alert (with a chime and a spoken announcement) whenever a plane flies within a mile of you.

![Dashboard](https://flighttracker.loves3d.com/dashboard.png)

- **Website and download:** https://flighttracker.loves3d.com
- **Latest release:** https://github.com/krabbzdev/KrabbzDev-PlaneTracker1/releases/latest
- **Source code:** https://github.com/krabbzdev/KrabbzDev-PlaneTracker1

---

## About this project

This is my first code project. It started as a small dashboard for my own ADS-B receiver (a little radio that picks up the signals planes broadcast) and grew into a full app that anyone can run using free public flight data, no receiver needed.

This wiki explains every feature, what it does, and how it works under the hood, written so it makes sense even if you've never coded.

## Where to start

| If you want to... | Read |
|---|---|
| Install it and get going | [Getting Started](Getting-Started) |
| Learn what everything on the screen is | [Dashboard Tour](Dashboard-Tour) |
| Understand the map (colours, rings, logos, weather) | [The Map](The-Map) |
| Know how overhead alerts work | [Overhead Alerts](Overhead-Alerts) |
| See what's in a plane's details window | [Aircraft Details Popup](Aircraft-Details-Popup) |
| Read the daily leaderboards and feeder stats | [Today's Log and Feeder Stats](Todays-Log-and-Feeder-Stats) |
| Listen to air traffic control | [Listen to ATC](Listen-to-ATC) |
| Track cruise ships and boats | [Ship Tracking](Ship-Tracking) |
| Look anywhere in the world, or find a ship by name | [Exploring and Jump To](Exploring-and-Jump-To) |
| Change settings | [Settings](Settings) |
| Know where the data comes from and where it's stored | [Data Sources and Privacy](Data-Sources-and-Privacy) |
| Learn how the code works | [How It Works](How-It-Works) |
| Understand updates and releases | [Updates and Releases](Updates-and-Releases) |
| Build or change the code yourself | [Building from Source](Building-from-Source) |
| Fix a problem | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |
| Look up a term (ADS-B, squawk, ICAO...) | [Glossary](Glossary) |

## Feature list at a glance

- **Live map** of aircraft around your home, coloured by altitude, with airline logos and hover cards
- **Aircraft list** beside the map, closest first, with photos, model, owner, route and live stats
- **Tracker Radius** you choose (1 to 25 miles, 20 by default)
- **Overhead alerts** inside the overhead circle (1 mile to start, adjustable): scrolling banner, full-screen takeover with the flight path, chime and spoken announcement
- **Special aircraft** highlighting: military, "interesting" and emergency squawks
- **Aircraft details popup**: photo, age, live stats, flight path, owner, FAA registry data, ADS-B Exchange viewer, Share to Facebook
- **Today's log** with leaderboards (closest, lowest, fastest, highest, airlines, aircraft types)
- **FlightAware feeder stats** for your own ADS-B feeder
- **Listen to ATC** for nearby airports through LiveATC.net
- **Weather radar** overlay (US)
- **Pilot tools**: airport weather dots, TFRs, day/night line, distance and heading tool, runway in use, sunrise/sunset, squawk and vertical speed, knots and nautical miles (see [Pilot Tools](Pilot-Tools))
- **Aeronautical charts**: the FAA's VFR Sectional, Terminal Area and IFR charts under the map
- **Cruise ships and boats**, live (free, with your own AISStream.io key), with cruise line logos and ship details
- **Explore anywhere**: scroll the map or use **Jump to** (places, airport codes) to see live traffic worldwide
- **Cruise Finder**: type a ship's name to find it live
- **Favorite planes** and the **plane finder**: star planes to watch them worldwide; type a tail number to find any plane, live or where it was last seen
- **Airports**, your **home** and an optional **office** on the map
- **Settings**: home, office, accounts, UI scale, what the voice says, updates
- **Airport details**: click any airport or helipad for runways, radio, weather and the planes there right now
- **System tray icon**, **self-updating** from GitHub Releases
