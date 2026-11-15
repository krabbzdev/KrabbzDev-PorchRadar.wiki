# Updates and Releases

**File names.** Since build 72.8 the files are `KrabbzDev-PorchRadar.exe` and `KrabbzDev-PorchRadar-Setup.exe`, and new installs go in `C:UsersPublicAppsKrabbzDev-PorchRadar`. A copy installed earlier keeps its old folder and file name (`Krabbz9999-FlightTracker`) and keeps updating normally, because every release still carries the old file names too. Running the new installer over it upgrades it in place: same folder, same settings, new file names.

Every release is checked automatically before it is published, on the developer's PC and again on GitHub: the app must start, its addresses must answer, and the dashboard must load in a real browser at computer and phone size with no errors, a working map, planes in the list and a tooltip on every control. If any check fails, nothing is released.

## Checking by hand

Right-click the ✈ tray icon and choose **Check for updates**, or use **⚙ Settings → Updates → Check now**. If there's a newer build it installs it and restarts; a notification says so, or that you're up to date.

## Version numbers

Every version has a **version** and a **build number**, shown in the bottom-right corner, for example **v1.0 · build 67**.

- Builds go **by day**: the first release of a day gets the next whole number (**67**), and any more the same day add a number: **67.1**, **67.2**. The next day starts again at the next whole number (68). So 67.5 means "the fifth change on day 67".
- Each release is tagged on GitHub as `v1.0.<build>` (for example `v1.0.67` or `v1.0.67.2`).
- The **build code** next to it (like `244ce3b`) is the exact version of the code the build was made from. Click it to see that code on GitHub. GitHub stamps it in when it builds.
- **⬆ Update now** (bottom right) checks GitHub and installs a newer build straight away if there is one. The tray menu has **Check for updates** too, and its right-click menu shows the build details.

## How the app updates itself

```mermaid
sequenceDiagram
  participant App as Your app
  participant GH as GitHub Releases
  App->>GH: What's the latest release?
  GH-->>App: v1.0.28 + download link + checksum
  Note over App: Newer than mine?
  App->>GH: Download KrabbzDev-PorchRadar.exe
  Note over App: Check size and SHA-256 checksum
  Note over App: Rename running .exe to .old,<br/>put the new one in place
  App->>App: Start the new version, then exit
  Note over App: Open dashboards notice the<br/>new build and reload
```

- The app checks **1 minute after it starts**, then **every 6 hours**.
- With **Install updates automatically** on (the default), it installs straight away. Otherwise Settings shows that an update is available, with an **Install now** button.
- The download is checked against the **SHA-256 checksum** GitHub publishes (a fingerprint of the file), so a damaged or tampered download is rejected.
- Windows won't let a running program overwrite itself, but it does allow **renaming** it. So the app renames itself to `.old`, saves the new version under the real name, starts it and exits. The `.old` file is cleaned up on a later start.
- Any open dashboard checks the build number every minute. When it changes, the page **reloads itself** (but never in the middle of an overhead takeover).

Your settings and log aren't touched by updates. The **installer** is what people download; the plain **.exe** in each release is what installed copies update themselves from (it also runs on its own from any folder).

## How a release is made

This is the maintainer's side: what happens when I publish a new version.

1. Make and test the change.
2. Run **`release.cmd "What changed"`**. It:
   - works out the build number (the next whole number, or a `.1`, `.2`... if there was already a release today) in `version.json`,
   - commits the change with Git,
   - creates a version tag (like `v1.0.67`) with the notes,
   - pushes it to GitHub.
3. The tag starts **GitHub Actions** (GitHub's free build computers), which follows `.github/workflows/release.yml` to:
   - compile the tray helper,
   - bundle everything into the single .exe,
   - build the installer (**KrabbzDev-PorchRadar-Setup.exe**) with [Inno Setup](https://jrsoftware.org/isinfo.php),
   - publish it as a new **GitHub Release** with the notes.
4. Within about a minute, running copies everywhere see the new release and update.

Because the .exe is built by GitHub from the public code, anyone can check that the download matches the source.

## Why Windows shows a warning

Windows SmartScreen warns about programs that aren't **code-signed** (signed with a paid certificate that names the publisher). This app isn't signed, so the first time you run it, Windows may show "Windows protected your PC". Click **More info** → **Run anyway**.

Every release is built by GitHub Actions from the public source code in this repository, never on a personal computer, so anyone can check exactly what it does.

Next: [Building from Source](Building-from-Source)
