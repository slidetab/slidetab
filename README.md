<p align="center">
  <img src="https://slidetab.app/icon.png" width="88" height="88" alt="SlideTab app icon for macOS" />
</p>

<h1 align="center">SlideTab for macOS</h1>

<p align="center">
  <strong>Switch individual Mac windows and apps on your trackpad with Force Touch haptics.</strong><br/>
  Native Swift · Under 15 MB RAM · 0.0% idle CPU · No telemetry · macOS 14+ (Apple Silicon &amp; Intel)
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-14%2B-1d1d1f?style=flat-square&logo=apple&logoColor=white" alt="macOS 14+" />
  <img src="https://img.shields.io/badge/Swift-Native_%C2%B7_No_Third--Party_SDKs-F05138?style=flat-square&logo=swift&logoColor=white" alt="Native Swift, No Third-Party SDKs" />
  <img src="https://img.shields.io/badge/Privacy-No_Telemetry_%C2%B7_No_Screen_Recording-10B981?style=flat-square" alt="No Telemetry, No Screen Recording" />
</p>

<p align="center">
  <a href="https://slidetab.app">Website</a> ·
  <a href="https://slidetab.app/feel">Interactive Trackpad Demo</a> ·
  <a href="https://slidetab.app/download/SlideTab.dmg">Download .dmg</a> ·
  <a href="https://slidetab.app/privacy">Privacy Policy</a> ·
  <a href="https://github.com/slidetab/slidetab/issues">Feedback &amp; Issues</a>
</p>

---

<h3 align="center">Window Ping-Pong</h3>
<p align="center">
  Touch with 4 fingers and lift (<code>0px</code> slide) to bounce straight between your two most recent windows.
</p>
<p align="center">
  <img src="assets/demos/window-ping-pong.gif" width="760" alt="Window Ping-Pong: touch the trackpad with 4 fingers and lift with 0px slide to bounce straight between your two most recent windows" />
</p>

<br/>

<h3 align="center">One-Finger Glide</h3>
<p align="center">
  Summon with 4 fingers, drop 3, and glide or reverse across windows with one relaxed finger.
</p>
<p align="center">
  <img src="assets/demos/one-finger-glide.gif" width="760" alt="One-Finger Glide: summon with 4 fingers, drop 3, and glide or reverse across windows with one relaxed finger" />
</p>

<br/>

<h3 align="center">Close &amp; Quit in Place (<code>W</code> / <code>Q</code>)</h3>
<p align="center">
  Press <code>W</code> to close the highlighted window or <code>Q</code> to quit all windows of an app without leaving the bar.
</p>
<p align="center">
  <img src="assets/demos/in-bar-wq.gif" width="760" alt="Close and Quit in Place: press W to close the highlighted window or Q to quit all windows of an app without leaving the bar" />
</p>

<br/>

<h3 align="center">Vertical Window List</h3>
<p align="center">
  Switch to the vertical list layout to scan full window titles with a <code>1:1</code> downward finger glide and parked minimized windows.
</p>
<p align="center">
  <img src="assets/demos/vertical-list.gif" width="760" alt="Vertical Window List: scan full window titles with a 1:1 downward finger glide and parked minimized windows" />
</p>

---

## Install

### Homebrew
```bash
brew install --cask slidetab/tap/slidetab
```

