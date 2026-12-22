# Features

[← Back to README](../README.md) · [All docs](getting-started.md)

**Settings → Features** collects the general optional enhancements. **[Settings → Interface](#user-interface)** holds how the chat looks and behaves, and the [viewer and user lists](#viewers-and-user-list). Everything about the **webcam area** — your own cam's position & height, floating cam docks and the pop-out windows — is on **[Cams](#cams-tab)**.

| The Features tab |
|:---:|
| ![Features tab](../screenshots/features-tab.png) |

---

## User interface

**Settings → Interface**, under **Chat**, in this order:

- **Smart font color correction** — detects your chat background and rewrites incoming message colors that don't have enough contrast (keeps the hue; affects only your view).
- **Full Dark Mode** — dark theme for the site's member and pop-out pages (My Account, profiles, videos, blocked users, fan mail), which the site always shows in light mode.
- **Smiley picker** — replaces the default smiley popup with a categorized, searchable picker (main chat and IM windows). Its **Images** tab lets you paste an image link, preview it, and insert it.
- **Input helpers** — a live character counter by the input; turns red as you approach the server limit.
- **Tip rain** — **Lighter** (the default), **Full** (the site's own) or **Off**. When someone makes it rain, the site draws the gold or money on a layer as big as the chat area, on every screen refresh. Lighter draws it at half the detail, about 30 pictures a second, and frees the layer when the rain ends. Off skips the animation (the "made it rain" line still shows).
- **King bid sound** — the sound played when someone King Bids you (or you bid): the **site trumpets** (the default), one of nine **Royal** sounds made by CPT (**Bells**, **Choir**, **Organ**, **Orchestra**, **Harp**, **Harpsichord**, **Drums**, **Coronation** and **Jewels**; each about 4 seconds, like the trumpets, and none of them horns), one of CPT's short alert chimes, or **None**. A **Volume** slider (0 to 100, default 50; whatever you set is kept) and a preview button sit beside it. For the trumpets and the royal sounds, 100 is the trumpets' own loudness, so the same slider setting is about the same volume for all of them. The volume changes only this sound, not the whole browser.
- **IM timestamps** — the site sends no time with IMs, so your local time is added as each arrives: **Off**, **Inline**, **Hover** or **Both**. Older messages already on screen stay un-timed.
- **Scroll Lock** — a floating jump-to-bottom arrow appears when scroll lock is on and you've scrolled up. Optional **auto-disable after N seconds** (same row).

**Settings → Features**:

- **Show media previews in chat and IMs** — picture links from [trusted sites](#image-links-and-trusted-sites) and [social media links](#social-media-posts-and-videos) show a small preview with the link above it. This works in the main chat and in every IM you are in, yours and other people's, including the Multi-IM panel, dock and pop-out window.
- **Bulk Mail Manager** — checkboxes plus Bulk Delete / Bulk Move on the site's Mail page.
- **Holiday color effects** — holiday colors on usernames on special days. The holiday icon and tooltip stay either way.
- **Fan Mail template picker** — templates and subjects for fan mail. See [Automations → Fan mail](automations.md#fan-mail).
- **Conversions** — shows measurements and money in chat in your preferred **units** and **currency**.
- **Auto-translate chat** — messages in another language are replaced with a translation, with a **文A** button to flip back to the original (it names the language). **Mode** is **Automatic** or **On click**. Pick the **target language** (or Auto from your browser) and the engine: **Google** or **DeepL** (its free web endpoint, rate-limited). Works in main chat and IMs, and only changes what you see. If a free engine throttles, messages stay in the original for a while.

**Write in another language** — the translate button in the top bar (just left of the Stop button) picks a target language. Type in main chat or any IM and press the hotkey (default **Right Alt**, rebindable there) to translate what you typed in place, then send it yourself.

| Modern emoji picker |
|:---:|
| ![Emoji picker](../screenshots/emoji-picker.png) |

| The picker's Images tab |
|:---:|
| ![The picker's Images tab](../screenshots/emoji-picker-images.png) |

### Examples

**Translation** — foreign messages are replaced; click **文A** to see the original:

| Translated messages |
|:---:|
| ![Translated messages](../screenshots/translate-inbound.png) |

**Write in another language** — click the translate button in the top bar, pick a language, type, then press the hotkey:

| Choosing a language |
|:---:|
| ![Choosing a language](../screenshots/translate-picker.png) |

**Conversions** — click **⇄** to switch a value to your units:

| Measurements detected in chat |
|:---:|
| ![Measurements detected in chat](../screenshots/conversions.png) |

See also [Image links and trusted sites](#image-links-and-trusted-sites).

**Scroll Lock** — the round arrow takes you back to the newest message:

| Scrolled up with scroll lock on |
|:---:|
| ![Scrolled up with scroll lock on](../screenshots/scroll-lock.png) |

---

## Image links and trusted sites

Showing a picture tells the site that holds it your IP address, so Chat Power Tools only loads pictures from the well-known sites below. A link to anywhere else stays plain text and nothing is fetched from it.

| Thumbnail in chat | Click for full size |
|:---:|:---:|
| ![Thumbnail in chat](../screenshots/image-preview.png) | ![Full size over the chat](../screenshots/image-lightbox.png) |

- Click a **picture** to see it full size over the chat; click outside it or press **Esc** to close. Middle-click the link to open it in a tab instead.
- The full-size view has **Open in new tab ↗** and **✕** at the top.
- If a picture can't be loaded, the link stays and opens in a new tab.

**Which links work:** direct picture links (ending in `.jpg`, `.png`, `.gif`, `.webp`, `.bmp` or `.svg`), plus Reddit `/media` links, Giphy GIF pages, single-picture Imgur pages and Redgifs watch pages. Other page links, such as albums, galleries or an `ibb.co/…`, `postimg.cc/…` or Flickr photo page, stay plain text: copy the picture's own address instead.

### The trusted sites

A site's subdomains are included (`i.imgur.com` counts as `imgur.com`).

| Site | Domains |
|---|---|
| Imgur | `imgur.com` |
| Reddit | `redd.it`, `reddit.com`, `redditmedia.com`, `redditstatic.com` |
| Redgifs | `redgifs.com` |
| Giphy | `giphy.com` |
| Tenor | `tenor.com` |
| ImgBB | `ibb.co` |
| Postimages | `postimg.cc` |
| imgbox | `imgbox.com` |
| Freeimage.host | `iili.io` |
| Catbox | `catbox.moe` |
| Flickr | `flickr.com`, `staticflickr.com` |
| Pinterest | `pinimg.com` |
| X (Twitter) pictures | `twimg.com` |
| Discord | `discordapp.com` |
| Tumblr | `tumblr.com` |
| Wikipedia / Wikimedia | `wikipedia.org`, `wikimedia.org` |
| Google user pictures | `googleusercontent.com` |
| Erome (pictures; albums show a cover) | `erome.com` |
| The chat sites | `cammedia.com`, `omgchat.com` |

## Social media posts and videos

Links to posts and videos on the sites below show a small preview, or a card with the site's name where there is no preview picture. Click it and the site's own player opens on top of the chat, with **Open in new tab ↗** and **✕** (Esc or clicking outside also close it, and the sound stops).

| In chat | After a click |
|:---:|:---:|
| ![Previews in chat](../screenshots/media-previews.png) | ![A video playing over the chat](../screenshots/media-player.png) |

| Site | Links that work | Preview | Click |
|---|---|---|---|
| YouTube | videos, Shorts, `youtu.be` | picture | plays over the chat |
| Instagram | posts and reels | picture | over the chat |
| X (Twitter) | a post's own link | picture if the post has one, else a card | over the chat |
| TikTok | full `tiktok.com/@name/video/…` links | card | over the chat |
| Facebook | videos and reels | card | over the chat |
| Vimeo | videos | picture | over the chat |
| Streamable | videos | picture | over the chat |
| Twitch | clips | card | over the chat |
| Redgifs | watch links | picture | over the chat |
| Bluesky | posts | picture if the post has one, else a card | over the chat |
| Spotify | tracks, albums, playlists, episodes | cover | over the chat |
| SoundCloud | tracks | cover | over the chat |
| Dailymotion | videos | picture | **new tab** |
| Erome | album links (`erome.com/a/…`) | cover picture | **new tab** |

Short links (`t.co`, `vm.tiktok.com`, `fb.watch`), profile pages, Threads and every other site stay plain text. A private or deleted post shows the site's own "not available" message.

**Privacy:** showing a preview picture tells that site your IP address, the same as for pictures. A card contacts nothing until you click it. The player loads only when you click.

## Viewers and user list

**Settings → Interface**, under **Viewers & user list**:

- **User list filter** — see below.
- **Hide Ignored/Blocked users** — hides them from the room user list. Below it, **Display Mode** chooses what an ignored message looks like (**Invisible**, **Collapsed** or **Blurred**), and a tick box also hides their dice, slot and rating tickers. See [Ignore & Blocks](ignore-and-blocks.md#display-mode-for-hidden-content).
- **Hiding the user list column** — a button after the gift in the top bar folds the whole user list and viewers column away, with a thin hover bar to peek at it. See [Users](users.md#hiding-the-user-list-column).
- **Watching "My Viewer" dot** — a green dot on **My Viewers** for anyone watching you whose cam you also have open.
- **Viewer list sort** — **site default / name / gender / cam-on**.

### User list filter

The room user list has a row of gender filter buttons at the top — **Female, Male, Trans, Couple, Group**. Clicking one shows/hides that gender.

**Default gender filter** lets you decide which of those are shown when you first log in. Tick a gender to **show** it by default; untick it to **hide** it. All five are ticked (shown) by default.

> This is applied **once at login** — it sets the site's filter buttons to your preferred starting state. You can still click the site's buttons freely afterward; the script won't override your choices during a session.

## Cams tab

**Settings → Cams** holds everything about the webcam area:

| Settings → Cams |
|:---:|
| ![Settings → Cams](../screenshots/cams-tab.png) |

### Self cam position

- **Self Cam Position** — moves your own preview, and its "My Webcam" bar above it, **left / center / right**.
- **Self Cam Height** — the **starting height** of your own preview, **110 to 600 px**. Applied at login and when your cam goes on or off; you can still drag the divider.
- **Max Resolution** — the resolution your webcam is asked for (**320×240** to **3840×2160**), from your next broadcast. **Detect** reads what your camera supports (Chrome/Edge).
- **Clean Audio** — turns off the browser's echo cancellation, noise suppression and auto gain, for music or line-in.
- **Video Stats on Hover** — hover any cam to see resolution, frame rate and bitrate.

### Cam windows and docks

- **Floating Cam Docks** — saved layouts your cams snap to. See [Floating Cam Docks](#floating-cam-docks).
- **Pop-Out Cam Window** — see [Pop-Out Cam Window](#pop-out-cam-window).
- **Multi-IM** — see [Multi-IM](#multi-im).

Chat Power Tools also works around site webcam bugs, including the site turning off a webcam that connects in under a second (mostly OBS) about 10 seconds later. There is nothing to turn on.

---

## Floating Cam Docks

Turn saved layouts into **docks** your cams snap to, then drag cams between docks — including the 4 Cam Panel slots — instead of positioning each one by hand.

- **Floating Cam Docks** — master on/off. The **Templates** button (on the same row) opens the layout manager; the login **Default** dropdown lives inside that window (to the right of **+ Add** / **Save**) and sets which layout is active **at login** without changing the live layout.
- The **live** layout is chosen from the cam theme button next to the shield icon in the top bar. Switching it **rearranges the cams already open**; **(None)** stops positioning without deleting any layouts.
- New cams drop into the **lowest-numbered free dock**. Close a cam and its dock frees up; if every dock is full, extra cams open wherever the site puts them.

**Dragging cams between docks** — with a layout live, every filled position is a dock. Dock outlines appear while you drag and the one your cam's centre is over **glows**:

- **Floating → floating** moves; dropping on an occupied dock **swaps**. Drop where nothing glows to **free** the cam (auto-placement leaves it alone). Hold **Ctrl** to place freely anywhere.
- **The 4 Cam Panel slots are docks too** (2×2: 1 = top-left … 4 = bottom-right). Slot ↔ floating drags work and **swap**; moving in/out of a panel slot re-subscribes the stream (brief black flash). Floating docks win a drop over a panel slot they overlap.

**Resizing** — resizing the window (or the camsDivider) repositions/resizes docks proportionally; no dock shrinks below **198 × 148 px** and docks never overlap.

**Top bar** — the screen-with-people button lists **(None)** and your themes. Picking one rearranges the open cams. The **gear** beside a theme opens it in the Template Maker and saves it without switching to it. **Add new theme** opens the Template Maker with a dock for every floating cam you have open, then asks for a name.

**Templates** — the manager has **+ Add**, **Save**, per-row **up/down / Edit / delete**, and **Copy current cam positions** (captures your open floating cams). Up to **12 docks**, each with Top/Left/Height/Width (px); overlapping docks block **Save** until separated.

**Example:** pick **4 Cams (2x2 Medium)** from the cam theme button in the top bar, then open cams; each takes the next free dock. The pictures here use a test pattern.

| A cam open with a layout selected |
|:---:|
| ![A cam open with a layout selected](../screenshots/cam-layout.png) |

| The Templates window |
|:---:|
| ![The Templates window](../screenshots/cam-templates.png) |

| A docked cam and its buttons | Video Stats on Hover |
|:---:|:---:|
| ![A docked cam and its buttons](../screenshots/cam-docked.png) | ![Video Stats on Hover](../screenshots/cam-video-stats.png) |

## Pop-Out Cam Window

Mirrors your floating cams into a separate, movable browser window (drag it to a second monitor). It has **its own checkbox** here, independent of Floating Cam Docks. Ticking it adds a **⤢ pop-out toggle** next to the shield icon; click that toggle to open/close the window (it glows blue while open).

- **Layouts** — pick from the dropdown in the pop-out's bar: `1×1` · `1 row × 2` · `2×2` · `Big left` · `Big right` · `3×3` · `4 rows × 3`. Switching keeps the cams already in the window, dropping only those that no longer fit back to the main chat.
- **Resizable dividers** — drag the gutters between cam rows/columns to resize whole tracks.
- **Sending a cam to it** — from any user's menu, the **⤢ pop-out button** (next to the cam-position buttons) opens that cam straight into the pop-out window. It's only active while the window is open.
- Each tile shows the **name** (click for the user menu), the **cam message** (on hover), and a control bar (close / profile / private / rate / tip / mute). Drag a tile to another dock to move/swap.
- Closing the window (or unticking the box) returns those cams to the main chat.

> The pop-out is a normal pop-up window, so it must be opened by **clicking the toggle** (it can't auto-open after a reload) and Chrome may show a thin address strip. Allow pop-ups for the site if nothing opens. Chrome/Edge only.

1. Tick **Pop-Out Cam Window**, then click **⤢** in the top bar.
2. On a cam, click **Move to Pop-Out Window**.

| A cam in the pop-out window |
|:---:|
| ![A cam in the pop-out window](../screenshots/popout-cam-window.png) |

## Multi-IM

Combines your open IMs into one tabbed panel. Ticking the box adds a **💬 toggle** next to the cam pop-out button; click it to open/close the panel.

- **Style** — the dropdown chooses how the 💬 button opens the panel:
  - **Pop-out window** — a separate, movable browser window (drag it to a second monitor).
  - **In-page panel** — a **draggable, resizable box on the chat page** (no separate window). Drag it by its **title bar**, resize from the **bottom-right corner**; its position and size are remembered per device. Same tabs and features as the window.
- **Tabs** — each open IM is a tab, **three per row**, wrapping to new rows. Your **own IM is always the first tab**.
- **Tab order** — the dropdown on the same row chooses **Order opened** or **Alphabetical** (your own IM stays first either way).
- **Missed-message counter** — a blue circle on a tab you're not viewing counts new messages and clears when you switch to it.
- **User list** — the 👥 icon shows/hides everyone in the active IM.
- **Sending** — type and press **Enter**; the **smiley picker** matches main chat, **saved messages** and a **scroll lock** (CPT helper) are included.
- **Closing** — the **×** on a tab closes that IM.

**Inside the cam pop-out** — when the Pop-Out Cam Window is open, its bar has a **💬 button** that docks the same multi-IM interface as a 465px column beside the cams (cams fill the rest), plus a **⇄ button** to flip the column to the other side. Turning it off there returns the IMs to the standalone IM window (if that's on) or the main page.

> Like the cam pop-out, the IM window must be opened by clicking its toggle and won't auto-reopen after a reload.

| Two IMs in one box, one tab each |
|:---:|
| ![Two IMs in one box, one tab each](../screenshots/multi-im.png) |

---

## Re-cam

Turned on under **Settings → Advanced → Recovery**, along with **Reconnect by itself after a dropped connection** (answers "Reconnect now?" after a 5 second countdown in a dialog where you can cancel, at most 3 times in 10 minutes; not after a kick or a sign-in elsewhere). Tick **Reconnect without asking** to show only the countdown, with no buttons.

- **After a reconnect or blip** — keeps track of who you're watching and where. After a reconnect those cams reopen in the same spots. The same after a blip (your viewers drop while your cam is on, or your cams freeze together), and if you start to close the tab and then cancel, which makes the site shut your cams. Tick **Turn my webcam back on too** to have your own webcam start by itself in all three cases; unticked, a box asks you first.
- **Others who crash** — if someone you're watching drops all their viewers, loses their cam or leaves, and is camming again within your wait time (60–120 seconds), their cam reopens in the same spot. Not if you closed it or changed rooms, and at most 3 times in 10 minutes per person.

## Names and renames

- **Recognise renamed people** — always on. It reads each new member's profile once (one a second) and remembers name and UID on that PC. If that UID is one you know under another name, the records are combined, and the old name is listed under **FKA Names**. The UID is also read before any block. It is read from the site's public profile page, so no login is needed, and new names that turn up on your block lists are looked up once, slowly, so they can be matched to earlier names. **Blocks → Combine names…** joins names you know are one person.
- **Former names (FKA)** — each account is kept as one record under its current name. See old names with **FKA Names** in the user menu, or the **FKA** button, the first one in the row of buttons on a profile page.
- **Your own rename** — your lists, blocks, settings and logs follow you to a new username, on this PC and in Firebase. For an older rename use **Data → Import / Export → Move data from my old name**. The two are combined, never overwritten.

## Card and screen share

The "Be right back" card and screen sharing are part of the **[CPT Virtual Cam](virtual-cam.md)**, along with widgets on your webcam picture.

---

## Friends online, block notes, site changes

- **Online** (Users → Management) — lists only who is online, with their room, and a click on the room takes you there. See [Users](users.md#management).- **Block notes** — see [Private block notes](ignore-and-blocks.md#private-block-notes).
- **Site-change warning** — if the site changes something Power Tools relies on, the panel says which part.

## Blocking

These are on **Settings → Advanced**.

- **Auto-block Guest Viewers** — when a guest watches your cam, block them server-side immediately, then release the block after ~60 s to free the slot. Only acts while **you are broadcasting**.
- **Auto Unblock Guest Blocks** — scans your Blocked Users page on login and on the interval to its right (**every N min**, minimum 1; default 20) and unblocks anyone whose Type is **Guest**. Guests are throwaway accounts, so this stops dead guests from filling the site's block list. *(The Blocks tab also has a manual "Remove all guest blocks now" button — see [Ignored & Blocks](ignore-and-blocks.md).)*
- **Keep my block list enforced** (on by default) — when someone on your block list is in your room and the site no longer has them blocked, they are blocked again. Turning it off only stops the re-blocking; nobody leaves your list.

> **Your block list is a master copy.** It keeps everyone you block, past the site's limit. Only your own unblock removes someone. See [Ignored & Blocks](ignore-and-blocks.md#the-master-block-list).

- **Allow Mod Blocking** — by default the site only lets moderators/models block another moderator; for everyone else, blocking a mod silently fails on the server. Turn this on to block mods anyway. Because the server won't keep that block (it does **not** use up one of the site's block slots), it's **re-applied automatically at every login** — it shows in your console and the Blocks tab, but is session-only. *(If you're a mod or model yourself, you can block mods without this setting; it's detected automatically when you log in.)*

> The tier system (Alerts / Ignored / Blocked) is managed on **[Users → Management](users.md)**. The Blocked checkbox for a moderator is disabled unless you're a mod/model or have **Allow Mod Blocking** on.

---

**Related:** [Ignored & Blocks](ignore-and-blocks.md) · [Advanced](advanced.md) · [Log & Sync](logs-and-sync.md)
