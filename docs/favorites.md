# Favorites

[← Back to README](../README.md) · [All docs](getting-started.md)

**Users → Favorites** highlights people you care about so they never get lost in a busy room. The highlight applies to **both Favorites and Stars** (your site star list). There are **two independent highlights**, shown as two sections one above the other:

- **Chat Highlight** — how their **messages** look in the chat stream.
- **User List Highlight** — how their **row** looks in the room user list.

Who is a favorite is managed on **[Users → Management](users.md)**, not here — this page only sets how a highlight looks.

---

## Adding favorites

On **Users → Management**, type a username, choose **as Favorite** and click **Add**, or click the bookmark in a person's **Fav** column. You can also use the in-chat menu: click a user's name/avatar and choose **FAVORITE**. Click the bookmark again to remove them.

**Example:** add `rileyfox` as a favorite, and their messages and user-list row are highlighted from then on:

| A favorite's message in chat |
|:---:|
| ![A favorite's message in chat](../screenshots/favorites-highlight.png) |

| A favorite in the room user list |
|:---:|
| ![A favorite in the room user list](../screenshots/favorites-userlist.png) |

---

## Favorites and Stars

**Stars** come from the site automatically (your Stars list) and are shown with a blue dot on [Users → Management](users.md). **Favorites** are the people you mark yourself. The highlight below applies to both, or to one of them (see [Who gets highlighted](#who-gets-highlighted)). Removing a favorite does **not** change their Star status on the site. The **Online** filter on Management lists who is online, with their room and a link to join them; Stars are read every 3 minutes, so it can lag by that much.

---

## Highlight style & color

Each section (Chat Highlight and User List Highlight) has its own **Highlight style** and **Highlight color**, set independently.

**Styles:**

| Style | Look |
|---|---|
| **None** | Off — disables that highlight entirely |
| **Subtle** | Faint left border + gradient |
| **Strong highlight** | Solid background tint |
| **Bold** | Bold text |
| **Box** | Full border around the message / name |
| **Pixie dust** | Animated sparkles over the name |

**Highlight color:**

- **Chat Highlight** offers two sources: **Senders color** (matches each favorite's own username color) or **Custom color**.
- **User List Highlight** is **always a custom color** — you can't know a sender's own color until they've actually chatted, so there's no "Senders color" option there.

For custom colours, the swatches sit in a single row; the small **+** to the right of the last swatch adds another (up to **6**), and each swatch has a corner **×** to remove it. **One colour** = a single flat colour; **2–6 colours** switch on the multi-colour effects, which depend on the style:

- **Subtle / Strong / Box** — the colours **cycle**, one per message (message 1 = colour 1, message 2 = colour 2, …).
- **Pixie dust** — every sparkle particle takes a different colour from the set.
- **Bold** — the name's letters are **rainbowed** across the colours.

A **Transparency** slider next to the swatches controls how see-through the fill is.

| The User List Highlight section |
|:---:|
| ![The User List Highlight section](../screenshots/favorites-userlist-tab.png) |

### Who gets highlighted

Each section has its own **Highlight** radio choosing who it applies to: **Both** (default), **Favorites only**, or **Stars only** — so (for example) chat can highlight everyone while the user list highlights only Favorites.

### Room-entry ticker

In **Settings → Advanced**, under **Ticker filters**, is **Friends Join Room** (Stars and favorites). It has no scope of its own — it follows the **Highlight: Both / Favorites only / Stars only** radio on **Favorites → Chat Highlight**, so "who" is answered in one place for both the highlight and the ticker.

When on, the moment a matching friend or favorite joins the room a ticker line appears in the chat, in the same font as the rating, roll and token tickers, saying **(Friend)** or **(Favorite)**. Someone who is both shows as Friend. Only you see it. It is highlighted with the **Alerts** tab's highlight style and color.

This only fires for someone actually **joining while you're already in the room** — it does not fire for the room's existing roster when you first log in or switch rooms (that would be a wall of lines, not a useful signal), and it never fires for your own account. A short cooldown per person also prevents a flaky connection from re-announcing the same rejoin repeatedly.

| What you see when a favorite joins |
|:---:|
| ![What you see when a favorite joins](../screenshots/friend-join-ticker.png) |

### User List Highlight notes

Applies to the **room user list only** (not the My Viewers list). **Subtle** and **Strong** tint the **whole row** — play button, avatar, name and watcher count — matching the site's own grey "watching" highlight; **Box / Bold / Pixie dust** stay on the name. With multiple colours the region styles **stripe** by position — the first favourite gets colour 1, the next colour 2, and so on, wrapping around the palette. The stripe is recomputed only when the favourite set or order actually changes, so it stays put (no flicker) while the room ticks.

#### Remove Highlight When Viewing

When you watch someone's cam, the site draws a grey "watching" overlay over their user-list row. If the User List Highlight (Strong/Subtle) paints over that overlay you can't tell you're already watching them. Tick **Remove Highlight When Viewing** and the user-list highlight steps aside for anyone whose cam you currently have open (docked or floating), so the grey overlay stays visible; the highlight returns as soon as you close their cam. (This affects the user list only — the Chat Highlight is unchanged.)

### Per-person override

Each person on **Users → Management** has two small color swatches in the **Color** column (chat and user list). Clicking one opens an editor with **two independent sections — Chat highlight color and User list highlight color**. In each, pick **Default** (use that highlight's global colour) or **Custom color**, then add/remove up to 6 colours (1 = single, 2–6 = multi) with a Transparency slider, independent of everyone else. A coloured underline on the 🎨 button means at least one override is set.

Changing any style or colour re-applies instantly to messages/rows already on screen.

| Colors for one person |
|:---:|
| ![Colors for one person](../screenshots/favorite-colors.png) |

