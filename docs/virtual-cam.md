# CPT Virtual Cam and cam widgets

[← Back to README](../README.md) · [All docs](getting-started.md)

The virtual cam puts **widgets on your webcam picture**: your latest tip, a token goal, room chat, a poll and more. You arrange them in **layouts** and switch between layouts with one click. Viewers see the finished picture. There is nothing else to install.

| Your preview with a token goal on the cam |
|:---:|
| ![Token goal on the cam](../screenshots/virtual-cam-preview.png) |

---

## Quick start

1. Turn your webcam on as usual.
2. Click the **video camera button** in the **My Webcam** bar, between the gear and the pop-out arrows.
3. Pick a layout. The button turns purple while the virtual cam is on your cam.
4. To go back, pick **Plain camera**.

| The layout menu |
|:---:|
| ![Layout menu](../screenshots/virtual-cam-menu.png) |

The **gear** beside a layout edits it without putting it on your cam.

**Hotkeys:** **Alt+Shift+1** to **9** switch to a layout by its place in the menu. **Alt+Shift+0** is the plain camera.

You start with three layouts:

| Layout | What is on it |
|---|---|
| **My layout** | Your camera, with tips, ratings and friends joining |
| **Be right back** | A message card with room chat, tips and ratings, and no camera |
| **Screen share** | Your screen, with your camera small in the corner |

### Choosing the camera

In the site's **Webcam Settings**, pick **CPT Virtual Cam** in the Video list, then click the button beside the list. There you can choose:

- **Source camera** — a webcam, OBS, ManyCam, Snap Camera and so on. By default it is the camera picked in Webcam Settings.
- **Quality** — **Readable** (1280 × 720) or **Lighter** (640 × 480).
- **Show samples** — puts a sample tip, rating, friend and messages up for 10 seconds. Viewers see them too if the virtual cam is on your cam.

---

## The layout editor

| Layout editor |
|:---:|
| ![Layout editor](../screenshots/virtual-cam-editor.png) |

The names in the editor's picture are made up, so you can see how a layout looks before anything happens.

- **Template** — pick, rename, **+ New**, **Copy**, **Delete** and **Undo**.
- **Default: use this when my cam turns on** — tick it on one layout and that layout goes on the cam by itself each time you switch your cam on, and when you pick CPT Virtual Cam in Webcam Settings. Only one layout can be the default. If you choose **Plain camera**, the default waits until you pick a layout or reload.
- **Style** — 38 looks, from **Minimal** (the default) and **Neon** to **Comic**, **Casino Marquee**, **Chalkboard**, **Starship Console** and **Gothic**. Twelve are holiday styles, named **Holiday: …**: New Year, Lunar New Year, Valentine's Day, St Patrick's Day, Easter, Independence Day (US), Pride, Halloween, Thanksgiving, Diwali, Hanukkah and Christmas. They have their own decorations (falling snow or leaves, fireworks, lanterns and so on).
- **Editor** (next to Style) — opens the style editor, a pop-up that changes a whole style at once. It has the same three sections as a widget: **Text Options** (overall size, font and colors, plus the **Title line**, **Name line** and **Detail line** each with their own size, color and font), **Background Options** (color, **Back picture**, opacity) and **Border Options** (color, width, corners and **Whole widget** opacity). Every widget that uses that style follows, and the layout behind the pop-up updates as you go. Anything you set on a single widget still wins. **Revert to default** brings the style's original look back.
- **Layers** — what is on the layout. The top of the list is in front. Tick to show, use the arrows to reorder, and lock or delete.
- **Placing** — drag a widget to move it and drag its yellow corner to resize. Arrow keys nudge it, **Delete** removes it, **Ctrl+Z** undoes.
- **Options** — under the picture: **Text**, **Background** and **Border**, then the settings for that widget.

Changes to the layout that is on your cam reach viewers as you make them.

---

## Widgets

