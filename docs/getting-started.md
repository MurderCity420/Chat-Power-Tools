# Getting Started

[← Back to README](../README.md)

Once installed, Chat Power Tools adds a few controls to the Chat Site's top bar. The main one is the **🛡️ shield**.

| The shield opens the Power Tools panel |
|:---:|
| ![Shield icon and panel](../screenshots/shield-icon.png) |
| ![The open panel](../screenshots/panel-overview.png) |

Click it to open (or close) the **Power Tools** panel.

---

## The other top-bar controls

| Control | What it does |
|---|---|
| **Cam layout dropdown** | Picks the live [floating cam dock](features.md#floating-cam-docks) layout |
| **🚫 Stop** | Pauses all automations until you click it again or reload |
| **Translate** | [Write in another language](features.md#user-interface) |
| **⤢** | Opens the [pop-out cam window](features.md#pop-out-cam-window) (when ticked) |
| **💬** | Opens [Multi-IM](features.md#multi-im) (when ticked) |

| Multi-IM, pop-out cam window, cam layout, Stop and Translate |
|:---:|
| ![Multi-IM, pop-out cam window, cam layout, Stop and Translate](../screenshots/top-controls.png) |

These appear once the matching feature is on.

---

## The panel and its tabs

Click a tab to switch to it; tabs refresh every time you open them. The **📖** icon on a tab opens its page here.

Left to right, the tabs are: **Alerts, Users, Automations, Fun, Settings, Data**. **Users** holds **Management, Favorites, Blocks** and **Viewers** as sub-tabs. **Settings** holds **Filters, Features, Interface, Cams** and **Advanced**. **Data** holds **Info, Log, Scans, Import / Export, Cloud Backup** and **Firebase**.
| Tab | Purpose |
|---|---|
| **Alerts** | Get pinged when your name/keywords appear — [docs](alerts.md) |
| **Users** | Everyone you manage in one table, plus Favorites, Blocks and Viewers — [docs](users.md) |
| **Automations** | Auto rate-back, booms, replies, tip replies — [docs](automations.md) |
| **Fun** | Room games and recent winners — [docs](games.md) |
| **Settings → Filters** | Redact or hide words — [docs](keywords.md) |
| **Settings → Features** | Translation, conversions, fan mail, bulk mail… — [docs](features.md) |
| **Settings → Interface** | Emoji picker, dark mode, scroll lock, user and viewer lists, how ignored people are hidden — [docs](features.md#user-interface) |
| **Settings → Cams** | Your webcam, cam docks, pop-outs — [docs](features.md#cams-tab) |
| **Settings → Advanced** | Ticker filters, chat tweaks, re-cam and reconnect, blocking — [docs](advanced.md) |
| **Data** | Backup, restore, scans & Firebase sync — [docs](data.md) |
| **Data → Log** | What the tool did — [docs](logs-and-sync.md) |
| **Users → Viewers** | Who watched your cam — [docs](logs-and-sync.md#the-viewers-log) |

| The panel tab bar |
|:---:|
| ![Panel tabs](../screenshots/panel-tabs.png) |

---

## Closing the panel

- Click the shield again, **or**
- Click anywhere outside the panel, **or**
- Press **Esc**.

---

## Settings are saved automatically

Every toggle and list is stored locally by Tampermonkey the moment you change it — there's no "Save" button. Your settings persist across reloads.

> Want the same settings on another computer or browser? See **[Syncing your settings](syncing-settings.md)** — back them up to OneDrive or Google Drive.

> **Multiple accounts, one browser?** Tampermonkey storage is shared across every Chat Site account you use in the same browser. Block-related auto-actions are **account-scoped** so one account won't act on another's lists, but favorites/keywords/etc. are shared. See [Ignored & Blocks](ignore-and-blocks.md) for details.

---

**Next:** pick a tab from the table above, or start with [Alerts →](alerts.md).
