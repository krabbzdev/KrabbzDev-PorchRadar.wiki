# Today's Log and Feeder Stats

## Today's log

A running record of every aircraft heard today, in the right-hand panel.

### Top numbers

Aircraft today, Busiest hour, **Top type today** and **Fastest today** are now cards along the top of the page (see [Dashboard Tour](Dashboard-Tour#cards-along-the-top)). This panel keeps the small **by-hour chart** of the day.

### Leaderboards

Click a tab to switch. Each shows the top 5 (Airlines and Types show the top 8):

| Tab | Shows |
|---|---|
| **Closest** | Aircraft that came nearest to your home |
| **Lowest** | Lowest altitude while within 2 miles of home (only counting within 2 miles, so planes landing at a nearby airport don't take over the list) |
| **Fastest** | Highest ground speed |
| **Highest** | Highest altitude |
| **Airlines** | Which airlines flew over most |
| **Types** | Most common aircraft models |
| **Special** | Military and "interesting" aircraft seen today |

Each aircraft counts once per list (its personal best), so one plane can't fill a leaderboard. Click any entry to open that plane.

### How it's kept

- The log is recorded by the app itself, so it **keeps counting even when no browser is open**, as long as the app is running.
- It's saved to `daily-log.json` next to the app **every minute** (and when you Quit), so a restart doesn't lose the day.
- It **starts fresh at midnight** (your PC's local time). Each past day's totals are kept for 30 days.

### Records, summary card and spreadsheet

- The **Records** tab shows your all-time bests (fastest, highest, closest, lowest pass) and any aircraft type seen here for the first time today. Records are kept in `records.json` next to the app and start from the day this feature arrived.
- **📸 Summary card** saves today as a picture you can share.
- **⬇ Spreadsheet (CSV)** downloads today's log: every aircraft with its first and last time, closest pass, top speed and altitude.
- A green **NEW** badge on an aircraft in the list means it has not been seen here in the last 30 days.
- The **🌅 Golden hour** stat shows the hour after sunrise or before sunset, the best light for photos.

## FlightAware feeder stats

If you run your own **ADS-B feeder** that shares data with FlightAware, this collapsible panel shows its public stats: online status, site rank, aircraft seen today and yesterday, feeder software, MLAT status, and a chart of aircraft per day over the last 14 days.

- Set your FlightAware username in [Settings](Settings#your-accounts).
- The stats are read from your public FlightAware stats page (`flightaware.com/adsb/stats/user/<name>`), checked at most every 30 minutes.
- Don't have a feeder? Leave the username blank and ignore this panel. Everything else works without one.

Next: [Listen to ATC](Listen-to-ATC)
