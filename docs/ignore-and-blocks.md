# Ignored & Blocks

[← Back to README](../README.md) · [All docs](getting-started.md)

Who you mute and who you block is managed on the **[Users](users.md)** tab: **Management** for ignoring and blocking people, **Blocks** for your block list. They share one idea: every user can sit in a **tier**.

---

## The tier system

Each user can be placed in one of these tiers. The **Ignore** button on **Users → Management** sets the app-side tiers (**Alerts** and **Ignored**) and can block someone too; your block list is on **Users → Blocks**.

| Tier | Effect | Includes | Managed on |
|---|---|---|---|
| **Alerts** | Suppresses notifications from them only | — | Users → Management |
| **Ignored** | Hides all their messages | + Alerts | Users → Management |
| **Blocked** | Server-side block (they can't see you, you can't see them) | + Ignored + Alerts | Users → Management / Blocks |

In the Ignore / Block pop-up, **Chat** (Ignored) includes **Alerts**: choosing **Chat** also switches **Alerts** on, and **Alerts** can't be switched off while **Chat** is on. **Tickers** and **User list** are separate options, and **Temp block** and **Full block** are in the same pop-up. **Remove from all lists** (in a person's settings) clears everything.

**Your block list is a master copy.** The site keeps only about 100 blocks (101 when we tested it): once it is full, each new block pushes the oldest one off. Chat Power Tools keeps everyone, and blocks them again when you share a room. See [The master block list](#the-master-block-list).

Each row shows a **member / guest / mod / verified-model** badge and a colored left edge by tier (🟡 Alerts · 🟠 Ignored). **Click a username** to open their profile in a new tab; **hover** it to see any former usernames (renames are tracked). You can also **highlight a name and Ctrl+C** to copy it. **Click a column header** (Alerts / Ignored) to filter the list to that tier; click the active header again to show all. In chat, the **User Menu** also has an **FKA Names** item (right under Profile) that pops up the same tracked former-username list for that user.

> **Blocking moderators:** the site only lets mods/models block another moderator; for everyone else it hides the Block button. When it's hidden, the in-chat **user menu** shows a red **BLOCK / UNBLOCK** (under *Temp Block*) that blocks the mod **client-side** — it stays in your **You Block** list and is re-applied at each login (it doesn't use a server slot). If you're a mod/verified model yourself, the site's own Block button is shown, so nothing extra is added. (You can also turn on **Allow Mod Blocking** on the **[Advanced → Blocking](features.md#blocking)** tab for the same effect via the tiers.)

### Display mode for hidden content

Choose what an ignored message looks like, in **Settings → Interface** under **Hide Ignored/Blocked users → Display Mode**:

- **Invisible** — gone entirely
- **Collapsed** — a clickable placeholder you can expand
- **Blurred** — blurred until you hover

Other options in the same place:

- **Hide dice/slot/rating tickers from ignored users**
- **Remove ignored & blocked users from the user list completely**

The **Search** box on **Users → Management** matches names, nicknames and notes, and the filter boxes on the Blocks tab match current names **and** former usernames.

> **Tip:** click a user's name/avatar in chat and choose **IGNORE** / **FAVORITE** from the menu.

> The automatic **block-list sync** and **re-block** options (Auto-sync "You Block" → Ignored, Sync now, Auto re-block accounts set to Blocked) now live on the **[Advanced → Blocking](features.md#blocking)** tab.

The same ignored message in two of the modes (**Invisible** removes the line completely):

| Collapsed: click to reveal |
|:---:|
| ![Collapsed: click to reveal](../screenshots/ignored-collapsed.png) |

| Blurred: hover to reveal |
|:---:|
| ![Blurred: hover to reveal](../screenshots/ignored-blurred.png) |

---

## The master block list

**What goes on it**

- Anyone you block, from Chat Power Tools or from the site itself (user menu, user list, profile, Blocked Users page).
- Never guests, Temp Blocks or automatic guest blocks. Those are temporary.

**What takes someone off it** (only your own unblock)

- **Users → Blocks → Unblock**, or unchecking **Full block** in the Ignore / Block pop-up on Management.
- **Unblock** in the user menu or on the user list in chat.
- **Unblock** on the site's Blocked Users page.

Nothing else removes anyone: not the site's 100 limit, a guest check, a failed page load, a sync from another device or an imported settings file.

**Re-blocking.** With **Keep my block list enforced** on ([Advanced → Blocking](features.md#blocking)), anyone on your list who is in your room without an active block is blocked again. If the site's list is full, that pushes another off the site; they stay on your list too. The person is told by the site that you blocked them.

**Not on site.** The site no longer holds this block, either because its list was full or because you unblocked them somewhere Chat Power Tools couldn't see (a phone, another browser). They stay on your list and are blocked again when you meet. To drop them, use **Unblock**.

**Limit.** If someone changes their name after dropping off the site's list, they can't be recognised.

---

## The Blocks tab

Found under **Users → Blocks**. It refreshes when you change something on **Users → Management**.

| The Blocks tab |
|:---:|
| ![Blocks tab](../screenshots/blocks-tab.png) |

**You Block** (left) shows your master list, newest first, with how many of them are on the site. Each entry has a **member / mod / verified-model** badge and a clickable username (opens their profile in a new tab):

- **Note** — blue when you have a private note on them; hover to read it, click to add or edit.
- **Unblock** — takes them off your list and the site.
- **Filter** box to search.
- The add box blocks by name. There is no limit.
- **Recently removed** — people you unblocked, with the date and a **Block again** button.

**Blocks You** (right) shows accounts that have blocked *you* (read-only; **Copy** to clipboard).

Buttons:

- **Combine names…** — join two or more names you know are one person into one record.
- **Refresh** — re-reads both lists.
- **Sync Block List** — copies everyone on the site's block list into your master list. Mainly for the first run.
- **Unblock all guests** — releases every guest block now.
- **Remove N duplicate block(s)** — shown only when the site lists someone more than once. It never runs by itself.

**Combine names…**: pick the name they use now, tick their old names, then **Combine**.

| Combine names into one person |
|:---:|
| ![Combine names into one person](../screenshots/combine-names.png) |

### "Same network as a block"

The site also hides anyone on the same network as someone you blocked. The user list marks such a person **same network as a block**, with a **Show** button. You did not block that account.

---

## Private block notes

In the site's **Block** box, leave "report this user" on **No** and type why you're blocking them (up to 150 characters). It is saved in your list and in the site's *Private Notes About This User* box, and is **not** sent as a report. With **Yes** the text is your report to the site, as before. Guests aren't kept on your list, so a note on a guest only shows on the site's page.

1. Open the user menu and click **BLOCK**.
2. Leave "report this user" on **No** and type your note.
3. Click **Block**.

| The user menu | The note in the Block box |
|:---:|:---:|
| ![The user menu](../screenshots/user-menu.png) | ![The note in the Block box](../screenshots/block-note.png) |

---

## Guest-block auto-cleanup

Guests are throwaway accounts. The site only releases a guest block after about a minute **while you stay in the room** — if you leave, the block sticks and takes up space on the site's block list, pushing real blocks off.

- **Unblock all guests** (Blocks tab) — sweeps your block list and unblocks every guest now.

To run that sweep **on a schedule**, turn on **Auto Unblock Guest Blocks** (with its **every N min** interval) under [Advanced → Blocking](features.md#blocking). It also runs shortly after you log in, and guests are never kept on your Ignored or Blocked lists.

| Manual guest cleanup button |
|:---:|
| ![Guest block cleanup button](../screenshots/blocks-guest-cleanup.png) |

---

## Temp Block (members)

Like the guest auto-block, but for **normal users** you choose. Once someone is temp-blocked, **every time they watch your cam** they're auto-blocked for the same duration as your **Auto Unblock Guest Blocks → every N min** setting, then released — but they **stay on the list** and get re-blocked the next time they watch.

**Turn it on/off in two places:**
- **User Menu** — a **TEMP BLOCK / TEMP UNBLOCK** item between *Report* and *Block*.
- **Their profile page** — a **Temp Block / Temp Unblock** button in the top action bar, between *Fan* and *Block*.

They always appear in your **You Block** list with a **T** badge next to *Unblock*:
- **🔴 red T** — currently blocked on the server (with a live release countdown, like a guest);
- **🟢 green T** — on the temp-block list but not currently blocked.

The **Unblock** button works as normal (a one-time release). To stop temp-blocking someone entirely, use **Temp Unblock** in the User Menu or on their profile.

> The temp-block list is **browser-wide** (shared across chat accounts in the same browser) so the profile-page button — which runs on a page that isn't logged into chat — can reach it.

---

**Related:** [Advanced → Blocking](features.md#blocking) for **Auto-block Guest Viewers** (blocks guests who watch *your* cam) and the automatic guest-unblock/sync settings. [Log & Sync](logs-and-sync.md) records every block/unblock the tool performs.