### Direct Download
Download **[SlideTab.dmg](https://slidetab.app/download/SlideTab.dmg)** (Universal Binary for Apple Silicon &amp; Intel · macOS 14 Sonoma or later).

Includes a **30-day free trial** with every feature unlocked (no account or card required). Keep it forever with a **$9 one-time license** for up to 2 Macs, with no subscription.

---

## What is SlideTab?

**SlideTab** is a native macOS trackpad window and application switcher written in Swift for MacBook trackpads and Apple Magic Trackpad. Instead of lifting your left hand to `⌘+Tab` (which only switches whole apps), hunting for `` ⌘+` `` to find your other browser or editor window, or zooming out into Mission Control, your hand stays where it already is, resting lightly on the glass trackpad.

It is the kind of small utility you do not think you need until you use it for an afternoon, and then switching windows on another Mac suddenly feels slow.

---

## Under the Hood

### Three Switching Scopes (`All Windows` · `Current App` · `Apps Only`)
- **All Windows:** Jump straight to any open Chrome, Safari, Finder, Terminal, Cursor, or VS Code window across your Mac, switching between **Icons** (horizontal strip) or **List** (vertical window titles) anytime.
- **Current App:** A trackpad replacement for `` ⌘+` ``, especially welcome on German, Japanese, ISO, and compact 60% keyboards where the backtick key moves or requires layers.
- **Apps Only:** Classic `⌘+Tab` app switching right under your fingertips.
- **Tidy multi-monitor behavior:** Open windows appear first, while minimized and `⌘+H` hidden windows stay parked at the end of the bar and restore only when chosen. Raising one window on Display A leaves that app's other windows untouched on Display B.

### Keeps Native macOS Gestures &amp; Three-Finger Drag Intact
- **Mission Control &amp; App Exposé stay untouched:** Quick vertical flicks pass straight through to macOS Spaces and Mission Control.
- **2-Finger Top-Edge Mode:** If you use macOS Accessibility's *Three-Finger Drag* alongside 4-finger Spaces, enable **Top Edge (2 Fingers)** to summon and scrub windows along the top rim of the trackpad, leaving 2-finger scrolling, 3-finger dragging, and 4-finger Spaces completely free.

### Layout-Aware `W` / `Q` &amp; Unsaved-Work Safety
- **Works across keyboard layouts:** Recognizes `W` and `Q` automatically across QWERTY, AZERTY, QWERTZ, Colemak, and Dvorak, with distinct Force Touch haptics (`W` gives a light single-window step; `Q` gives a two-beat click and closes all windows of that app). While the Switch Bar is open, an event tap intercepts `W` / `Q` / `Esc`; the tap is disabled the rest of the time and keystrokes are never logged.
- **Never hides save prompts:** If a background window has unsaved changes when you press `W` or `Q`, SlideTab detects the *"Save changes?"* sheet and brings that window cleanly to the front when you release.

### Stays Out of Your Way
- **Bypasses unresponsive apps:** Caps Accessibility IPC timeouts (`60 to 160 ms` instead of macOS's default 6-second wait) so a beachballing background app never stalls the Switch Bar.
- **No background scroll bleed:** Code editors, design canvases, and webpages stay still underneath the Switch Bar while you scrub, and Magic Mouse touch surfaces are ignored automatically.
- **Auto-pauses in games &amp; fullscreen VMs:** Steps aside automatically in Steam games, fullscreen Metal games, and fullscreen virtual machines or remote desktops (Parallels, VMware, UTM, Screen Sharing, Parsec, Moonlight), with one-click per-app exclusions.
- **Native macOS accessibility:** Supports macOS `Reduce Motion` and announces highlighted apps and windows live via **VoiceOver** as you glide.

---

## Privacy &amp; Permissions

No telemetry, analytics, crash reports, third-party SDKs, accounts, or email collected by the app. Window titles, app names, touch data, and usage counts never leave your Mac. Requires only Accessibility permission, never Screen Recording. Fetches a signed weekly `version.json` from `slidetab.app` (version, trial/licensed state, and first-launch flag only; no cookies or device ID; turn off in menu bar › Check for Updates Weekly). Activate/Deactivate sends your Stripe-order key and an irreversible hardware hash once, then verifies offline forever.

---

## Quick Answers (FAQ)

**Does SlideTab connect to the internet?**  
Only in two narrow cases:  
1. **Weekly update check (can be turned off):** At most once every 7 days, SlideTab fetches a signed `version.json` from `slidetab.app` sending only your app version, whether the app is in trial or licensed, and a first-launch flag. No device ID, no account, and no cookies. Turn this off from the SlideTab menu bar menu › **Check for Updates Weekly** and SlideTab makes no background requests.  
2. **Clicking Activate or Deactivate:** Contacts `activate.slidetab.app` with your license key and an irreversible hardware hash to register or free one of your 2 Mac seats. Your license key is your Stripe order ID (so the developer can see the purchase record if you ask for help), and no email or name is stored on the activation server. After activation, the Ed25519-signed license ticket is verified completely offline on your Mac, forever.  

Window titles, app names, touch data, and usage counts never leave your Mac, and `slidetab.app` uses self-hosted fonts with no cookies or analytics. Full details at [slidetab.app/privacy](https://slidetab.app/privacy).

**What macOS permissions does SlideTab require?**  
Only **Accessibility** permission (used to read window titles and raise individual windows). SlideTab **never** requests **Screen Recording** permission, so macOS never shows the purple screen-capture indicator in your menu bar.

**Can SlideTab switch between two windows of the same app (like two Chrome or VS Code windows)?**  
Yes. In *All Windows* or *Current App* mode, every open window gets its own slot and title in the Switch Bar, and raising one window does not pull other windows of that app onto your secondary monitor.

**Will it break Mission Control, Spaces, or macOS Three-Finger Drag?**  
No. Vertical trackpad gestures pass straight through to macOS Mission Control and App Exposé, macOS *Three-Finger Drag* is detected automatically, and *2-Finger Top-Edge Mode* lets you switch windows without using 3- or 4-finger gestures at all.

**Does it work with an external Apple Magic Trackpad and multi-monitor setups?**  
Yes. It works with built-in MacBook trackpads and external Apple Magic Trackpads (including when both are connected at once), and opens on whichever display currently holds your cursor.

**Does running a trackpad monitor drain MacBook battery?**  
No. SlideTab is written natively in Swift without Electron or background polling loops. Everyday 1-finger cursor movement and 2-finger scrolling exit immediately at the C callback level with `0.0%` idle CPU impact.

---

## Uninstall

Drag `SlideTab.app` to the Trash. To also remove the local trial anchors (which deliberately survive uninstall so the 30-day trial cannot be trivially reset, and contain no personal data):

```bash
rm -rf ~/Library/Application\ Support/com.slidetab.macos ~/Library/Caches/com.slidetab.macos
security delete-generic-password -s com.slidetab.macos.vault
```

---

## Languages

Localized natively in **English**, **日本語**, **简体中文**, **繁體中文**, **Deutsch**, and **한국어**.
