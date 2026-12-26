# What's new

## December 2026 (version 0.6.64)

- Users → Management: opening or closing a person, or editing a field, no longer jumps the list back to the top.
- Auto language: when a profile lists several languages (for example English, Spanish and Portuguese), the one that matches their country is used. If none match, it stays Auto (not set).
- Viewers tab: anyone who opens an IM to you is now logged ("IM joined" and "IM left", with how long they stayed).

## December 2026 (version 0.6.63)

- Media previews now work in IMs too: picture, post and video links from trusted sites show as a small preview in every IM you are in (not just the main chat), including the Multi-IM panel, dock and pop-out window. Click one to view or play it. It uses the same "Show media previews" setting.

## December 2026 (version 0.6.62)

- Firebase sync: nicknames, language, CPT notes, the ignore options (hide tickers, hide in user list) and favorite colors now sync across your devices, along with everything else in your settings. The ones you already have are sent the first time you log in with this version. Things that only make sense on one PC (the DeepL key, today's token totals, the chosen camera) stay local.

## December 2026 (version 0.6.61)

- Users tab: **Auto** language now also uses the person's country. Someone from Brazil with no language listed gets Portuguese, and someone from the US with none gets English. People in the US, UK, Canada and Australia get English when it is listed, and elsewhere English and joke entries are skipped.

## December 2026 (version 0.6.60)

- Users tab: the Online filter now also leaves out anyone you ignore at any level (Alerts, Chat, or the other ignore options), as well as blocked people.

## December 2026 (version 0.6.59)

- Virtual Cam, Now playing: a **Show** list picks what is shown and in what order (Service - Artist - Song, Service - Song - Artist, Artist - Song, Song - Artist).
- Virtual Cam, Roll / slots: the long Auto-Booms note is gone from the options (it is in the Virtual Cam docs).

## December 2026 (version 0.6.58)

### New: the Users tab
- **One table for everyone you manage**: favorites, Stars, Fans, ignored and blocked people, with their room, colors, **nicknames**, **language** and **notes**. Search by name, nickname or note, and filter by Online, Stars, Fans, Favorites, Ignored or Blocked.
- **One Ignore / Block pop-up** per person: Alerts, Tickers, Chat, User list, Temp block and Full block.
- **Fans** are now read from the site the same way as Stars, with a **Fans filter** and a green dot. Notes follow the site: a block note for blocked people, a Star note, a Fan note, or both for someone who is both. They are saved on the site's own note boxes too.
- The Users tab holds **Management, Favorites, Blocks** and **Viewers**. The old Ignored tab is gone; its **Display Mode** is now in Settings → Interface. Favorites shows the chat and user list highlight one above the other.
- [How to use it](docs/users.md).

- **Icons**: a yellow star for Stars, a red heart for Fans and a blue bookmark for Favs, drawn as an outline when off and filled when on. The filter reads **Favs**, and the list and filters use more of the panel.
- **Click the star** to add someone to your Stars list on the site, or remove them (it asks first). The membership badge has its own column so names stay lined up: a blue **-** means no badge, a red **✕** means the profile was not found. The **Online** filter leaves out blocked people.
- **Data → Scans** now has **Rescan Stars** and **Rescan Fans** buttons.

### Text variables
- **Fan Mail templates** can use **[name]** and **[nickname]**. If you stored more than one nickname for someone, one is picked at random each time.
- **Random choices** in square brackets, such as **[friend | homey | silly]** or **[😶‍🌫️|💩|🔭]**, send one of the options each time. They work in Fan Mail, main chat, IMs and auto replies.
- [How to use them](docs/automations.md#text-variables).

### Virtual Cam styles
- A new **Gothic** style, and twelve **holiday** styles: New Year, Lunar New Year, Valentine's Day, St Patrick's Day, Easter, Independence Day (US), Pride, Halloween, Thanksgiving, Diwali, Hanukkah and Christmas, each with its own decorations.
- The **Editor** button next to the Style list opens a pop-up that changes a whole style: text size, font and color for the title, name and detail lines, background color and picture, and border color, width, corners and opacity, with a button to go back to the original look.
- The layout's background color and picture are now a **Background** widget at the back of the layers (the old row above the list is gone; existing layouts were converted). The Style list is wider, and the Editor button no longer sits against the scroll bar.
- A new **Border** widget draws a band, 10 pixels thick, round all four sides of the picture, in the style's background and pattern (the circuit board's animated tracks, the chalk dust, falling snow), with the style's frame (the candy-cane edge, the wood trim) on its inner edge. **Thickness** widens the band and moves the frame inward.
- [More](docs/virtual-cam.md)

### Settings → Chat
- **Tip rain**: Lighter (new default), Full or Off, for when the site's gold and money rain slows chat.
- **King bid sound**: the site's trumpets are quieter by default (volume 50, adjustable, and kept as you set it), or pick one of nine Royal sounds made by CPT (bells, choir, organ, orchestra, harp, harpsichord, drums, coronation, jewels; about as long and loud as the trumpets, and not horns), a short alert chime, or none.

### Hide the user list column
- A button after the gift in the top bar folds the user list and viewers column away. The chat column takes the space.
- A thin bar on the right edge opens it again while you hover over it. **Viewers: N** shows next to **Users: N** while it is folded.

### Names
- **Former names** (FKA): the FKA button on a profile is now the first button in the row, so the site's buttons stay where you expect them.
- New names on your block lists are looked up once, from the site's public profile page, so they can be matched to people you knew under an earlier name.

### Top bar and settings
- The translate button now sits to the left of the Stop button.
- **Data → Info**: the CPU lines read "CPU, % of single core".

### Virtual cam
- **Text settings per line** for card widgets: size, color and font for each line.
- A **Default layout** tick box, and a smoother Circuit Board entrance.
- **Fixed: CPU climbing** each time the virtual cam was switched off and on.
- **Re-cam** now waits 2.5 seconds before switching your webcam back on after a reconnect or restart.

## December 2026 (version 0.5.110)

### New: CPT Virtual Cam
- **Widgets on your webcam picture**: tips, ratings, rolls, friends joining, room chat, your IM room, token goal, top tippers, tip menu, countdown or clock, scrolling banner, viewer count, poll, text, images, and your screen or a window.
- **Layouts** you arrange by dragging, in **25 styles**, switched from a button by your webcam or with hotkeys.
- **Choose whose tips, ratings and rolls show**: yours, friends and favorites too, or everyone's. People you block or ignore never appear.
- The "Be right back" card and screen share are now layouts here.
- **Short, wide widgets**: the tip, rating, friend, roll, King Bid and song widgets can show their text in 2 rows or 1, with a dash, colon or dot between.
- [How to use it](docs/virtual-cam.md).

### Special moments on your cam
- **Tip rain**: gold coins fall after a tip of 1000 tokens or more, and green dollars after 500, with the sender's name.
- **King Bid** widget: a crown drops on their avatar, a king's for men, a queen's for women, both for couples and groups, and purple for TS.
- **Boom** on rolls and slots: a roll of 0, 69 or 100, or three of a kind, pops the {boom} smiley. You can add your own Auto-Booms numbers.
- **Trivia** widget for the Trivia Chatters room: the question, then who solved it and the answer.
- **Token goal** can follow the goal you set on the site (models).
- **Friend pop-up** has a tick box to show or hide Friend / Favorite.

### Now playing
- Shows the song you are playing, with the album art, from **YouTube Music, YouTube, Spotify, Amazon Music, Apple Music, SoundCloud, Deezer, Pandora and Bandcamp** open in the same browser. The script now also runs on those sites, only to note the song.

### Cams
- **Fixed: the site turning your webcam off after about 10 seconds**, which mostly happened with OBS.
- **Reconnect without asking**, and your own webcam can turn back on by itself.
- Cams you were watching now reopen without asking.
- **Self Cam Position** works while your screen or a card is showing.
- The cam theme button is now a menu, with a gear to edit each theme.

### Settings
- New **Interface** tab for chat and user list options, and **Data** is now its own tab.

## December 2026 (version 0.5.67)

A big update from the September version (0.5.16).

### Blocking
- **Major fixes to the block system.** No more doubled blocks or people stuck showing as blocked.
- **Block list with no limit.** Your blocks are kept past the site's 100, and are only removed when you unblock someone.
- **Private notes** to remind you why you blocked someone.

### People
- **Name changes are recognized.** Someone who renames stays on your lists, and you can see their former names.
- **Your own rename** keeps all your data.
- **Favorites** is now one list with an Online filter, and you get a chat line when a friend or favorite joins your room.

### Cams
- **Automatic reconnect and re-cam** after a dropped connection or a crash. Changing rooms no longer sets it off.
- **"Be right back" card** and **screen sharing** in place of your webcam.
- Fixes for two webcam bugs on the site itself.

### Links and pictures
- **Previews in chat** for pictures and for YouTube, Instagram, X, TikTok and other media sites. Click to view or play.
- **For your privacy**, previews only load from [trusted sites](docs/features.md).

### Also fixed
- Syncing between computers no longer loses changes.
- Translation no longer breaks links.
- Hiding options no longer stop your automations.
- Many smaller fixes to games, filters, login and menus.

New to these? The [README](README.md) links to instructions for each one.
