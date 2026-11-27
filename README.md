<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/readme-banner-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="assets/brand/readme-banner-light.png" />
  <img src="assets/brand/readme-banner-dark.png" width="840" alt="SlideTab: Trackpad window switching for macOS" />
</picture>

<p>
  <strong>Trackpad window switching for macOS. Native Swift, Force Touch haptics, no telemetry.</strong>
</p>

<p>
  <img src="https://img.shields.io/badge/macOS-14%2B-1d1d1f?style=flat-square&logo=apple&logoColor=white" alt="macOS 14+" />
  <img src="https://img.shields.io/badge/Swift-5.10-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift 5.10" />
  <img src="https://img.shields.io/badge/Privacy-No_Telemetry_%C2%B7_Offline_License-10B981?style=flat-square" alt="No Telemetry, Offline License" />
</p>

</div>

---

<h3 align="center">Window Ping-Pong</h3>
<p align="center">
  Touch with 4 fingers and lift (<code>0px</code> slide) to bounce straight between your two most recent windows.
</p>
<p align="center">
  <img src="website/demos/slidetab-1-window-ping-pong.gif" width="760" alt="Window Ping-Pong: touch the trackpad with 4 fingers and lift with 0px slide to bounce between your two most recent windows" />
</p>

<br/>

<h3 align="center">One-Finger Glide</h3>
<p align="center">
  Summon with 4 fingers, drop 3, and glide or reverse across windows with one relaxed finger.
</p>
<p align="center">
  <img src="website/demos/slidetab-2-one-finger-glide.gif" width="760" alt="One-Finger Glide: summon with 4 fingers, drop 3, and glide across windows with one finger" />
</p>

<br/>

<h3 align="center">Close &amp; Quit in Place (<code>W</code> / <code>Q</code>)</h3>
<p align="center">
  Press <code>W</code> to close the highlighted window or <code>Q</code> to quit an app without leaving the Switch Bar.
</p>
<p align="center">
  <img src="website/demos/slidetab-3-clean-wq.gif" width="760" alt="Close and Quit in Place: press W to close the highlighted window or Q to quit an app without leaving the bar" />
</p>

<br/>

<h3 align="center">Vertical Window List</h3>
<p align="center">
  Switch to the vertical list layout to scan full window titles with a <code>1:1</code> downward glide and parked minimized windows.
</p>
<p align="center">
  <img src="website/demos/slidetab-4-vertical-list.gif" width="760" alt="Vertical Window List: scan full window titles with a 1:1 downward glide and parked minimized windows" />
</p>

---

## What it does

Rest 4 fingers on your trackpad to summon the Switch Bar, glide left or right with Force Touch alignment haptics, and lift to switch. You can also trigger it with 3 fingers, a 2-finger top-edge scrub, Resting-Thumb Clutch, or Mouse Scroll Switch (`⌥ + Scroll`) on desktop and closed-lid Macs.

- Switch across every individual window (including minimized windows parked at the tail and windows on other Spaces), apps only (`Cmd + Tab`), or the current app (`Cmd + \``). Press on a tile to fan out its open windows or browser tabs, or hold `Space` to peek.
- Act directly inside the Switch Bar: `W` closes a window, `Q` quits an app, `D` or `H` minimizes or hides, `B` toggles Demo Shield to hide personal messengers during screen shares, and `F`, `/`, or `⌘F` filters open windows and tabs by title, app, git branch, or `:port`.
- Drag files across windows and Spaces with Carry & Drop. Hold 3+ fingers mid-drag (or tap `Space`) to open the Carry Bar, hover `1.05 s` to raise the target window, or drop onto `Park` to batch items in a floating Carry Pill.
- Split or expand windows with Resting-Thumb Clutch: park your thumb on the bottom edge and glide 2 fingers left or right to split 50/50, or up to expand to 100%.
- Track local coding agents in Live Cockpit (`Settings › Coding`): opt-in hooks for Claude Code, Codex, Gemini CLI, Cursor, and Antigravity send `Working`, `Needs You`, `Done`, and `Failed` pulses over macOS `DistributedNotificationCenter` with branch and `:port` tags.

