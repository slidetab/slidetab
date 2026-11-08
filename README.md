<p align="center">
  <img src="https://slidetab.app/icon.png" width="96" height="96" alt="SlideTab app icon for macOS" />
</p>

<h1 align="center">SlideTab for macOS</h1>

<p align="center">
  <strong>Switch individual Mac windows and apps by touch — with real Force Touch haptics.</strong><br/>
  1.3 MB native Swift · &lt;15 MB RAM · 0% idle CPU · Zero telemetry · macOS 14+ (Apple Silicon &amp; Intel)
</p>

<p align="center">
  <a href="https://slidetab.app">Website</a> ·
  <a href="https://slidetab.app/feel">Interactive Trackpad Demo</a> ·
  <a href="https://slidetab.app/download/SlideTab.dmg">Download .dmg</a> ·
  <a href="https://github.com/slidetab/slidetab/issues">Feedback &amp; Issues</a>
</p>

<p align="center">
  <a href="https://slidetab.app/feel">
    <img src="https://slidetab.app/demo.svg" width="720" alt="SlideTab trackpad gesture workflow: rest fingers on trackpad, slide with Force Touch haptic ticks across open Mac windows, lift fingers to switch" />
  </a>
</p>

---

## What is SlideTab?

**SlideTab** is a native macOS trackpad window and application switcher built in Swift for MacBook trackpads and Apple Magic Trackpad. Instead of reaching for `⌘+Tab` (which only switches whole apps), hunting for `` ⌘+` `` to find your other browser or editor window, or zooming out into Mission Control, your hand simply stays where it already is — resting lightly on the glass trackpad.

It belongs to that quiet category of Mac utilities **you don't think you need until you try it for ten minutes** — and the next time you touch a Mac without it, switching windows suddenly feels strangely slow.

---

## Install

### Homebrew
```bash
brew install --cask slidetab/tap/slidetab
```

### Direct Download
Download **[SlideTab.dmg](https://slidetab.app/download/SlideTab.dmg)** (Universal Binary for Apple Silicon M1–M4 &amp; Intel · macOS 14 Sonoma or later).

---

## Why People Fall in Love With It

### 1. Light Touch &amp; Lift — Instant Ping-Pong Between Your Latest Two Windows
You don't even have to slide to switch back and forth. The moment you lightly rest 3 or 4 fingers on the trackpad (~75 ms — no physical click required), SlideTab opens with **your previous active window already pre-selected** and gives a subtle Force Touch pulse. Lift your fingers right back up and you've switched. Bouncing between your code editor and browser, or comparing two documents one-handed with coffee in the other, becomes effortless muscle memory.

### 2. Start With 3 or 4 Fingers, Glide With Just 1
Dragging four fingers sideways across glass feels stiff when you have 15 or 20 windows open. In SlideTab, once the Switch Bar appears, you can **lift all but one finger** and scrub across your entire workspace with a single relaxed index finger. Every window tile clicks under your fingertip with a crisp Force Touch haptic detent, and smart touch re-anchoring ensures your selection **never jumps** as fingers lift or rejoin. Lift your last finger to land.

### 3. Clean Up 10 Cluttered Windows in Two Seconds (`W` &amp; `Q`)
While your right hand glides across the Switch Bar on the trackpad, tap plain **`W`** (close window) or **`Q`** (quit app) with your left hand — no `⌘` modifier gymnastics, no right-clicking Dock icons one by one, and no aiming for tiny red traffic-light buttons:
- **Distinct tactile feel:** `W` floats a single window upward like weightless glass with a light haptic step; `Q` delivers a grounded two-beat power-down click and closes **every open window of that app** together.
- **Works on every keyboard layout:** Automatically maps to the physical `W` and `Q` letters on QWERTY, AZERTY, QWERTZ, Colemak, and Dvorak, and even closes frameless or custom-titlebar apps cleanly in the background.
- **Unsaved-work safe:** If a background window has unsaved changes, SlideTab detects the *"Save changes?"* dialog and brings it cleanly to the front when you release, so important prompts are never stranded behind other windows.

### 4. Switch Every Individual Window — Not Just Whole Apps
Choose the switching scope that matches how you work:
- **All Windows:** Jump straight to a specific Chrome, Safari, Finder, Terminal, Cursor, or VS Code window alongside everything else on your Mac.
- **Active App Windows:** A trackpad-native replacement for `` ⌘+` `` — especially welcome on German, Japanese, ISO, and compact 60% keyboards.
- **Applications Only:** Classic `⌘+Tab` behavior, right under your fingertips.
- **Tidy by design:** Active open windows always appear first, while minimized and `⌘+H` hidden windows stay neatly parked at the tail end of the bar (and restore automatically only when you choose them). On multi-monitor setups, raising one window on Display A never drags that app's other windows over your reference screen on Display B.

