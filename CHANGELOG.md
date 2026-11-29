# Changelog

## [1.9.3] - 2026-11-28

2-Mac SlideTab Pro license, 14-day Pro trial, updated regional & Team Pack pricing, and 1-click in-app updates

- 2 Macs per SlideTab Pro license: personal lifetime licenses now activate on up to 2 Macs ($19 · 19 € · ¥2,480 · ¥88 · NT$590 · ₩24,000 · ₹999 once, all future updates included)
- 14-day SlideTab Pro trial & SlideTab Free forever: every install starts with 14 days of full Pro and steps down cleanly to SlideTab Free on day 15
- Team Pack ($99, 10 Macs): one shareable license key with company name, Tax ID, and an automatic Stripe invoice

## [1.9.2] - 2026-11-28

1-click in-app updates, 10x faster 120Hz Vertical List scrubbing, instant 300-tab / filter, and cross-Space fixes

- 1-click Update & Relaunch: check What's New in-app and install Ed25519 + Developer ID verified updates in one click
- Locked 120Hz Vertical List & / Filter: 10x faster list scrubbing, 120x faster 300-tab search, and faster 1st summon
- Cross-Space & browser efficiency: instant visited-Space window lookup and zero passive Chromium accessibility wakeups

## [1.9.1] - 2026-11-27

Draggable Carry Pill, Cmd+V paste in Switch Bar filter, parked image clipboard & web drag fixes, and Magic Trackpad reconnect stability

- Draggable Carry Pill: grab the leading grip handle (or Cmd-drag / Option-drag anywhere on the pill) to move the floating Park shelf across the screen or onto another display while keeping one-gesture item drag-out intact
- Switch Bar Filter Cmd+V paste: paste copied window titles, CJK text, emoji, URLs, ticket IDs, or :port numbers into F / / (Cmd+F) filter mode across all keyboard layouts without blocking on Universal Clipboard
- Parked images & Safari/web image drags: copying a parked screenshot or image onto the clipboard keeps working after closing the Carry Pill, web <img> drags park as images instead of bare links, and async drops into Slack, Chrome, and Notes never race temp-file cleanup
- Magic Trackpad Bluetooth hotplug: reconnecting or toggling power on an external Magic Trackpad in clamshell or dual-trackpad setups reconciles immediately after top-edge scrolling

## [1.9] - 2026-11-25

Crystal Spectrum Glide icon, modular SwiftPM targets, unified event-tap management, and Resting-Thumb Clutch 100% expand

- Crystal Spectrum Glide icon: new app icon and menu bar icon across the bundle, Settings, and website
- Resting-Thumb Clutch Split: park your thumb on the bottom edge and glide 2 fingers Up to expand the current window to 100% of the screen, while Left/Right splits to 50% (or remaining space) and a 2nd same-side bounce restores your floating window
- Modular target architecture: isolated SlideTabModel and SlideTabSeasonalArt targets, unified ManagedEventTap lifecycle across all input monitors, and split core runtime and HUD modules for faster incremental builds
- Licensing: new personal SlideTab Pro licenses activate on 1 Mac (the $59 Team pack stays at 10 Macs)

## [1.8] - 2026-11-24

SlideTab Free forever + flat $9 SlideTab Pro, Carry & Drop with Park, and instant `F` / `/` (`⌘F`) Switch Bar filtering

- SlideTab is now free forever; Pro is one $9 purchase: every install starts with a 30-day trial of full SlideTab Pro, then drops cleanly to SlideTab Free on day 31. Nothing locks and window switching never stops working. Existing paid licenses are SlideTab Pro forever with no action needed
- Flat lifetime pricing: SlideTab Pro is one purchase ($9 · 9 € · ¥1,480 · ¥58 · NT$288 · ₩12,000 · ₹499 by region) for 2 Macs with all future updates included, never on sale and never cheaper ($59 Team pack for 10 Macs; free licenses by email for students and open-source maintainers)
- SlideTab Free, forever: every trigger (top-edge scrub, Hold & Slide, Instant Slide, Resting-Thumb Clutch, Mouse Scroll Switch, clamshell mode), 1-tap ping-pong, cross-Space switching, smart window labels with branch/port tags, audio and unread badges, all skins and appearance options, W/Q/force-quit/D/H/⌘Z window cleanup, Try Keys Live, all 6 languages, Coding hook install, and a passive Needs You dot on waiting agents
- Calm Free-tier Settings & HUD cues: Pro controls stay visible in Settings with your saved values intact, inline `PRO` badge tooltips, live `Try` stage demos, and a quiet `SlideTab Free · Pro` titlebar shortcut to `About`; pressing a Pro key in the Switch Bar shows a small lock in the key legend and a one-line inline hint at most once per key per day
- Carry & Drop: hold 3+ fingers for 100 ms mid-drag (or tap/hold Space, optional Tab / Off in Settings › Windows, with full key-release draining so Space never triggers Finder Quick Look on release) to summon a non-activating Carry Bar or auto-promoted vertical Carry List, then hold `1.05 s` on a target icon to raise only that window under your cursor and drop in one continuous motion
- Inline Park & Multi-Item Carry Pill: drop directly onto the trailing `Park` icon (or hold `1.05 s` so only floating Park with its running golden circle and the previous window stay shown) to batch 1 or more files, links, images, or snippets in an always-above golden-rimmed Carry Pill across Spaces (`1` item shows its name; `2+` items show `N items`) and continue dropping more items straight into it; drag detection reads only `NSPasteboard(name: .drag).changeCount` (`0.0%` idle CPU, zero pasteboard content reads before an explicit drop)
- Instant `F`, `/` & `⌘F` filter across windows & open tabs: press `F`, `/` or `⌘F` in the Switch Bar to filter open apps, windows, and browser/terminal/Finder tabs by title, URL, app, branch, or `:port` (`⌘A` select-all, `⌘C`/`⌘X` copy/cut, layout-safe keyboard translation, `Return` or trackpad lift to jump directly to the window or tab, and two-stage `Esc`)
- Settings & live stage previews: configure Carry & Drop and preview both `~1 s` hold-to-raise and cross-Space golden `Park` batching in `Settings › Windows`, and preview `F` / `/` / `⌘F` filtering across Icons and List styles in `Settings › Keys`
- List & Fan audio and unread badges: Vertical List rows and Curved Fan items mark tabs playing audio with a speaker glyph (ignoring muted tabs and stripping browser `Audio playing` suffixes) and show the app's Dock unread count, while Horizontal Icons stays unchanged
- `⌘Tab`-sharp Retina icons, faster switching & lower idle memory: app and window icons cache across ceiling Retina buckets up to `128 pt` across Horizontal Icons, Curved Fan, Vertical List, and Peek, the Switch Bar closes immediately on release while window activation finishes off the main thread with generation fencing, and hidden dissolve, sandbox, Carry & Drop, and Settings windows release their backing stores after idle grace periods

