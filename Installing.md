# Installing

Download the current public build (v0.7.1) for your platform from the
[latest release](https://github.com/greensh16/hpc_dashboard_public/releases/latest).

> **Release preview:** The v0.9.0 features documented here are in preparation and are not yet in the public download. The release page is the source of truth when the new build is published.

| Platform | File |
|---|---|
| macOS (Apple Silicon and Intel) | `.dmg` |
| Windows | `.msi` |
| Linux | `.AppImage` or `.deb` |

The iPadOS target is a development preview and is **not** offered through the public release download yet. Its on-device SSH key setup and Gadi Status Home Screen widget are described below only for people testing that build.

The desktop dashboard needs no cluster-side service or dashboard account.
`logger-rs` must be available on the HPC as a module or executable so your own
job can record telemetry; see [Collecting Telemetry](Collecting-Telemetry).

---

## macOS: "cannot be opened because the developer cannot be verified"

The current macOS build is **not yet signed with an Apple Developer ID**, so
Gatekeeper may block it or report that the app is damaged on first open. This is
an Apple signing and notarisation warning, not a diagnosis of the download.

Either:

**Right-click → Open.** Right-click (or Control-click) the app in Applications,
choose *Open*, then *Open* again in the dialog. macOS remembers the decision.

**Or clear the quarantine flag:**

```bash
xattr -dr com.apple.quarantine "/Applications/HPC Dashboard Local.app"
```

Only run that command for the app you downloaded from the project's official
[release page](https://github.com/greensh16/hpc_dashboard_public/releases/latest).

## Windows: SmartScreen warning

Same situation. Click *More info* → *Run anyway*. The Windows builds are
unsigned for now.

## Linux

```bash
chmod +x HPC-Dashboard_*.AppImage
./HPC-Dashboard_*.AppImage
```

---

## Updating

The app checks for updates on launch and offers them in the footer. Updates are
verified against a signing key compiled into the app, so a tampered download is
rejected regardless of where it came from — that check is independent of the
Apple/Windows signing above.

If the check fails — offline, VPN not up yet — it stays quiet rather than
painting an error across an app you did not ask to check anything.

You can always download a release manually instead.

## Where your settings live

Profiles are stored in `profiles.toml` in the app's data directory on your
machine, alongside the local `history.sqlite3` cache. On macOS, the data
directory is under `~/Library/Application Support/`. Profiles and telemetry
are not synced. The app also contacts GitHub to check for updates; see the
[FAQ](FAQ) for details.

## Uninstalling

Delete the app. On macOS also remove its data directory under
`~/Library/Application Support/` if you want the profiles gone too.
