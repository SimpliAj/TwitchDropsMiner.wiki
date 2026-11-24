# Desktop Apps (Windows and macOS)

Standalone apps, no Docker or Python needed. Download from the [latest release](https://github.com/SimpliAj/twitchdropsminer/releases/latest). The Windows app was contributed by Trep.

## Browser requirements

- **Twitch login, integrity token and the app window** need a Chromium-based browser: Google Chrome, Microsoft Edge, Brave or Chromium. On Windows, if none of those is installed but your default browser is Chromium-based (for example Vivaldi, Opera or Helium), the app uses that.
- **Firefox and Safari** cannot be used for the app itself. They are fine only for viewing the dashboard in a tab.

## Windows

1. Download `TwitchDropsMiner-<version>-windows-x64.zip`, unzip it into a folder you can write to (not Program Files), run `TwitchDropsMiner.exe`.
2. The app isn't code-signed, so SmartScreen may ask once: **More info → Run anyway**.
3. The dashboard opens in its own window and the miner stays in the tray. Right-click the tray icon: **Open dashboard**, **Start with Windows**, **Quit**.
4. Settings and login are in `%APPDATA%\TwitchDropsMiner`.

The token browser runs on an invisible desktop. On PCs where that does not work it falls back to an off-screen window that may flash briefly.

## macOS

1. Download `...-macos-apple-silicon.zip` (M1 and newer; Apple menu → About This Mac shows "Apple M...") or `...-macos-intel.zip`.
2. Unzip, move `TwitchDropsMiner.app` to Applications.
3. The app isn't notarized, so macOS says it **"is damaged and can't be opened"**. It is not damaged. Click **Cancel**, open Terminal and run once:

   ```bash
   xattr -dr com.apple.quarantine /Applications/TwitchDropsMiner.app
   ```

   Alternatively use System Settings → Privacy & Security → **Open Anyway**.
4. Open it normally. It runs without a Dock icon and opens the dashboard in its own window. Use the dashboard's close button to quit; opening the app again brings the window back.
5. Settings and login are in `~/Library/Application Support/TwitchDropsMiner`. **Start at login** is in **Settings → System**.

## Updates

When a new version is out, the update window opens by itself the next time you open the app (once per version). **Later** closes it; the note at the bottom of the dashboard opens it again. Click **Install and restart**. The app downloads the zip for your platform from the GitHub release, checks it against the published SHA256 checksum, replaces itself and restarts. Nothing installs without your click, and your data is not touched. If the app sits in a folder it cannot write to, it says so; move it or update by hand.

Parallel copies are stopped before an update and started again afterwards.

**Windows, v1.8.29 to v1.8.32:** these versions had a bug where the app folder stayed locked and the in-app update could not replace it. Install v1.9.0 once by hand (download the zip, replace the app folder); from v1.9.0 on in-app updates work again.

## Parallel accounts

**Settings → Accounts → Instances → Add parallel account** starts another copy of the app in its own window, with its own data folder and port. Log in there with the other account. Extra copies start again the next time you open the app; the ✕ button stops one (its data stays). Several accounts from one IP can look suspicious to Twitch, so keep the number small. For Docker or source installs see [Multi-Account](Multi-Account).

## Memory guard

If the miner's memory grows too far, it restarts itself before it can freeze the computer (at half of your RAM, at most 2 GB).

## Move your data

Use [Backup & Restore](Backup-Restore) to move between the apps, Docker and source installs.
