<p align="center">
  <img src="assets/icon.png" width="96" height="96" alt="SlideTab app icon" />
</p>

<h1 align="center">SlideTab</h1>

<p align="center">
  <strong>Switch Mac windows from your trackpad, with Force Touch haptics.</strong><br/>
  Rest four fingers, slide to the window you want, lift. Your hands never leave the trackpad.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-14%2B-1d1d1f?style=flat-square&logo=apple&logoColor=white" alt="macOS 14 or later" />
  <img src="https://img.shields.io/badge/Universal-Apple_Silicon_%C2%B7_Intel-1d1d1f?style=flat-square" alt="Universal: Apple Silicon and Intel" />
  <img src="https://img.shields.io/badge/Price-Free_%C2%B7_%2419_Pro-F05138?style=flat-square" alt="14-day Pro trial, free forever, or $19 Pro once (2 Macs)" />
  <img src="https://img.shields.io/badge/Privacy-No_Telemetry-10B981?style=flat-square" alt="No telemetry" />
</p>

<p align="center">
  <a href="https://slidetab.app/download/SlideTab.dmg"><strong>Download</strong></a> ·
  <a href="#install">Homebrew</a> ·
  <a href="https://slidetab.app">Website</a> ·
  <a href="https://slidetab.app">Try it in your browser</a> ·
  <a href="https://github.com/slidetab/slidetab/issues">Feedback</a>
</p>

<p align="center">
  <img src="assets/demos/window-ping-pong.gif" width="760" alt="Window Ping-Pong: a four-finger tap bounces between the two most recent windows" />
</p>

## Install

**Homebrew**

```bash
brew install --cask slidetab/tap/slidetab
```

**Direct download:** [SlideTab.dmg](https://slidetab.app/download/SlideTab.dmg). Universal binary for Apple Silicon and Intel, macOS 14 Sonoma or later.

Every install starts with a **14-day free trial of SlideTab Pro** (no account, no card), then drops cleanly to **SlideTab Free forever**. Window switching never locks. **SlideTab Pro** is **$19 once** (2 Macs, all future updates included, no subscription; `$99` Team pack for 10 Macs; local pricing in EUR, JPY, CNY, TWD, KRW and INR on the website).

## What it does

`⌘ Tab` switches apps, not windows. If you have three Chrome windows or two VS Code projects open, you're left with `` ⌘ ` ``, Mission Control, or the mouse. SlideTab puts every window in a bar you drive with your fingers. The trackpad clicks under you as you pass each one.

### Window Ping-Pong

Tap with four fingers and lift without sliding to jump straight back to your previous window. Tap again to come back.

### One-Finger Glide

Summon the bar with four fingers, lift three, and steer with the one that's left. Slide back the other way to reverse.

<p align="center">
  <img src="assets/demos/one-finger-glide.gif" width="760" alt="One-Finger Glide: summon with four fingers, lift three, and glide across windows with one" />
</p>

### Close and quit in place

While the bar is open, press `W` to close the highlighted window or `Q` to quit that app. Tidy up without switching to anything. If a window has unsaved changes, SlideTab brings its save prompt to the front instead of hiding it.

<p align="center">
  <img src="assets/demos/close-and-quit.gif" width="760" alt="Press W to close the highlighted window or Q to quit its app without leaving the bar" />
</p>

### Vertical list

Prefer reading titles to recognizing icons? Switch to the list layout and glide down through full window titles.

<p align="center">
  <img src="assets/demos/vertical-list.gif" width="760" alt="Vertical list: glide down through full window titles" />
</p>

### And the rest

- **Three scopes and instant filter:** every window on your Mac, only the current app's windows (a trackpad `` ⌘ ` ``), or apps only (classic `⌘ Tab`). Press `F`, `/`, or `⌘F` in the bar to filter open windows and browser tabs by title, app, git branch, or `:port`.
- **Carry & Drop with Park:** hold 3+ fingers mid-drag (or tap `Space`) to drag files across windows and Spaces, or drop onto `Park` to batch items in a floating Carry Pill.
- **Resting-Thumb Clutch and Mouse Scroll Switch:** park your thumb on the bottom edge and glide 2 fingers left or right to split a window 50/50, or up to expand to 100%. On desktop or closed-lid Macs, hold a modifier and scroll (`⌥ + Scroll`) to drive the Switch Bar.
- **Demo Shield:** press `B` in the Switch Bar (or turn it on automatically during calls) to hide personal messengers from the bar and your screen while presenting.
- **Live Cockpit for coding agents:** optional local hooks for Claude Code, Codex, Gemini CLI, Cursor, and Antigravity show `Working`, `Needs You`, `Done`, and `Failed` badges with branch and `:port` tags over local `DistributedNotificationCenter`.
- **Plays well with macOS:** Mission Control, App Exposé and Spaces gestures pass straight through. Using Three-Finger Drag? The two-finger top-edge mode leaves every other gesture free.
- **Multi-monitor aware:** raising a window on one display leaves the app's other windows where they are. Minimized and hidden windows wait at the end of the bar.
- **Doesn't freeze with your apps:** a beachballing app can't stall the bar, because SlideTab stops waiting on it after a fraction of a second.
- **Stays out of games:** pauses itself in fullscreen games, VMs and remote desktops, with per-app exclusions.
- **Light:** native Swift, no Electron, 0.0% CPU at rest. Works with built-in trackpads and the Magic Trackpad.
- **Accessible:** respects Reduce Motion and reads the highlighted window aloud in VoiceOver.
- **Six languages:** English, 日本語, 简体中文, 繁體中文, Deutsch, 한국어.

## Privacy

SlideTab asks for **Accessibility** permission only, never Screen Recording. It has no telemetry, analytics, crash reporting or third-party SDKs. Window titles, app names and touch data never leave your Mac.

It goes online in two cases:

1. **Weekly update check.** At most once every 7 days it fetches a signed `version2.json` from `slidetab.app`, sending only the app version. You can turn this off in the menu bar menu (**Check for Updates Weekly**).
2. **License activation.** When you buy, activate or deactivate, it sends your license key and a one-way hardware hash to `activate.slidetab.app`. After that, the license is verified offline.

The licensing code is open source, so you don't have to take this on trust: it's [SeatStamp](https://github.com/denissitnikov/seatstamp).

The full policy, including the website's cookie-free aggregate counters, is at [slidetab.app/privacy](https://slidetab.app/privacy).

## Uninstall

Drag SlideTab to the Trash, or run `brew uninstall --cask slidetab`.

To keep the trial from resetting, a plain uninstall leaves three small files behind. None of them contain personal data. `brew uninstall --zap --cask slidetab` removes the Application Support and Caches folders; to delete the Keychain item as well (or remove all three manually), run:

```bash
rm -rf ~/Library/Application\ Support/com.slidetab.macos ~/Library/Caches/com.slidetab.macos
security delete-generic-password -s com.slidetab.macos.license-vault
```

## Feedback and support

- Bugs and ideas: [open an issue](https://github.com/slidetab/slidetab/issues/new/choose).
- License or purchase questions: [denis@slidetab.app](mailto:denis@slidetab.app).

SlideTab is a paid app. Its source code isn't published here. This repository holds the release notes and the issue tracker.

The animated background on slidetab.app is [sphere-gl](https://github.com/denissitnikov/sphere-gl), which is open source too.