### 5. Horizontal Icons or Vertical Window-Title List
Prefer a compact `⌘+Tab`-style icon strip? Glide left and right. Juggling a dozen similarly named browser windows, spreadsheets, or long titles? Switch to the **Vertical List** to read full window titles — and SlideTab automatically rotates its trackpad axis to match your eyes, so **sliding your fingers down moves down the list 1:1** with zero dead travel when reversing direction.

### 6. Keeps Every Native macOS Gesture Intact (Including Three-Finger Drag)
SlideTab is engineered to coexist peacefully with macOS:
- **Mission Control &amp; App Exposé stay untouched:** Quick vertical flicks still go straight to macOS Spaces and Mission Control.
- **2-Finger Top-Edge Mode:** Love macOS Accessibility's *Three-Finger Drag* **and** 4-finger Spaces? Enable **2-Finger Top-Edge Mode** to summon and scrub windows by resting two fingers along the very top rim of your trackpad (a zone you never scroll in), leaving 2-finger scrolling, 3-finger dragging, and 4-finger gestures 100% free.

### 7. Invisible When You Aren't Using It
- **Immune to frozen background apps:** If a heavy app in the background is beachballing, SlideTab bypasses it in under 60 ms so the Switch Bar never stutters or hangs.
- **Zero background scroll bleed:** Code editors, Figma canvases, and long webpages stay completely still underneath the Switch Bar while you scrub, and Magic Mouse touch surfaces are ignored automatically so resting your hand on a mouse never triggers it.
- **Auto-pauses in games &amp; fullscreen VMs:** Automatically steps out of the way in Steam games, fullscreen Metal games, and fullscreen virtual machines or remote desktops (Parallels, VMware, UTM, Screen Sharing, Parsec, Moonlight), plus one-click per-app exclusions for creative tools.

---

## Native Craft &amp; Privacy

- **Tiny footprint:** ~1.3 MB app binary, under 15 MB of RAM, and **0.0% CPU at idle** (everyday 1-finger cursor moves and 2-finger scrolls exit in nanoseconds with zero memory allocations).
- **100% private &amp; offline:** Zero analytics SDKs, zero crash-reporting trackers, zero user accounts, and offline cryptographic license verification (`Ed25519`). Your window titles and app usage never leave your Mac.
- **Accessible:** Full macOS `Reduce Motion` support and live **VoiceOver** app announcements as you scrub.
- **Simple, honest pricing:** Full **30-day free trial** with every feature unlocked — no account or card required. Keep it forever with a **one-time lifetime license** across up to 2 personal Macs (no subscription).

---

## Quick Answers (FAQ)

**Can SlideTab switch between two windows of the same app (like two Chrome or VS Code windows)?**  
Yes. In *All Windows* or *Active App Windows* mode, every open window gets its own slot and clean title in the Switch Bar, and raising one window won't pull other windows of that app in front of your secondary monitor.

**Will it break Mission Control, Spaces, or macOS Three-Finger Drag?**  
No. Vertical trackpad gestures pass straight through to macOS Mission Control and App Exposé, macOS *Three-Finger Drag* is detected automatically, and *2-Finger Top-Edge Mode* lets you switch windows without touching 3- or 4-finger gestures at all.

**Does it work with an external Apple Magic Trackpad and multi-monitor setups?**  
Yes — it works seamlessly with built-in MacBook trackpads, external Apple Magic Trackpads (even when both are connected at once), and opens on whichever display currently holds your cursor.

**Does running a trackpad monitor drain MacBook battery?**  
No. SlideTab is written natively in Swift on top of macOS frameworks without Electron or background polling loops. When you move your cursor with 1 finger or scroll with 2 fingers, SlideTab exits immediately at the C callback level with `0.0%` idle CPU impact.

---

## Languages

Localized natively in **English**, **日本語**, **简体中文**, **繁體中文**, **Deutsch**, and **한국어**.
