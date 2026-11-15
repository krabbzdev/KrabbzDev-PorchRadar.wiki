# Troubleshooting and FAQ

## Problems

### The dashboard opens on a different address than 8090

If another program is already using port 8090, the app moves to the next free port (8091, 8092 and so on) and remembers it, so the address in your browser may end in a different number. The ✈ tray icon and the address shown at the top of the page always use the right one. Starting the app a second time just opens the copy that is already running.

**Windows says "Windows protected your PC".**
The app isn't code-signed (that needs a paid certificate). Click **More info** → **Run anyway**. The full source code is public on GitHub, and every release is built there from that code (see [Updates and Releases](Updates-and-Releases#why-windows-shows-a-warning)).

**No planes appear.**
- Make sure your **home** is set (⚙ Settings).
- Check the top bar says **Live via adsb.fi**. If it shows an error, adsb.fi may be busy or your internet is down; it retries by itself.
- Try a bigger **Tracker Radius**, or tick **Show outside radius**.
- At night or in quiet areas there may simply be few planes.

**I don't hear the alert.**
- If there's a **"🔇 Sound is off until you click this page"** bar at the top, click it: browsers block sound (and the voice) until the page has been clicked, and that resets whenever the page reloads, for example after an update.
- Check **🔔 Sound** is ticked and your PC volume is up.
- Each plane is only announced once per visit (see [Overhead Alerts](Overhead-Alerts#once-per-visit-no-repeats)).
- Press **▶ Test the voice** in ⚙ Settings → Alerts.

**The voice doesn't sound like TikTok.**
The real TikTok voice isn't available to other apps. The app uses the most upbeat voice your PC has; open the dashboard in **Microsoft Edge** for the most natural-sounding ones.

**The chime plays but the voice doesn't.**
Some online voices (Chrome's "Google US English", for example) occasionally stay silent without any error. Since build 50 the app notices when speech hasn't started within 3 seconds and says it again with a voice built into Windows (like Zira). If you still hear nothing, check Windows has an English voice installed: **Windows Settings → Time & language → Speech → Manage voices**.

**Why is sound off until I click the page?**
It's a rule of every modern browser (Chrome, Edge, Firefox): a web page can't make any sound, chime or voice, until you've clicked or typed on it, so websites can't blast audio at you. The dashboard is a web page, so it has to follow it too. The rule resets each time the page reloads, including after an automatic update. One click anywhere (or on the bar) is enough until the next reload.

Click the page once and sound works; your browser can't allow it sooner. For the most natural voice, pick a **Kokoro** voice in Settings → Alerts: it is made on your PC and works in any browser.

**The voices all sound the same.**
Press **▶ Test the voice** and read the line underneath. If it says a voice "doesn't work in this browser… so Zira spoke instead", that voice (usually one of Edge's "Natural" ones) can't reach Microsoft's speech service from your PC. Pick a **Kokoro** voice instead: they're made on your PC. Unticking **Upbeat** also makes the voices sound more different from each other.

**I hear every announcement twice.**
You have more than one dashboard page open (another tab, another window, or a phone or TV with sound on), and each one used to speak. Now the app picks one page to make the sounds, a page you are looking at on this PC first, and the others stay silent. After an update, close old dashboard tabs or refresh them, because a tab still running the old version will speak on its own.

**Kokoro is slow the first time.**
It's downloading the voice once (up to a few hundred MB). After that the browser keeps it.

**An airport shows no weather, runways or radio.**
Not every field has them: many private strips and helipads have no frequencies, and the weather comes from the closest station within about 25 miles. The details download the first time the app starts (a few MB), so give it a minute after a fresh install.

**A plane has no photo, or shows "Model photo".**
Not every plane has been photographed and uploaded to Planespotters. The app then shows a stock photo of the model. Some rare models have no stock photo either.

**The weather overlay shows nothing.**
There's probably no rain nearby. It also only covers the United States.

**The owner is missing or vague.**
Add the FAA database for full US owner records: see [Aircraft Details Popup](Aircraft-Details-Popup#turning-on-full-faa-data-optional). Planes registered outside the US aren't in the FAA data.

**"Already running - opening it in your browser."**
You double-clicked it while it was already running. That's fine: it just opens the existing dashboard.

**The update didn't install.**
Open ⚙ Settings → Updates to see any error, then click **Check for updates** / **Install now**. Make sure the folder the .exe is in isn't read-only (for example, not inside `Program Files`).

**My settings disappeared.**
If `settings.json` ever gets damaged, the app keeps a copy as `settings.json.bad` and starts fresh, rather than overwriting it. Set your home again, or ask for help recovering the old file.

**There's a `.exe.old` file.**
That's the previous version left over from an update. It's safe to delete.

**The page looks too small or too big.**
⚙ Settings → Display → **UI scale**.

## FAQ

**Do I need my own ADS-B receiver?**
No. The app uses free public data from adsb.fi, collected by volunteers' receivers. (If you do have one feeding FlightAware, add your username to see its stats.)

**Does my PC need to stay on?**
Yes, the app runs on your PC, and the dashboard opens in a browser on that same PC.

**Can I use it outside the US?**
Yes. Planes, photos, routes, airports and ATC work worldwide. The weather radar and FAA owner data are US only.

**How far can it see?**
It fetches planes within about 46 miles of home and lets you choose a Tracker Radius of up to 25 miles.

**Is it free?**
Yes, free and open source (MIT License).

**Does it collect any data about me?**
No. See [Data Sources and Privacy](Data-Sources-and-Privacy).

**How do I stop it?**
Right-click the ✈ tray icon → **Quit**.

**How do I uninstall it?**
Windows **Settings → Apps → Installed apps → KrabbzDev's Porch Radar → Uninstall** (no admin needed). It stops the app, removes it and its shortcuts, and leaves your settings, log and cruise sightings in `C:\Users\Public\Apps\Krabbz9999-FlightTracker` in case you reinstall. Delete that folder to remove them too.

**Do I need admin rights?**
No. The installer installs just for you, into the shared Public folder, and the app updates itself there.
