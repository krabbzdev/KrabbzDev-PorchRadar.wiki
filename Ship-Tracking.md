# Ship Tracking

See **cruise ships** and other boats near you, live, on the same map as the planes. It's free, using **AISStream.io**, but you need your own free key.

## How it works

Ships broadcast their position, speed, heading and destination by radio, the ship version of the ADS-B that planes use. It's called **AIS** (Automatic Identification System). Volunteers' receivers pick it up and **AISStream.io** shares it for free.

AISStream only lets a **server** connect to it (never a web page directly), so the app's own server keeps one connection open for the area around your home (about 40 miles north and south) and the dashboard asks the app for the ships. Your key stays on your PC.

## Setting it up (one time, about 2 minutes)

1. Go to **[aisstream.io](https://aisstream.io)** and click **Sign in**. It uses your **GitHub** account (free to create at github.com if you don't have one).
2. Open **API Keys** and click **Create**. Copy the key it shows. It's only shown once, so paste it somewhere safe too.
3. In the dashboard, open **⚙ Settings → More → 🚢 Ship tracking**, paste the key, and click **Save**.

Within a minute or so ships start appearing. The Settings box then shows **"✓ Connected: N ships in range"**.

Or click **🚢 Set up ship tracking** in the **Cruise ships** panel, which opens the same place.

## On the map

| Look | Meaning |
|---|---|
| **Big white ship** with a blue deck and its **name** | A cruise ship |
| Small green ship | Other passenger ship (ferry, tour boat) |
| Small blue-grey ship | Cargo ship |
| Small red ship | Tanker |
| Small orange ship | Tug, towing or pilot boat |
| Small purple ship | Sailboat or pleasure boat |
| Small grey ship | Other or unknown |

Ships point the way they're heading. Bigger ships (over 100 m) are drawn a bit bigger.

- **Cruise ships** also show their **cruise line's logo** beside the ship (Carnival, Royal Caribbean, Celebrity, Norwegian, MSC, Disney, Princess, Holland America, Viking, Virgin Voyages and more), and in the panel and card.
- **Hover** a ship for its name, type, status, destination, arrival time, size and distance from home.
- **Click** a ship for its full card: course, size, draught (how deep it sits in the water), **flag** (country of registration, from its radio ID), IMO number, call sign and MMSI, with links to **VesselFinder** and **MarineTraffic**.
- For **cruise ships**, the card also shows a **photo of the actual ship and a short description** from its Wikipedia article (class, builder, when it entered service), with a link to the full article.
- To **find a particular ship** anywhere, type its name in **Jump to**: see [Cruise Finder](Exploring-and-Jump-To#cruise-finder).
- Turn ships on or off with **🚢 Show Ships** in the top bar.

## Choosing cruise lines

In **⚙ Settings → More → 🚢 Ship tracking**, tick the cruise lines you care about (all are ticked to start; **Select all** / **Clear all** help). It decides:

- which lines' ships the app watches worldwide and remembers (see [the cruise watch](Exploring-and-Jump-To#the-cruise-watch)), and
- which cruise ships the **Cruise ships** panel lists.

Other ships near you still appear on the map whatever you choose.

### What counts as a cruise ship

A passenger ship at least 150 m (about 500 ft) long, or a ship named like a known cruise line's (Carnival, Royal Caribbean, Celebrity, Norwegian, MSC, Disney, Princess, Holland America, Viking, Margaritaville and others). Names that other ships share too (for example MSC, which also runs cargo ships, or "Vista") only count once the ship reports that it's a passenger ship.

## Cruise ships panel

In the right-hand column, under **🎧 Listen to ATC**. It lists every cruise ship within about 40 miles, nearest first:

> 🚢 **CARNIVAL PARADISE**
> Docked · to COZUMEL — 17.3 mi E

Click one to zoom the map to it and open its card. The panel header shows how many there are when it's collapsed.

## Status words

| Status | Meaning |
|---|---|
| Docked | Moored at a pier |
| At anchor | Anchored offshore |
| Stopped | Not moving (under 0.5 knots) |
| Under way at 14 kn (16 mph) | Moving, with its speed |

Arrival times are what the ship's crew entered, shown in your local time. Destinations are typed by the crew too, so you'll see things like `COZUMEL`, `US TPA` or `TAMPA`.

## Troubleshooting

- **"AISStream closed the connection right away. Check that the API key is correct."**: the key is wrong or disabled. Copy it again from aisstream.io → API Keys (create a new one if needed), paste it in Settings and Save.
- **Connected, but no ships**: AIS coverage depends on volunteers' receivers near you, and it can take a minute after connecting. Ports and shipping channels show the most.
- **To turn it off**: untick **🚢 Show Ships** (hides them), or Settings → More → **Remove** → Save (stops the connection).
- AISStream allows up to 3 connections per account, so you can run the app on up to 3 PCs with the same key.

## Privacy

Only if you add a key: AISStream receives the **area around your home** so it can send the ships there. The key is saved in `settings.json` next to the app and is never shown in the dashboard (only its last 4 characters).

## Ship specifications

Click a cruise ship for its card. Under the summary there's a **Specifications** table from the ship's Wikipedia article: year built (and age), flag, builder, class, building cost, speed, length, beam (width), gross tonnage, passengers, crew, decks, last refurbishment, who christened it, owner and operator. Ships without a Wikipedia article don't have one.

## Where is it now?

AISStream only hears ships near a coast. For a cruise ship out at sea, the card (and the Cruise Finder, when a ship can't be heard) has a **CruiseMapper ↗** link that opens CruiseMapper's live map straight on that ship by its IMO number. CruiseMapper uses satellite tracking, so it can see ships in the middle of the ocean. (The app links to it rather than copying its data, which CruiseMapper's terms don't allow.)

## Cruise lines watched

The cruise watch follows the big lines' ships worldwide (see [Settings → More](Settings)): Carnival, Royal Caribbean, Norwegian, MSC, Celebrity, Disney, Princess, Holland America, Virgin Voyages, Cunard, Azamara, Costa, AIDA, Seabourn and **Margaritaville at Sea** (its two ships, Paradise and Islander).

## Typing a ship's name

The search box forgives small typos: "Canival breeze" still finds **Carnival Breeze**. Capitals don't matter either.
