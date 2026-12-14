---
title: Privacy policy
description: PitBoss analyses your Heat table in the browser. Crash reports are on by default. You can turn them off in Options.
permalink: /privacy/
---

# Privacy policy

**Effective date: December 13, 2026**

PitBoss is an unofficial Chrome extension for *Heat: Pedal to the Metal* on Board Game Arena. This page describes what it stores on your computer and what it may send over the network.

## Analysis stays in your browser

The game is analysed only in your browser, using data Board Game Arena already sends for your table. The AI and lookahead run locally. No game state is uploaded to a PitBoss or HeatAI server for analysis. See [How AI works]({{ '/how-ai-works/' | relative_url }}).

## Stored locally

PitBoss stores the following in extension storage:

- Settings
- Card tracking per table
- Garage modules seen per table
- Your crash-report answer
- Debug logs, only if Debug Logs is on (last 15 races)
- A short list of recent tracking events for each table, such as page loads, tab visibility, online/offline and sync checks (up to 80 events, at most 8 KB). This list is kept even if crash reports are off
- Your tester nickname, only if you set one (Options → Advanced)

**Purge Logs** (in Options → Storage & Data) or uninstalling the extension removes this stored data. The tracking-event list for a table is also removed when that table's saved game state is cleared.

## Sent over the network

The only thing PitBoss sends over the network is **crash reports**.

Crash reports are on by default, including for anyone who turned them off in an earlier version. You can turn them off at any time with the "Send crash reports" switch in Options, and they then stay off. When reports are on, one JSON note goes to the developer's Google Apps Script web app: the error message, PitBoss version, BGA table number, recent PitBoss log lines (player names removed), how the page attached to the table, a short list of recent tracking events, what a lost-sync warning said, and a snapshot of the card IDs and types in your own hand, discard, play area and engine, the draw pile's size and known card types, move numbers, the last 40 game events PitBoss handled (move numbers and card IDs only), which card IDs differ between PitBoss and the board, and, for a crash, the code location of the error. For opponents it carries card counts only, never their cards. It never carries player names, usernames or chat. Reports never include IP addresses. Reports are kept for 90 days. Before PitBoss is released publicly, reports will be switched to opt-in: off unless you say yes.

When reports are on, that note also includes:

- When you press Reset or Reload on a lost-sync warning, the card counts at that moment
- A random install ID made on your device, so reports from different devices can be told apart. It is stored only on your device, never synced, and deleted when you turn reports off
- The consent version
- Your browser and operating system name (for example "Chrome 131", "macOS")
- The version of the bundled AI model
- Repeated problems, counted rather than sent one by one
- Type (`crash` or `warning`)
- Error name (up to 80 characters)
- Error message (up to 500 characters)
- PitBoss version
- Build code
- BGA table number
- Up to 20 recent PitBoss log lines (each up to 180 characters, with player names removed and game data replaced by a placeholder)
- How this page attached to the table: whether the table was started fresh, restored from a save, or rebuilt, the saved and live move numbers and the gap between them, the restore-check result, and the result of a check that compares PitBoss's card counts with Board Game Arena's (numbers and short labels only)
- The recent tracking events for that table described above (up to 80 events, at most 8 KB; numbers and short labels only, no player names, card lists or game state)
- Your tester nickname, only if you set one in Options → Advanced. It is optional, up to 24 characters, and stored on this device only

The error name can be a warning such as `attach_mismatch` (PitBoss's tracked cards did not match Board Game Arena's after loading the table), `duplicate_tab` (the same table is open in another tab of this browser) or `cross_device_hint` (the saved game looks like it changed in another tab, window or device). These warnings go out when reports are on. Reports never include IP addresses.

Reports go only to the developer's Google Apps Script web app.

## What PitBoss does not do

- No accounts
- No ads
- No selling of data
- No analytics beyond the crash reports described above

## Contact

Privacy questions: [pitbosssupport@gmail.com](mailto:pitbosssupport@gmail.com)
