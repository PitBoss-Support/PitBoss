---
title: Settings
description: PitBoss Options — appearance, behaviour, storage, and help. Changes apply immediately.
permalink: /settings/
---

# Settings

Settings live on the Options page (the toolbar popup's Settings link, or Settings on the panel header). Changes apply immediately. There is no in-panel settings screen.

<div class="toc">
<p>On this page</p>
<ul>
  <li><a href="#appearance">Appearance</a></li>
  <li><a href="#behaviour">Behaviour</a></li>
  <li><a href="#storage-data">Storage &amp; Data</a></li>
  <li><a href="#help">Help</a></li>
</ul>
</div>

## Appearance {#appearance}

- **Theme:** Midnight Grid (default), Pit Lane Daylight, or Neon Overdrive
- **Text size:** S, M (default), L, or XL
- **Density:** Comfortable (default) or Compact
- **Panel background:** 100% (default), 90%, 80%, or 70% — only the background fades
- **Layout:** Standard (default) or Compact Density
- **Default HUD size:** 320×480, with width growing for larger text

## Behaviour {#behaviour}

- **HUD Sections** — show, hide, and reorder every panel section. Hand and Corner Advisor are off unless you turn them on
- **Board landing spot marks** — on
- **Opponent landing lines** — Ahead
- **Landing lines for humans** — on
- **Lookahead search (slower)** — a deeper in-browser search after the AI's pick. It shows its own pick when they disagree. On in the current friends-beta build; turn it off here if you do not want it. It runs on your device. See [How AI works]({{ '/how-ai-works/' | relative_url }})
- **Send crash reports** — on by default, including for anyone who turned them off in an earlier version. Turn this off to stop uploads; they then stay off. Reports go only to the developer's Google Apps Script web app; the endpoint is not user-editable
- **Debug Logs** — off. When on, logs to the developer console and keeps the last 15 races locally
- **Auto-show HUD on Game Start** — saved, but not used yet

## Storage & Data {#storage-data}

Shows storage use.

**Purge Logs** deletes saved states and logs older than 1, 3, 7, 14, or 30 days, or all of them.

Uninstalling the extension also removes stored data. An update that keeps the same extension ID keeps settings; a different ID, including a sideload, does not. See the [privacy policy]({{ '/privacy/' | relative_url }}).

## Help {#help}

- **Copy Diagnostic Dump** — for bug reports
- **Help & About**