SlideTab runs on an event-driven IOKit and Accessibility architecture (`0.0` idle Energy Impact, no background timers, no Screen Recording permission, no third-party analytics SDKs). Licensing is handled by the first-party open-source [SeatStamp](https://github.com/denissitnikov/seatstamp) package using offline `CryptoKit` Ed25519 verification. Activation contacts `activate.slidetab.app` once with your license key and an irreversible hardware hash; after that, license checks stay offline. One signed weekly update check (app version only) can be turned off in the menu bar menu (`Check for Updates Weekly`). See [PRIVACY.md](PRIVACY.md) for the full breakdown.

---

## Install and pricing

```bash
brew install --cask slidetab/tap/slidetab
```

You can also download the notarized Universal DMG from [slidetab.app](https://slidetab.app). A [Raycast extension](raycast-extension/) is included in this repo for controlling SlideTab from Raycast.

Requires macOS 14 Sonoma or later.

Every install starts with a 30-day trial of SlideTab Pro. After day 30, SlideTab Free remains free forever for core switching and window cleanup. SlideTab Pro is a one-time $9 purchase for 1 Mac (regional pricing in EUR, JPY, CNY, TWD, KRW, and INR), with all future updates included. A $59 Team pack covers 10 Macs with one shareable key and a Stripe invoice.

## Uninstall

Drag `SlideTab.app` to the Trash, then delete the local license anchors (they survive uninstall so trials cannot be trivially reset, and contain no personal data):

```bash
rm -rf ~/Library/Application\ Support/com.slidetab.macos ~/Library/Caches/com.slidetab.macos
security delete-generic-password -s com.slidetab.macos.license-vault
```

---

## Build, test, and release

### Local build and tests

```bash
swift build
swift run slidetab-selftest "$PWD"
./scripts/build-app.sh --install && open /Applications/SlideTab.app
./scripts/build-app.sh --lab   # isolated lab build with its own bundle id and Keychain
```

### Licensing (SeatStamp)

Licensing, trial state, signed update manifests, and checkout logic live in the [SeatStamp](https://github.com/denissitnikov/seatstamp) Swift package and its Cloudflare Worker. SlideTab keeps only its configuration in `Sources/SlideTab/SwitcherSettings.swift` (`AppLicensing`) and a verbatim copy of the SeatStamp Worker in `workers/activate/`.

Release tooling wraps `license-tool` with SlideTab's scheme and key directory (`~/.slidetab-keys`):

```bash
scripts/license-tool.sh --sign-manifest website/version.json
scripts/license-tool.sh --verify-manifest website/version.json <updatePubB64> <version>
scripts/license-tool.sh --tag-for-key cs_live_...
scripts/revoke-key.sh cs_live_...
```

Never put emails in tags; tags are embedded in plaintext inside the license ticket.

### Developer ID signing and Apple notarization

```bash
./scripts/notarize.sh
```

This builds a notarized and stapled Universal `dist/SlideTab-<version>.dmg` (pinned by the Homebrew cask), a `dist/SlideTab.dmg` alias, and `dist/SlideTab-macOS.zip`, verifies the bundle with `spctl -a -vvv -t exec`, and signs `website/version.json` and `website/version2.json`. Copy the `dist/` files into `website/download/` and deploy with `npm run deploy:site`. Release binaries are git-ignored (`dist/` and `website/download/`).

### Cloudflare Workers

```bash
npm run test:workers     # site + activation Worker tests (Node 22.5+)
npm run dry-run:workers  # validate both wrangler configs
npm run deploy:site      # slidetab.app (website + aggregate edge counters)
npm run deploy:activate  # activate.slidetab.app (seat activation)
```

See [workers/README.md](workers/README.md) for Worker details.

---

## Repository layout

| Path | Contents |
| :--- | :--- |
| `Sources/SlideTab/` | macOS app runtime, HUD, event taps, and `AppLicensing` config |
| `Sources/SlideTabLogic/` | Foundation-only window labeling and agent hook logic |
| `Sources/SlideTabModel/` | Shared runtime state, models, and icon/window caches |
| `Sources/SlideTabSettings/` | SwiftUI Settings panes, interactive stages, and previews |
| `Sources/SlideTabSeasonalArt/` | Isolated procedural seasonal vector artwork |
| `Sources/CMultitouchSupport/` | C bridge for private MultitouchSupport framework |
| `Sources/slidetab-selftest/` | Release invariants, L10n checks, and unit tests |
| `workers/` | Cloudflare Workers (`site/` for `slidetab.app`, `activate/` for SeatStamp) |
| `website/` | `slidetab.app` pages, interactive simulator (`sim/`), demos, and signed update feeds |
| `assets/brand/` | GitHub README banners and social preview artwork |
| `scripts/` | Build, notarization, license, and setup scripts |
| `packaging/` | Apple Privacy Manifest, app icon assets, and Homebrew cask |
| `raycast-extension/` | Raycast extension for SlideTab |
| `docs/` | Brand guidelines and engineering notes |

---

## Security, privacy, and license

- Security reports: see [SECURITY.md](SECURITY.md)
- Privacy policy: see [PRIVACY.md](PRIVACY.md)
- License: proprietary commercial software. See [LICENSE](LICENSE).

Copyright © 2026 Denis Sitnikov. All rights reserved.
