---
title: Privacy policy
description: PitBoss analyses your Heat table in the browser. Crash reports are sent only if you opt in.
permalink: /privacy/
---

# Privacy policy

**Effective date: December 8, 2026**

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

The only thing PitBoss sends over the network is **crash reports**, and only if you opt in.

PitBoss asks once. Nothing is sent unless you say yes. You can change this in Options (**Send crash reports** is off until you say yes).

If you opt in, crash reports are kept for 90 days.

If you opt in, a crash or tracking problem sends **one note** to the developer's Google Apps Script web app. That note contains:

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

The error name can be a warning such as `attach_mismatch` (PitBoss's tracked cards did not match Board Game Arena's after loading the table), `duplicate_tab` (the same table is open in another tab of this browser) or `cross_device_hint` (the saved game looks like it changed in another tab, window or device). These warnings go out only if you opted in. Reports never include IP addresses.

To stop uploads, turn crash reports off in Options. Reports go only to the developer's Google Apps Script web app.

## What PitBoss does not do

- No accounts
- No ads
- No selling of data
- No analytics beyond the optional crash reports described above

## Contact

Privacy questions: [pitbosssupport@gmail.com](mailto:pitbosssupport@gmail.com)