## [1.7] - 2026-11-21

Demo Shield keeps personal messengers off the Switch Bar and your screen while you present

- Demo Shield: press B in the Switch Bar, or use the menu bar or Settings, to take personal messengers (Messages, Telegram, WhatsApp, LINE, KakaoTalk, WeChat, Discord, Signal) off the bar and hide their windows; edit the list in Settings › Switching
- Optionally turns itself on when a call starts and off when it ends, using only whether the microphone is in use and a meeting app is open; SlideTab never records or reads audio
- The Switch Bar asks macOS to stay out of screen shares and recordings while Demo Shield is on, or on its own with a Settings switch (some capture apps may still show it)
- After the first week of the trial, Settings › About shows a short check-in with your switches and agent jumps so far; close it and it stays gone
- In the last 3 days of the trial and after it ends, About sums up your window switches, agent jumps and quick closes, counted only on your Mac
- Students and open-source maintainers can email for a free license (Settings › About)

## [1.6] - 2026-11-21

Mouse Scroll Switch, Resting-Thumb Clutch & six-tab Settings with live key practice

- Opt-in Mouse Scroll Switch (⌥ + Scroll by default, or ⌃ / ⌘ / ⇧): hold a modifier and scroll to summon and step the Switch Bar on desktop and closed-lid Macs with 0.0% idle CPU
- Opt-in Resting-Thumb Clutch (ThumbSense preset): park your thumb on the bottom edge and slide 2 fingers horizontally above, while 1-finger pointing and 2-finger vertical scrolling stay untouched
- Live bottom thumb-zone preview on the Settings trackpad stage and active clamshell status in the menu bar
- Six-tab Settings (Switching, Gestures, Keys, Windows, Coding, and About) with every option in one place, a fit-to-tab window anchored at the top edge, and a compact App card in About for Launch at Login and update checks
- Slow, continuous previews on Keys, Windows, and Coding in your own bar style and hand choice, plus `Try Keys Live` to practice shortcuts in a fake-app Switch Bar without touching open apps
- `D` and `H` slide minimized or hidden windows to the parked tail of the Switch Bar while pinned tiles stay in place

## [1.5] - 2026-11-18

Live Cockpit 2.0: parallel agent chats, a Failed mark & worktree badges

- Parallel agent chats each get their own mark, and switching to one opens that exact Antigravity chat or tmux pane
- A red Failed mark when a turn ends on an error or a quota limit, and after a 1-tap to a waiting agent the next 1-tap brings you back
- Branch and port tags like feat/auth · :3001 tell parallel terminals apart, and an opt-in one-line preview shows what each agent is doing

## [1.4] - 2026-11-18

Press a tile for its windows and tabs, Window Peek & guided Accessibility setup

- Press the trackpad on a tile to fan out its 3 latest windows or tabs (a dropdown in List layout), or hold Space to peek at a window without switching
- Tabs in Safari, Chrome, Brave, Arc, Edge, Opera & Vivaldi show up in the Fan: switch to one or close it with W, with no Automation or Screen Recording prompt
- An Accessibility setup helper that sits next to System Settings, one running copy at a time, W/Q on any keyboard layout, and fewer clashes with macOS swipes

## [1.3] - 2026-11-15

Live Cockpit for multi-agent coding, smart window labels & Jump-to-Download

- Live Cockpit (`Settings › Coding`): one-click local hooks for Claude Code, Codex, Gemini CLI, Cursor & Antigravity with `Working · Needs You · Done` badges and 1-tap jump to waiting agents
- Smart window labels (`claude · repo`, `PR #5 · app`, clean sibling tags) and Jump-to-Download (`~/Downloads` FSEvents reveal in Finder)
- Calmer hardware preview, cleaner 3-day trial reminder, `S` / `⌘,` Settings shortcut from the Switch Bar, and tax-inclusive JPY (¥1,480) & EUR (9 €) Stripe checkout links

## [1.2] - 2026-11-15

Apple Liquid Glass Switch Bar, cross-Space window switching & faster summons

- macOS Liquid Glass Switch Bar skin with unified Light & Dark Glass styles
- Reach, title, and raise sibling windows across Spaces with accurate 1-tap ping-pong
- Prompt-aware W/Q close & quit, faster window summons, and quiet end-of-trial reminders

