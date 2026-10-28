# Settings

Open with **⚙ Settings** in the top bar (or click your home pin on the map). Settings has four tabs. Make your changes, then click **Save** at the bottom (or **Cancel** / **✕** to close without saving).

| Tab | What's in it |
|---|---|
| 📍 **Location** | Your home, and an optional second place such as work |
| 🔔 **Alerts** | The voice that announces planes overhead |
| 🖥 **Display** | Make everything bigger or smaller |
| ⚙ **More** | Updates, ship tracking and your FlightAware feeder (all but updates optional) |

## Location

### Your home

The box at the top shows where home is set now (📍 with the place name). If it says **⚠ Not set yet**, search for it.

1. Type your **ZIP code** (like `33606`) **or your address** (like `200 N Pierce St, Tampa`) in **Search by ZIP code or address**.
2. Press **Enter** or click **Search**.
3. If there's one match, it's picked straight away. If there are several, a list appears ("Pick the right one"), each showing how far it is from your current home. Click the right one.
4. The box at the top changes to the new place, with "click Save to keep it".
5. Click **Save**.

> **ZIP code or address?** A ZIP code is quickest, but it puts your home in the **middle of the ZIP area**, which can be a mile or more from your house. Overhead alerts fire within 1 mile, so for accurate alerts, search your **street address**.

**Name on the map**: what the home pin is called (default "Our Home").

**Other ways to set your home** (click to open):

- **📡 Use my current location**: asks your browser where you are.
- **🖱 Pick a spot on the map**: the window closes so you can click your house on the map, then it reopens.
- **Exact coordinates**: type a latitude and longitude.

### Second place (optional)

Click **🏢 Second place** to open it. It works the same way as home: search by ZIP code or address, give it a name (like "Work"), and it appears on the map with its distance from home. **🗑 Remove this place** takes it off the map.

## Alerts

- **Overhead distance**: how close a plane has to pass to set off the [overhead alerts](Overhead-Alerts): ¼ mile to 5 miles (1 mile to start). It's the red dashed circle on the map, and changes as you drag.
- **Voice type**: what kind of voice announces planes overhead.
  - **Built-in voices**: instant, nothing to download. "TikTok style (upbeat)" (default) picks the most upbeat voice on your PC. Microsoft Edge has the most natural-sounding ones (Jenny, Aria, Ava).
  - **Kokoro**: the most natural. Downloads once (about 300 MB on PCs with a graphics card, 90 MB without).
  - **Piper**: natural. Each voice downloads once (about 60 MB).
  - **eSpeak NG**: the classic robot voice. Tiny and instant.
- **Voice**: pick one of that type's voices, then press **▶ Test** to hear it. The first test of Kokoro or Piper can take a minute while it downloads; a message shows the progress, then "✓ Ready".
- See [Overhead Alerts](Overhead-Alerts#3-chime-and-announcement) for how each one performs.
- To turn the alerts themselves **on or off**, use **Overhead Plane Alert** and **🔔 Sound** in the top bar.

## Display

- **Size of everything**: 75% (smaller) to 200% (biggest). Changes straight away. Handy on a TV or wall screen.

## More

- **Updates**: shows your version, **Install updates automatically** (on by default), and **Check for updates** / **Install now** buttons. See [Updates and Releases](Updates-and-Releases).
- **🚢 Ship tracking** (optional, free): paste your AISStream.io API key to see cruise ships and boats. Below the key, tick the **cruise lines to watch worldwide** (all by default). The steps to get a key are right there, and on the [Ship Tracking](Ship-Tracking) page. The box shows whether it's connected and how many ships are in range. **Remove** then **Save** turns it off.
- **FlightAware feeder** (optional): only if you run your own ADS-B receiver that feeds FlightAware. Enter your username to see its stats in the [right-hand panel](Todays-Log-and-Feeder-Stats#flightaware-feeder-stats).
  - **Advanced: photo lookup contact**: Planespotters.net asks each app for a contact email or web page. Leave the default unless you have a reason to change it. If you clear it, your FlightAware page is used instead; with neither, planes show stock model photos.

## Where each setting is stored

| Setting | Stored |
|---|---|
| Home, home pin name, second place, FlightAware username, photo contact, ship tracking key, auto-update | In the app (`settings.json`), the same for every browser viewing it |
| Tracker Radius, overhead distance, all top-bar checkboxes, display size, voice, ATC pick, "already announced" planes | In each browser |

## First run

The first time the app runs with no home set, Settings opens by itself as **"👋 Welcome! Where's home?"**, ready for you to type your ZIP code or address. It only does this once.

Next: [Data Sources and Privacy](Data-Sources-and-Privacy)
