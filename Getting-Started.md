# Getting Started

The first time it opens, a welcome box lists the three steps: tell it where home is, click the page once for sound, then watch the map.

## What you need

- A **Windows 10 or 11** PC
- An internet connection
- A web browser (Edge, Chrome or Firefox)

That's it. You **don't need admin rights** to install it.

## 1. Download and install

Download **Krabbz9999-FlightTracker-Setup.exe** from the website or the latest GitHub release, and run it:

- https://flighttracker.loves3d.com
- https://github.com/krabbzdev/KrabbzDev-PorchRadar/releases/latest

> **"Windows protected your PC"?** The app isn't code-signed, so Windows SmartScreen may warn you the first time. Click **More info** then **Run anyway**. (See [why Windows shows a warning](Updates-and-Releases#why-windows-shows-a-warning).)

The installer:

- installs **just for you, with no admin password**, into `C:\Users\Public\Apps\Krabbz9999-FlightTracker`
- adds **KrabbzDev's Porch Radar** to your Start menu
- can also add a **desktop shortcut** and **start it when you sign in to Windows** (it then starts quietly in the tray, without opening the browser)

## 2. Run it

It starts when the installer finishes (leave **Start KrabbzDev's Porch Radar now** ticked), or from the Start menu any time.

Your normal web browser opens the dashboard at **http://localhost:8090**, and a ✈ icon appears in your Windows system tray, next to the clock. There is no black console window: the app runs quietly in the background.

## 3. Tell it where home is

The very first time, a **"👋 Welcome! Where's home?"** window appears.

1. Type your **ZIP code** (like `33606`) or your **street address**, and press **Enter**.
2. If several places match, click the right one in the list.
3. Click **Save**.

A ZIP code is quickest, but your street address is more accurate, and that matters for the 1-mile overhead alerts. There are also other ways (your current location, picking a spot on the map, or exact coordinates) under **Other ways to set your home**. See [Settings](Settings#location).

This only happens once. You can change it later in **⚙ Settings**.

## 4. Watch the sky

Within a few seconds planes appear on the map and in the list. Try:

- **Hover** over a plane on the map to see a details card.
- **Click** a plane (on the map or in the list) to open its full [details popup](Aircraft-Details-Popup).
- Move the **Tracker Radius** slider to see further or closer.
- Click anywhere on the page once so your browser allows sound. Then when a plane passes within about 2 nautical miles you'll hear a chime and an announcement.

## Opening and closing it

- **Open the dashboard again:** left-click the ✈ tray icon, or go to http://localhost:8090 in your browser.
- **Stop the app:** right-click the ✈ tray icon and choose **Quit**.
- **Run it again:** from the Start menu. If it's already running, it just opens the dashboard.
- **Uninstall:** Windows **Settings → Apps → Installed apps → KrabbzDev's Porch Radar → Uninstall**. No admin needed. Your settings and log stay in the install folder; delete the folder to remove them too.

## Only on this PC

The dashboard can only be opened on the PC it's installed on. Other devices on your network can't reach it, and Windows Firewall never needs to ask about it.

## Updates

The app updates itself from GitHub automatically. When a new version is installed, any open dashboard page reloads by itself. See [Updates and Releases](Updates-and-Releases).

Next: [Dashboard Tour](Dashboard-Tour)