| Widget | What it shows |
|---|---|
| **Camera** | Your webcam: shape, crop, zoom and mirror |
| **Countdown / clock** | A countdown, your time on cam, or the clock |
| **Friend joins** | A friend or favorite entering your room. A tick box chooses whether the card says Friend or Favorite |
| **Background** | A solid color, or a picture under **Back picture**, behind everything. It starts black, at the back of the list. Use an Image widget for a picture you want to place or crop. A layout's old background color and picture became a Background widget |
| **Border** | A band 10 pixels thick round all four sides of the picture, filled with the style's background and its pattern (the circuit board's tracks with a running signal, the chalkboard's dust, gears, hearts, arches, falling snow or leaves). The style's own frame and decorations (the candy-cane edge, the wood trim) sit on the inner edge of the band. **Thickness** (under Border Options) widens the band, which moves the frame inward; make the box smaller to frame only part of the cam. A style with no frame (Minimal) gets a plain line |
| **Image** | A picture of your own |
| **Latest rating** | The latest rating |
| **Latest tip** | The latest tip |
| **My IM room** | Messages in your own IM room |
| **Now playing** | The song you are playing: art, title and artist. See [Now playing](#now-playing) |
| **Trivia** | In the Trivia Chatters room: the bot's question, then who solved it and the answer. See [Trivia](#trivia) |
| **King Bid** | Shows who sent a King Bid, at any amount. A bid you send shows who you are king of. Works like the tip widget, including **Show** |
| **Tip rain** | Gold coins fall over the cam after a tip of 1000 tokens or more, green dollars after 500 or more. See [Tip rain](#tip-rain) |
| **Poll** | A question with up to 4 choices. Viewers vote by typing the number in chat |
| **Roll / slots** | The latest roll or spin, with a Boom when it earns one. See [Boom](#boom) |
| **Room chat** | The room's messages |
| **Screen or window** | A monitor, window or browser tab |
| **Scrolling banner** | Your own words moving across |
| **Text box** | Your own words |
| **Tip menu** | Your prices, one per line |
| **Token goal** | Today's tokens against your goal, and what you will do when you reach it |
| **Top tippers** | Today's top 1 to 5, and what the top tipper gets |
| **Viewer count** | How many are watching, and the newest viewer |

### Whose tips, ratings and rolls

**Latest tip**, **Latest rating** and **Roll / slots** have a **Show** setting:

- **Just mine** — tips and ratings sent to you or by you, and your own rolls.
- **Friends & Favs** — yours, plus any from or to a friend or favorite.
- **Everyone's** — all of them.

The last two need a time limit in **Seconds**. Other people's that would wait more than 30 seconds are skipped.

### Text for each line

The tip, rating, friend joins, roll / slots, King Bid and Now playing widgets show three lines of text, and each line has its own settings. In **Text Options** there is a section for each line, named for what it shows (for a tip: **Title line**, **Name line**, **Amount line**; for Now playing: **Player line**, **Song line**, **Artist line**). Click a section's title to open it; only one is open at a time. Each has a **Size**, a **Color** and a **Font**. **Same as widget** and **Use style** go back to the style's own choice for that line, and **Reset all text** clears every line. Layouts made before this keep any text size, color or font they already had until you change a line.

### Short, wide widgets

The tip, rating, friend joins, roll / slots, King Bid and Now playing widgets normally show three lines: a small heading, the name, and the detail. For a short, wide box, set **Rows** to **2 rows** or **1 row**. The lines then run together with a **Dash**, **Colon** or **Dot** between them (chosen under **Between**), for example "LATEST TIP - anthony - 250 tokens". The words are sized from the height of the box, so they stay readable, and they shrink only if they do not fit across. Your style's frame, colors and font still apply.

### Timing

**Seconds** is how long a widget stays up. **0** means always. A text box or image can also appear **on** a tip or rating you receive, your roll, or a friend joining. If notification widgets overlap, they take turns.

### Token goal and top tippers

These read **your own token page**, so they count today's tips even if the page was closed for a while. Tokens you buy are not counted. "Today" is your computer's day. **Restart at 0** starts the goal over.

Models can also set **Count** to **My goal on the site**. The Token goal then follows the goal you set on the site itself: its amount, how far along it is, and your words from the site as the "At goal" line (unless you type your own). It shows once the site next updates the goal, and says "Waiting for your site goal" until then. Only models can set a goal on the site; for everyone else CPT counts the tokens as before.

---

## Boom

A roll of **0, 69 or 100**, or **three of the same icon** on the slots, goes **boom**: the site's {boom} smiley pops onto the corner of the Roll / slots card with a burst of sparks. In the widget's options, **Boom effect** (on to start with) turns it on or off.

**Include my Auto-Booms** adds your own numbers and slot icons from the Auto-booms settings, so a roll of your personal boom number goes boom too. The smiley is the first one in the message you set for that number or icon (a message of "lucky {fire} seven" pops {fire}). With none in the message, or none set for 0, 69, 100 or the icon, it is the {boom}.

## Tip rain

A big tip makes it rain over the cam, the way it does in the room: 500 to 999 tokens rains dollars and 1000 or more rains gold. It does not matter whether the tip is a King Bid. Add the **Tip rain** widget and set two amounts: **Gold coins from** (1000 tokens to start) and **Green dollars from** (500). A tip at or over the gold amount rains gold; one at or over the dollar amount, but under the gold amount, rains dollars. Set an amount to 0 to turn that rain off.

- **Seconds** is how long it rains (8 to start). Pieces already falling finish their fall.
- **Show** works as it does for the tip widget: just your own tips (the default), Friends & Favs, or everyone's. A tip you send never rains on your own cam unless you pick Everyone's.
- With **Show their name** ticked (the default), the sender's name pops in over the rain, floats, and fades out with it. The widget covers the whole picture to start with. Make its box smaller to rain on only part of the cam.
- In the editor the preview shows gold, then dollars, over and over.

## King Bid

The **King Bid** widget shows who sent a King Bid, and a crown drops onto their avatar and glints while it is up: a king's crown for men, a queen's for women, a king and queen together for couples and groups, and a king's crown with purple instead of red for TS. A bid you send shows "King of <name>". The editor preview cycles through the crowns.

## Trivia

In the **Trivia Chatters** room the bot (Braincircus) asks a question every so often. The **Trivia** widget shows the question with its category, and when someone solves it, who it was, how fast, and the answer. If nobody does, it shows "Nobody got it" and the answer. When you are the one who solved it, it also shows your score for today. **Seconds** is how long who solved it stays up (0 keeps it until the next question). A question stays up for two minutes. The widget only shows anything in the Trivia room, and a winner you have blocked or ignored shows as "Someone".

## Now playing

Play music **in the same browser** as chat, and the song appears on your cam. There is nothing to install and no account to connect.

- **Players:** YouTube Music, Spotify (web player), Amazon Music, SoundCloud, Apple Music, TIDAL, Deezer, Pandora and Bandcamp. Desktop apps and other browsers are not seen.
- **Show** picks what is shown and in what order: Service - Artist - Song, Service - Song - Artist, Artist - Song, or Song - Artist. The service goes in the small heading line ("NOW PLAYING · SPOTIFY"); the other two are the name line and the detail line.
- **Regular YouTube** is left out unless you tick **Include regular YouTube**. With it ticked, any video you watch can show on your cam.
- The widget hides when you pause or close the music tab. With several players going, the one you started last wins.
- **Seconds** = 0 keeps it up while a song plays. A number shows it for that long at each new song.

Because of this, your script manager shows Chat Power Tools as running on those music sites. There it only notes the song playing, in your browser's own storage, and only while a Now playing widget is on your cam. Nothing else of the script runs there, and that part is readable at the top of the script.

---

## Be right back and screen share

- **Be right back** is a layout. If you had set a card message or picture before, it is on this layout.
- **Screen share:** your browser asks what to share when you switch to a layout with a screen widget, and again after a page reload. No computer sound is sent.
- Sharing stops with the browser's **Stop sharing**, with **Plain camera**, or when you turn your cam off.
- If you press **Stop sharing** while it is showing, the layout marked **Use this when screen sharing ends** takes over, never your plain camera.

---

## Privacy

- **People you block or ignore, or who block you, never appear** on your cam, including moderators you have blocked.
- Words on your keyword list are redacted or hidden on the cam too.
- **Room chat** and **My IM room** put other people's messages on your picture. People in your IM room will not know unless you tell them.
- Check what is on your screen before you share it.
- Your pictures stay on this computer.

The virtual cam was built and tested in Chrome.
