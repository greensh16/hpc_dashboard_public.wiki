# Installing

Download the build for your platform from the
[latest release](https://github.com/greensh16/hpc_dashboard_public/releases/latest).

| Platform | File |
|---|---|
| macOS (Apple Silicon and Intel) | `.dmg` |
| Windows | `.msi` |
| Linux | `.AppImage` |

There is nothing to install on the HPC itself, and no account to create.

---

## macOS: "cannot be opened because the developer cannot be verified"

The macOS builds are **not yet signed with an Apple Developer ID**, so Gatekeeper
blocks them on first open. This is expected, and says nothing about the app —
only that it has not been through Apple's paid notarisation.

Either:

**Right-click → Open.** Right-click (or Control-click) the app in Applications,
choose *Open*, then *Open* again in the dialog. macOS remembers the decision.

**Or clear the quarantine flag:**

```bash
xattr -cr "/Applications/HPC Dashboard.app"
```

If you would rather not do either, that is a reasonable position — signing is
planned, and until then the source is available to anyone at the Centre who
wants to build it themselves.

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

Profiles are stored in `config/profiles.toml` inside the app's own data
directory on your machine. Nothing is synced anywhere, and nothing is sent
anywhere except the SSH connection you configure. See the [FAQ](FAQ) for what
the app does and does not transmit.

## Uninstalling

Delete the app. On macOS also remove its data directory under
`~/Library/Application Support/` if you want the profiles gone too.
