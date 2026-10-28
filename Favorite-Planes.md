# Favorite Planes and the Plane Finder

Keep an eye on the planes you care about (your own, a friend's, a local air ambulance, a business jet you keep spotting) and find any plane by its **tail number**.

## Adding a favorite

Any of these adds a plane to **⭐ Favorite planes** (the panel on the right):

- Click the **☆** on a plane's card in the aircraft list. It turns into a gold **★**.
- Click **☆ Add to favorites** in a plane's [owner and registration panel](Aircraft-Details-Popup) or on a plane you found with the plane finder.
- Type a tail number (like `N1932K`) into the box at the top of the **⭐ Favorite planes** panel and click **⭐ Add**. You can also type the plane's 6-character ICAO code (like `a175f8`).

Click a gold **★** to remove it again. You can have up to 50.

## The Favorite planes panel

Each favorite shows its tail number, type and where it is:

| Shows | Means |
|---|---|
| **● Flying now** · altitude · speed · near a town | It's in the air (or moving on the ground) right now |
| **Last seen** 3 h ago near Orlando | Where the app last heard it, and when |
| **Not seen yet. Watching for it** | The app hasn't heard it since you added it |

Planes that are flying are listed first. **Click one** to find it on the map.

## What the app does with favorites

- **Watches them worldwide**: every 8 seconds the app looks up one favorite on adsb.fi, in turn, so each one's position is kept current wherever it is in the world (not just near home).
- **Pops up when one comes into range**: a gold **⭐ Your favorite N1932K is in range** notice, at most once every 30 minutes per plane. Click it to select the plane.
- **Marks it in the list**: a **⭐ FAVORITE** badge and a gold edge on its card.

Favorites are saved in the app (`settings.json`), so every browser on your PC shares them.

## Finding a plane by tail number

Type a tail number in the **🔎 Jump to** box at the top right of the map and press **Enter**. For example `N1932K`, `N751JS` or `G-EUPT`. Lower case is fine.

| What happens | When |
|---|---|
| The map goes to the plane and a **pulsing gold ring** marks it, with a card: photo, type, owner, altitude, speed and heading. The ring **follows the plane for 3 minutes** | It's flying now, anywhere in the world |
| A **faded plane with a dashed ring** where it was last heard, labelled "last seen 2 days ago" | It isn't flying now, but this app has heard it before (in the last 30 days, or any time for favorites) |
| A note with its type and owner, plus links to **ADS-B Exchange** (which keeps every plane's history, so it shows where it last flew) and **FlightAware**, and **☆ Add to favorites** | It isn't flying and this app has never heard it |
| "Couldn't find a plane registered…" | The tail number isn't in the aircraft database. Check it |

If a tail number is also an airfield's code, the airfield is listed too.

## Where "last seen" comes from

The app remembers **every plane it hears**, with where and when (`planes-last-seen.json` in the app's folder):

- planes in the home feed (about 46 miles around home),
- planes in any area you [explore](Exploring-and-Jump-To),
- your favorites, wherever they are,
- planes you search for.

It keeps 30 days (up to 20,000 planes); favorites are kept however long ago they were seen. So the longer the app runs, the more planes it can find.

## Privacy

Tail numbers you search for, and your favorites' codes, are sent to **adsb.fi** (for the live position) and **adsbdb** (for the type and owner). See [Data Sources and Privacy](Data-Sources-and-Privacy).
