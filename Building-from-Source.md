# Building from Source

To run the release checks yourself: `node test/smoke.js`. It needs Node.js, and Microsoft Edge or Google Chrome for the part that opens the page.

How to run and change the code yourself.

## What you need

- **Windows 10 or 11**
- **[Node.js](https://nodejs.org)** version 24 or newer
- **[Git](https://git-scm.com)** (to download the code and publish changes)
- A code editor, for example **[Visual Studio Code](https://code.visualstudio.com)**

The C# compiler for the tray helper comes with Windows already (part of .NET Framework 4).

## Get the code

```bash
git clone https://github.com/krabbzdev/KrabbzDev-PorchRadar.git
cd KrabbzDev-PorchRadar
```

## Run it while developing

```bash
node server.js
```

Then open http://localhost:8090. Edit `index.html` and just **refresh the browser** to see changes. If you edit `server.js`, stop it (Ctrl+C) and run it again.

Useful options (environment variables):

| Variable | Does |
|---|---|
| `PORT=8092` | Run on a different port, so you can test while your normal copy keeps running |
| `NO_BROWSER=1` | Don't open the browser automatically |
| `NO_TRAY=1` | Don't show the tray icon |

When run with `node server.js`, the app keeps its `settings.json` and log in the project folder. These files are in `.gitignore`, so they're never uploaded to GitHub.

## Build the .exe locally

```bash
build-exe.cmd
```

This:

1. compiles `tray/Tray.cs` into `build\Krabbz9999-FlightTracker-Tray.exe`,
2. bundles `server.js`, `index.html`, `version.json` and the tray helper into a blob (using `sea-config.json`),
3. copies your `node.exe` and injects the blob into it with the `postject` tool,

giving you `Krabbz9999-FlightTracker.exe` in the project folder. If [Inno Setup 6](https://jrsoftware.org/isinfo.php) is installed, it also builds the installer (`dist\Krabbz9999-FlightTracker-Setup.exe`) from `installer\FlightTracker.iss`. Local builds are just for testing; official releases are built by GitHub.

## Publish a release

```bash
release.cmd "Short description of what changed"
```

See [Updates and Releases](Updates-and-Releases#how-a-release-is-made) for what this does.

## Where things live in the code

| I want to change... | Look in |
|---|---|
| The look of anything | The `<style>` section at the top of `index.html` |
| The top bar, panels, Settings dialog | The HTML in the middle of `index.html` |
| Map, list, alerts, popups | The `<script>` section of `index.html` (search for comments like `// ---------- overhead takeover`) |
| Where data comes from, the log, updates | `server.js` (sections are marked with `// ----------` comments) |
| The tray icon | `tray/Tray.cs` |
| How releases are built | `.github/workflows/release.yml` |
| The website | `docs/index.html` |

## Tips for beginners

- **Search is your friend**: in VS Code, Ctrl+Shift+F searches every file. Search for text you see on screen (like "Tracker Radius") to find the code behind it.
- **The browser's developer tools** (F12) show errors in the **Console** tab and every data request in the **Network** tab.
- **Small steps**: change one thing, test, then commit with Git. If something breaks, `git diff` shows what changed and `git checkout -- <file>` undoes it.
- **Test on a second port** (`PORT=8092`) so your everyday copy keeps running.
