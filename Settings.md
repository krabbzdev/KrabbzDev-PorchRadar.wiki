<!-- top -->

The tabs on the left are in four groups: **You** (Home, Alerts), **Map and look** (Map lines, Look), **Extra data** (Ships, Flights, Feeder) and **The app** (Network, Updates, What's new, Help, Credits, Reset). **Map lines** holds the radar sweep strength, line strength and flight history length; **Look** holds the size of everything, the theme and the units.
﻿# Settings

Open with **âš™ Settings** in the top bar (or click your home pin on the map). Settings has four tabs. Make your changes, then click **Save** at the bottom (or **Cancel** / **âœ•** to close without saving).

| Tab | What's in it |
|---|---|
| ðŸ“ **Location** | Your home, and an optional second place such as work |
| ðŸ”” **Alerts** | How close counts as overhead, and what the voice says |
| ðŸ–¥ **Display** | Make everything bigger or smaller |
| ðŸš¢ **Ships**, âœˆï¸ **Flights**, ðŸ“¡ **Feeder** | Ship tracking, real flight plans (your own FlightAware key) and your FlightAware feeder (all optional) |
| ðŸŒ **Network**, â¬† **Updates**, ðŸ†• **What's new**, ðŸž **Help**, ðŸ™ **Credits**, â†º **Reset** | Network access, updates, release notes, feedback and debugging, credits, and putting everything back to default |

**Your choices are kept safe.** What you pick on the dashboard (theme, voice, announcement sentence, map options and so on) is also saved in `settings.json` in the app folder on the PC running the app, so it survives updates, a changed port and a new window or browser. Phones and tablets that open the dashboard keep their own choices.

**One window.** Opening Porch Radar again (tray icon, a second launch, or after an update) brings the existing window forward instead of opening another.

## Location

### Your home

The box at the top shows where home is set now (ðŸ“ with the place name). If it says **âš  Not set yet**, search for it.

1. Type your **ZIP code** (like `33606`) **or your address** (like `200 N Pierce St, Tampa`) in **Search by ZIP code or address**.
2. Press **Enter** or click **Search**.
3. If there's one match, it's picked straight away. If there are several, a list appears ("Pick the right one"), each showing how far it is from your current home. Click the right one.
4. The box at the top changes to the new place, with "click Save to keep it".
5. Click **Save**.

> **ZIP code or address?** A ZIP code is quickest, but it puts your home in the **middle of the ZIP area**, which can be a mile or more from your house. Overhead alerts fire within about 2 nautical miles, so for accurate alerts, search your **street address**.

**Name on the map**: what the home pin is called (default "Our Home").

**Other ways to set your home** (click to open):

- **ðŸ“¡ Use my current location**: asks your browser where you are.
- **ðŸ–± Pick a spot on the map**: the window closes so you can click your house on the map, then it reopens.
- **Exact coordinates**: type a latitude and longitude.

### Second place (optional)

Click **ðŸ¢ Second place** to open it. It works the same way as home: search by ZIP code or address, give it a name (like "Work"), and it appears on the map with its distance from home. **ðŸ—‘ Remove this place** takes it off the map.

## Alerts

- **Emergency bar distance**: how close to home a plane with an emergency has to be to set off the red [emergency bar](Dashboard-Tour#-the-emergency-bar) at the top of the page: 5 to 40 nautical miles (40 to start).
- **Overhead distance**: how close a plane has to pass to set off the [overhead alerts](Overhead-Alerts): 0.2 mile to 5 miles (2.3 miles, shown as 2.0 nm, to start). It's the red dashed circle on the map, and changes as you drag.
- **Voice**: which voice speaks. **Kokoro** voices (top of the list) sound the most natural and are made on your PC after a one-time download (Heart is the default, and it downloads by itself the first time the app opens); the browser's own voices are instant. "TikTok style (automatic)" picks the most upbeat browser voice. Picking one plays it, and the line under **â–¶ Test** says which voice actually spoke (voices that don't work in your browser are marked **âš  not working here**).
- **Upbeat**: a little higher and faster, TikTok style (on by default).
- **What it says**: the sentence the upbeat voice says when a plane passes overhead. It starts as "Look, a Plane!. {airline} {type}, traveling at {speed}, and is flying at {altitude}, {destination} from {from} to {arrival}." (the app tidies "!." into a single "!" when it speaks) Rewrite it however you like; click the fill-in words (`{type}`, `{speed}`, `{altitude}`, `{destination}`, `{from}`, `{airline}`, `{distance}`, `{direction}`) to add them. Anything the app doesn't know for a plane is left out, with its lead-in word. It saves as you type.
- **â–¶ Test the voice** says it with an example plane; **Reset to default** puts the starting sentence back.
- See [Overhead Alerts](Overhead-Alerts#change-what-it-says) for examples.
- To turn the alerts themselves **on or off**, use **Overhead Plane Alert** and **ðŸ”” Sound** in the top bar.

## Display

- **Units**: tick **Pilot units** for knots and nautical miles instead of mph and miles (see [Pilot Tools](Pilot-Tools#pilot-units)).
- **Radar sweep strength**: 10% to 100% (100% to start). Makes the ðŸ“¡ Radar sweep beam fainter or stronger. Changes straight away, and it is in the tray Settings menu too.
- **Line strength**: a slider (5% to 100%, 25% to start) for how strong the plane trails look on the map: the last-hour lines (**〰 Flight history** in Map Options) and the short line behind each plane. Lower is fainter; it changes right away.
- **Flight history length**: how far back the last-hour style lines go: 15 minutes, 30 minutes, **1 hour** (the default) or 3 hours. Changes right away. The app only remembers the last 3 hours, and starts counting again whenever it restarts (including after an update).
- **Starting choices** on a fresh install: Radar theme; ⛔ TFRs, 🌙 Day/Night, 📡 Radar sweep, 〰 Flight history, ↝ Plane tails, Airports, Show planes outside the circle and Ships on; Airport Weather and Show Weather off; Overhead Plane Alert and Sound on; the Cruise ships panel minimized. Anything you change is remembered and kept through updates.
- **Theme**: the dashboard's colours. **Midnight**, **Daylight** (light), **Radar** (green on black, the default) or **Dusk** (warm plum and amber). Changes straight away and is remembered per browser; it is in the tray Settings menu too. Daylight switches the map to the Light style (and the others back to Dark) when the map is on one of those two; any other map style stays as you set it.
- **Size of everything**: 75% (smaller) to 200% (biggest). Changes straight away. Handy on a TV or wall screen.

## Ships, Flights, Feeder, Network, Updates, What's new, Help, Credits and Reset

Each of these is its own tab in Settings. The tabs run down the left side in three groups (Location, Alerts, Display; then Ships, Flights, Feeder, Network; then Updates, What's new, Help, Credits, Reset). On a narrow screen they run across the top instead.

### â†º Reset settings to default

Puts every option back to how a fresh install starts (map options, alerts, sound, voice, display, network and window settings). Your **home, office, accounts, ship tracking key and favorite planes are kept**, unless you tick **Also forget those, like a brand-new install**. It asks before doing anything.

### ðŸ†• What's new
**Show what's new** lists the notes of the latest releases (about the last eight), read from GitHub. It needs an internet connection.

### ðŸ™ Credits

Links to the list of everyone whose free data and tools the app uses (on GitHub), and to [Data Sources and Privacy](Data-Sources-and-Privacy).

### ðŸ’¡ Feedback and help

**ðŸ’¡ Send feedbackâ€¦** (here in Settings â†’ Help, and in the âœˆ tray icon's right-click menu) opens a small form with **Bug** and **Feature request** tabs. **Send** opens a pre-filled issue on the project's GitHub page (with the build, your browser and which map options are on, but never your home address or any key); nothing is sent until you press **Submit** there. **Copy** puts the same text on the clipboard, for emailing instead. A free GitHub account is needed to submit there. For something that's broken, **âœ‰ Email debug logâ€¦** (above) is better, because it attaches the app's log.

### ðŸŒ Network

**Let other devices on my home network open the dashboard** (off by default). When it's on, phones, tablets and smart TVs on the same Wi-Fi can open the dashboard in their browser at the address shown (like `http://192.168.1.20:8090`). They can **watch**, but only the PC running the app can change settings, favorites or updates, or get the debug log, and your ship tracking key never leaves the PC. The first time, Windows may show a firewall popup asking to allow **Node.js JavaScript Runtime** (the app is built on Node.js): tick **Private networks** and click **Allow access**. If you missed it, other devices can't connect until you allow it in Windows Security â†’ Firewall & network protection â†’ Allow an app through firewall. Only use it at home, not on public Wi-Fi.

### ðŸž Help and debugging

- **âœ‰ Email debug logâ€¦** gathers the app's log into one text file and opens a new email with it attached (in Outlook and most desktop mail apps). If your mail app can't take attachments that way (the new Outlook, webmail), the file's folder opens and a plain email starts, ready for you to drag the file in. Also in the âœˆ tray icon's right-click menu.
- **â¬‡ Download it instead** saves the same file through your browser.

The log (`app.log` in the app's folder, the previous one kept as `app.old.log`) records what the app does: starting, updates, connection problems, errors, crashes, and errors from the dashboard page itself. The report starts with the app's version, Windows version and a summary of your settings (yes/no only: no addresses, usernames or keys).

### â˜• Buy me a coffee

The yellow button at the bottom left of Settings (also in the tray menu) opens KrabbzDev's Buy Me a Coffee page, if you'd like to say thanks.


- **Updates**: shows your version, **Install updates automatically** (on by default), and **Check for updates** / **Install now** buttons. See [Updates and Releases](Updates-and-Releases).
- **ðŸš¢ Ship tracking** (optional, free): paste your AISStream.io API key to see cruise ships and boats. Below the key, tick the **cruise lines to watch worldwide** (all by default). The steps to get a key are right there, and on the [Ship Tracking](Ship-Tracking) page. The box shows whether it's connected and how many ships are in range. **Remove** then **Save** turns it off.
- **âœˆï¸ Flight plans** (optional, your own key): paste a FlightAware AeroAPI key to show each flight's real route, times and status on the plane card. See [Aircraft Details Popup](Aircraft-Details-Popup#real-flight-plans-with-your-own-flightaware-key-optional).
- **FlightAware feeder** (optional): only if you run your own ADS-B receiver that feeds FlightAware. Enter your username to see its stats in the [right-hand panel](Todays-Log-and-Feeder-Stats#flightaware-feeder-stats).
  - **Advanced: photo lookup contact**: Planespotters.net asks each app for a contact email or web page. Leave the default unless you have a reason to change it. If you clear it, your FlightAware page is used instead; with neither, planes show stock model photos.

## Where each setting is stored

| Setting | Stored |
|---|---|
| Home, home pin name, second place, FlightAware username, photo contact, ship tracking key, auto-update | In the app (`settings.json`), the same for every browser viewing it |
| Tracker Radius, overhead distance, all top-bar checkboxes, display size, what the voice says, ATC pick, "already announced" planes | In each browser |

## First run

The first time the app runs with no home set, Settings opens by itself as **"ðŸ‘‹ Welcome! Where's home?"**, ready for you to type your ZIP code or address. It only does this once.

Next: [Data Sources and Privacy](Data-Sources-and-Privacy)

Every option, button and tab has a tooltip: hover it to read what it does. On a phone or tablet, tap the small **?** beside a switch.
