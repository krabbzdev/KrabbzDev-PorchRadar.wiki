# Updates and Releases

## Version numbers

Every version has a **version** and a **build number**, shown in the bottom-right corner, for example **v1.0 · build 28**.

- The **build number** goes up by one with every release.
- Each release is tagged on GitHub as `v1.0.<build>` (for example `v1.0.28`).

## How the app updates itself

```mermaid
sequenceDiagram
  participant App as Your app
  participant GH as GitHub Releases
  App->>GH: What's the latest release?
  GH-->>App: v1.0.28 + download link + checksum
  Note over App: Newer than mine?
  App->>GH: Download Krabbz9999-FlightTracker.exe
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

Your settings and log aren't touched by updates.

## How a release is made

This is the maintainer's side: what happens when I publish a new version.

1. Make and test the change.
2. Run **`release.cmd "What changed"`**. It:
   - adds 1 to the build number in `version.json`,
   - commits the change with Git,
   - creates a version tag (like `v1.0.29`) with the notes,
   - pushes it to GitHub.
3. The tag starts **GitHub Actions** (GitHub's free build computers), which follows `.github/workflows/release.yml` to:
   - compile the tray helper,
   - bundle everything into the single .exe,
   - sign it (once code signing is set up),
   - publish it as a new **GitHub Release** with the notes.
4. Within about a minute, running copies everywhere see the new release and update.

Because the .exe is built by GitHub from the public code, anyone can check that the download matches the source.

## Code signing

Code signing puts a verified publisher name on the .exe so Windows SmartScreen stops warning people. It's being set up through the **SignPath Foundation**, which signs open-source projects for free.

- Until it's approved, releases are unsigned and Windows may show "Windows protected your PC" (click **More info** → **Run anyway**).
- The release workflow is already prepared: once the SignPath details are added to the GitHub repository settings, every release is signed automatically.
- Code signing policy: builds are made only by GitHub Actions from this repository; the author and approver is @showtechclove1.

Next: [Building from Source](Building-from-Source)
