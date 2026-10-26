# Getting Started

## What you need

- A **Windows 10 or 11** PC
- An internet connection
- A web browser (Edge, Chrome or Firefox)

That's it. Nothing else to install: the app is a single file.

## 1. Download

Download **Krabbz9999-FlightTracker.exe** from the website or the latest GitHub release:

- https://flighttracker.loves3d.com
- https://github.com/showtechclove1/krabbz9999-flighttracker/releases/latest

Put it in a folder you'll keep it in (for example `Documents\FlightTracker`). The app saves its settings and log **next to the .exe**, so keep them together.

## 2. Run it

Double-click the .exe.

> **"Windows protected your PC"?** The app isn't code-signed yet, so Windows SmartScreen may warn you the first time. Click **More info** then **Run anyway**. (Free code signing through SignPath is being set up; see [Updates and Releases](Updates-and-Releases#code-signing).)

A small black console window opens (that's the app running), and your web browser opens the dashboard at **http://localhost:8090**. A ✈ icon also appears in your Windows system tray, next to the clock.

## 3. Tell it where home is

The very first time, a **"👋 Welcome! Where's home?"** window appears.

1. Type your **ZIP code** (like `33606`) or your **street address**, and press **Enter**.
2. If several places match, click the right one in the list.
3. Click **Save**.

A ZIP code is quickest, but your street address is more accurate, and that matters for the 1-mile overhead alerts. There are also other ways (your current location, picking a spot on the map, or exact coordinates) under **Other ways to set your home**. See [Settings](Settings#location).

This only happens once. You can change it later with **🏠 Home** or **⚙ Settings**.

## 4. Watch the sky

Within a few seconds planes appear on the map and in the list. Try:

- **Hover** over a plane on the map to see a details card.
- **Click** a plane (on the map or in the list) to open its full [details popup](Aircraft-Details-Popup).
- Move the **Tracker Radius** slider to see further or closer.
- Click anywhere on the page once so your browser allows sound. Then when a plane passes within 1 mile you'll hear a chime and an announcement.

## Opening and closing it

- **Open the dashboard again:** left-click the ✈ tray icon, or go to http://localhost:8090 in your browser.
- **Stop the app:** right-click the ✈ tray icon and choose **Quit**, or close the black console window.
- **Run it again:** double-click the .exe. If it's already running, it just opens the dashboard.

## Viewing it from another device

The app runs on your PC, and other devices on your home network can view it too: browse to `http://<your-PC-name>:8090` (for example `http://loves-clove99:8090`) from a phone, tablet or TV browser. Your PC needs to stay on with the app running.

## Updates

The app updates itself from GitHub automatically. When a new version is installed, any open dashboard page reloads by itself. See [Updates and Releases](Updates-and-Releases).

Next: [Dashboard Tour](Dashboard-Tour)
