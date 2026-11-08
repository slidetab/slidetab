<p align="center">
  <img src="https://slidetab.app/icon.png" width="88" height="88" alt="SlideTab app icon for macOS" />
</p>

<h1 align="center">SlideTab for macOS</h1>

<p align="center">
  <strong>Switch individual Mac windows and apps on your trackpad with Force Touch haptics.</strong><br/>
  1.3 MB native Swift · &lt;15 MB RAM · 0.0% idle CPU · Zero telemetry · macOS 14+ (Apple Silicon &amp; Intel)
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-14%2B-1d1d1f?style=flat-square&logo=apple&logoColor=white" alt="macOS 14+" />
  <img src="https://img.shields.io/badge/Swift-Native_%C2%B7_0_Dependencies-F05138?style=flat-square&logo=swift&logoColor=white" alt="Native Swift" />
  <img src="https://img.shields.io/badge/Privacy-Zero_Network_%C2%B7_Zero_Telemetry-10B981?style=flat-square" alt="Zero Telemetry" />
</p>

<p align="center">
  <a href="https://slidetab.app">Website</a> ·
  <a href="https://slidetab.app/feel">Interactive Trackpad Demo</a> ·
  <a href="https://slidetab.app/download/SlideTab.dmg">Download .dmg</a> ·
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

---

## What is SlideTab?

**SlideTab** is a native macOS trackpad window and application switcher built in Swift for MacBook trackpads and Apple Magic Trackpad. Instead of reaching for `⌘+Tab` (which only switches whole apps), hunting for `` ⌘+` `` to find another browser or editor window, or zooming out into Mission Control, your hand stays resting lightly on the glass trackpad.

---

## Features

### 1. Touch &amp; Lift (`0px` Window Ping-Pong)
You do not have to slide to switch back and forth. Rest 3 or 4 fingers lightly on the trackpad (~75 ms, no physical click required), and SlideTab opens with **your previous active window already selected** and gives a subtle Force Touch pulse. Lift your fingers right back up to switch between your two latest windows.

### 2. Summon With 3 or 4 Fingers, Glide With 1
Dragging four fingers sideways across glass gets tiring when 15 or 20 windows are open. Once the Switch Bar appears, **lift all but one finger** and scrub across your workspace with a single relaxed finger. Each window tile clicks under your fingertip with a Force Touch haptic tick, and touch re-anchoring keeps the selection steady as fingers lift or rejoin. Lift your last finger to land.

### 3. Close &amp; Quit in Place (`W` &amp; `Q`)
While one hand glides on the trackpad, tap plain **`W`** (close window) or **`Q`** (quit app) with your other hand. No `⌘` modifier keys, Dock right-clicks, or aiming for window close buttons:
- **Distinct haptic feedback:** `W` closes a single highlighted window with a light haptic step; `Q` gives a two-beat click and closes **every open window of that app** together.
- **Works across keyboard layouts:** Maps to the physical `W` and `Q` positions on QWERTY, AZERTY, QWERTZ, Colemak, and Dvorak, and closes frameless or custom-titlebar apps in the background.
- **Unsaved-work safe:** If a background window has unsaved changes, SlideTab detects the *"Save changes?"* sheet and brings that window to the front when you release so prompts are never hidden behind other windows.

### 4. Switch Individual Windows or Whole Apps
Choose the switching scope that fits your workflow:
- **All Windows:** Jump straight to a specific Chrome, Safari, Finder, Terminal, Cursor, or VS Code window alongside everything else on your Mac.
- **Active App Windows:** A trackpad replacement for `` ⌘+` ``, useful on German, Japanese, ISO, and compact 60% keyboards.
- **Applications Only:** Classic `⌘+Tab` app switching on the trackpad.
- **Ordered window bar:** Open windows appear first, while minimized and `⌘+H` hidden windows stay parked at the end of the bar and restore only when selected. On multi-monitor setups, raising one window on Display A leaves that app's other windows untouched on Display B.

### 5. Horizontal Icon Strip or Vertical Window List
Use the horizontal icon strip for compact `⌘+Tab`-style switching, or switch to the **Vertical List** when juggling multiple windows with long or similar titles. In vertical mode, SlideTab rotates its trackpad axis so **gliding down moves down the list `1:1`** with zero dead travel when reversing direction.

### 6. Preserves Native macOS Gestures (Including Three-Finger Drag)
- **Mission Control &amp; App Exposé stay intact:** Quick vertical flicks pass straight through to macOS Spaces and Mission Control.
- **2-Finger Top-Edge Mode:** If you use macOS Accessibility's *Three-Finger Drag* alongside 4-finger Spaces, enable **2-Finger Top-Edge Mode** to summon and scrub windows by resting two fingers along the top rim of the trackpad, leaving 2-finger scrolling, 3-finger dragging, and 4-finger gestures untouched.

### 7. Stays Out of the Way
- **Bypasses frozen background apps:** Unresponsive apps time out in under 60 ms so the Switch Bar never hangs.
- **No background scroll bleed:** Code editors, design canvases, and webpages stay still underneath the Switch Bar while you scrub, and Magic Mouse touch surfaces are ignored automatically.
- **Auto-pauses in games &amp; fullscreen VMs:** Pauses automatically in Steam games, fullscreen Metal games, and fullscreen virtual machines or remote desktops (Parallels, VMware, UTM, Screen Sharing, Parsec, Moonlight), with one-click per-app exclusions.

---

## Native Craft &amp; Privacy

- **Small footprint:** ~1.3 MB app binary, under 15 MB of RAM, and **0.0% CPU at idle** (1-finger cursor moves and 2-finger scrolls exit at the C callback level with zero allocations).
- **100% private &amp; offline:** Zero analytics SDKs, zero crash-reporting trackers, zero accounts, and offline cryptographic license verification (`Ed25519`). Your window titles and app usage never leave your Mac.
- **Accessible:** Full macOS `Reduce Motion` support and live **VoiceOver** announcements as you scrub.
- **Straightforward pricing:** Full **30-day free trial** with every feature unlocked, no account or card required. Optional **one-time lifetime license** covers up to 2 personal Macs with no subscription.

---

## Quick Answers (FAQ)

**Can SlideTab switch between two windows of the same app (like two Chrome or VS Code windows)?**  
Yes. In *All Windows* or *Active App Windows* mode, every open window gets its own slot and title in the Switch Bar, and raising one window does not pull other windows of that app onto your secondary monitor.

**Will it break Mission Control, Spaces, or macOS Three-Finger Drag?**  
No. Vertical trackpad gestures pass straight through to macOS Mission Control and App Exposé, macOS *Three-Finger Drag* is detected automatically, and *2-Finger Top-Edge Mode* lets you switch windows without using 3- or 4-finger gestures at all.

**Does it work with an external Apple Magic Trackpad and multi-monitor setups?**  
Yes. It works with built-in MacBook trackpads and external Apple Magic Trackpads (including when both are connected at once), and opens on whichever display currently holds your cursor.

**Does running a trackpad monitor drain MacBook battery?**  
No. SlideTab is written natively in Swift without Electron or background polling timers. Everyday 1-finger cursor movement and 2-finger scrolling exit immediately with `0.0%` idle CPU impact.

---

## Languages

Localized natively in **English**, **日本語**, **简体中文**, **繁體中文**, **Deutsch**, and **한국어**.
