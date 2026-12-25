# Hakomado

English | [日本語](README.md)

A Chrome / Edge extension for watching up to 16 YouTube and other streams side by side on one screen (Twitch (experimental), pages of other video sites and video files on your computer can go in tiles too).
Each tile can show its live chat as scrolling comments (danmaku), or open the chat panel next to the video so you can post.
It uses the YouTube account you are signed in to in the browser, so members-only streams work too.

This is an unofficial tool made by an individual. Please read the [Disclaimer](#disclaimer) before using it.

## Features

- **Split view**: uniform, main + sub, PinP (small windows inside the main tile, stacked in a corner, in a row along the bottom, in separate corners, or over the middle of 2 or 2×2 tiles; drag a small window's corner to resize them) and vertical (every tile 9:16, for Shorts and vertical streams) layouts. Every tile is sized to 16:9 automatically. The layout for starting fresh (2×2 at first) can be chosen in ⚙ Settings › General
- **Danmaku / chat panel**: show each tile's live chat as scrolling comments, or open it next to the video to post
- **CC captions / current topic**: press CC on a tile to turn its speech into text shown over the tile. Turn on “Show the current topic” under Settings › Experimental (off by default) to also show one line about what’s being said at the top left of those tiles (Japanese or English speech). Chrome does both on your PC and nothing is sent out. The first time you turn on the topic, Chrome downloads about 4 GB of AI data (it needs 22 GB of free space and a PC fast enough to run the AI). It can include misheard words and mistakes by the AI
- **Channels**: lists live and upcoming streams and recently ended streams of the channels you added (hololive channels are included as initial data). Add channels on the "➕ Add" tab of "📺 Channels" (from your YouTube subscriptions, groups, a URL and more); label and delete them on the "🏷 Organize" tab
- **Labels**: give channels as many labels as you like, such as "hololive", "Gen 0" or "Singing" (channels added from a pack get an agency label with a generation label inside it). Labels can be nested two levels deep: in the left column of 🏷 Organize, hover a label and press “+” to create a child label (dragging a label onto the middle of another label also puts it inside). Drag a channel onto a label in the left column to add that label. Click a label in the left column to show only its channels (for a parent label, its child labels' channels too), then select them with ☐ to delete them at once or export them with their labels as a pack
- **⏭ Skip / 🌙 No recent posts**: skip channels you are not watching for now without removing them (⏭ appears when you hover a row in 📺 Channels; or select them with ☐ in 🏷 Organize and use “⏭ Skip ▾”). Skipped channels are folded at the bottom of 📺 Channels, and when they are live or upcoming they are shown in one line such as “⏭ 2 skipped also live” (click to open). They are not counted as live, and their new posts are checked once an hour. Channels with no posts for 60 days go into “🌙 No recent posts” automatically and are checked once a day (they go back when something is posted, and stay in 📺 Channels as before)
- **Auto play**: lays out live channels automatically and adds / removes tiles as streams start and end
- **Select several / 🤝 collabs**: tick ☐ on streams in Channels (live and upcoming) or the library (recent streams, watch history, watch later) to pick as many as you like on that screen, then “▦ Load into tiles” puts them all into empty tiles at once (adding tiles up to 16 if needed). Streams that start around the same time and whose descriptions mention each other with @ (or, when the description isn't known, whose titles name each other or share a hashtag) get “🤝 N”, which selects the whole collab at once
- **🎲 Surprise me**: a button on empty tiles adds one stream not shown yet (pickup live → other live → recent streams). Auto play can also play recent streams when nothing is live
- **Remote**: move the mouse to the bottom edge of the screen and the remote appears at the bottom center (it stays out while every tile is empty). From the left: pause for all tiles; mute, the volume of all tiles and the 🎚 volume mixer; playback speed and repeat; Ch / Ctrl; buttons 1–12 (or the controls side); pin and settings. While the pin is on, it does not hide and the tiles shrink upward by its height. Register up to 8 channels on a button; pressing it adds, from the top, the first channel that is live and not yet in a tile to an empty tile. Each button shows the icon of the channel it would add. Hover a button and the icons of its channels stack up right above it (from the bottom: live ones not yet in a tile, then offline ones); click a live icon to add that channel. Keep up to 3 sets and switch between them. Press “Ctrl” in “Ch / Ctrl” to show the controls side in place of 1–12 (“Ch” goes back). On the controls side, the arrow pad ◀▲▼▶ or a cell of the tile map switches the tile you hear, and “Widen” plays the collab playback group of the tile you are listening to (all tiles if it has no group) at the same volume. 📷, CC, ≋ and ⛶ act on the tile you are listening to, and + and − add or remove a tile. Press the time bar on the right to move the tile you are listening to (with its collab playback group, if any) to that time
- **Pickup**: limit auto play and notifications to the channels you are following right now (e.g. the members of a group event). Toggle with 📌, or select channels with ☐ in 🏷 Organize and use “📌 Pick up ▾” to change many at once
- **🗓 Guide**: the “🗓 Guide” in 📺 Channels lays out your channels top to bottom and time left to right, showing streams and videos from the last 24 hours, streams live now and streams scheduled in the next 24 hours (later ones appear at the right end of the row as “▸ 12/15 scheduled”). Collabs line up at the same time, and clicking puts a stream into a tile. Someone who appears on another person's stream without streaming themselves gets “🤝 With ○○” on their own row. Hover a stream for a card to add it to 🔖 watch later (scheduled streams too) or a 📃 playlist, and Ctrl / Shift + click to pick several and add them together
- **Notifications / watch history / watch later**: notifications when streams start, a history of what you watched, and streams to watch later (🔖; drag cards between “Not watched yet”, “Up next”, “Partly watched” and “Watched” to pick and order what to watch next; switch to a list to look over everything you have saved; see each video's date and length, how far you got, and the total time left to watch; review items added more than 3 months ago and delete them together; a collab picked with 🤝 becomes one card that plays everyone in sync; continue where you stopped; play a column in order in the current tiles; items watched to the end move to Watched, and you delete them yourself)
- **📊 Stats**: how much you watched and heard each channel, recorded apart from the watch history and shown in the library. Auto play and 🎲 favor the channels you watch most. You can delete it all at any time
- **📃 Playlists**: edit named lists of streams (up to 30, names up to 100 characters; an empty “My list” is there to start with) as a single column in “📃 Playlists” in the library (“+ New”, “▦ From current tiles”, the add box for URLs, 📃 in “ℹ️ Tile info” and lists, drag ⠿ to reorder, rename what each tile shows). Two ways to play: “▶ Play in order” fills the current tiles from the top and puts the next one in each tile that finishes; “👥 All at once as a collab” lays out all of them and plays the archives in step (up to 200; people who don’t fit in the tiles wait in the side columns and can be swapped in at the same moment). “Choose a tile” puts what you selected, or a playlist, into one tile; in a tile that is already playing, they wait and play in order after it (reorder or remove them from “Next N” on the tile bar). Collab play playlists also keep the layout, the reference video and each video’s offset, and offsets you fix in the collab strip while playing are written back. “🔗 Share” lets you pass it on (see “🔗 Share / 📥 Import” below). Rows show the title and channel (fetched right after adding) and badges for live, upcoming and unavailable (deleted, private or members-only) videos. “▶ Play in order” marks videos played to the end with ✓ and continues from there next time, and “▶ From here” on a row plays from that row. Collab play playlists remember where you were and continue in step next time. ⧉ duplicates a playlist, and a row deleted with ✕ can be brought back with “Undo”. Pasting a YouTube playlist URL adds its videos at once. Paste what you received into “📥 Import”, where you can also write what you want to watch and copy a request for an AI chat such as Claude to build it
- **🔗 Share / 📥 Import**: two sides of one screen (switch at the top; 🔗 on the top bar opens it). “Browse shared sets” at the top right opens the Hakomado site, where you can find sets other people have posted (also on the start screen). Pick the current tiles (a viewing set) or a playlist and turn it into one of three forms, depending on who you give it to: **🖼 Image** (thumbnails filling the image in the layout's shape, with the name on top; others open it from the link in the post. With “Show the share QR”, a QR is drawn in the bottom right too; it holds the same link as below, so a phone camera opens it on YouTube (the name is in the ALT text); you can also add an author name and draw the channel name on each tile, and copy ALT text for X; “𝕏 Post” opens the X post screen with the image, the name and the link filled in — you press Post yourself, and it asks for access to x.com the first time), **🌐 Link** (`https://www.youtube.com/watch_videos?video_ids=ID,ID,…&hkl=<layout>&hks=<offsets>&hkt=<Twitch tiles>&hakomado=0`, up to 16 (collab play sets and “Play in order in one tile” up to 200); Twitch channel and VOD tiles go in too (`hkt=`; the temporary YouTube playlist shows only the YouTube videos). To keep it short, it holds no name (YouTube shows it as an untitled list). Send it directly, such as in a DM: with Hakomado it opens the same arrangement, without it, a temporary YouTube playlist) or **📝 Text** (one per line, with everything: the name, collab play, layout, offsets and tile names; also for 17 or more). “📮 Post to the site” opens the post screen of the Hakomado site with this set filled in (sign in and post it yourself). Paste what you receive into “📥 Import” (drop images too, or just press Ctrl+V anywhere): it shows what was read and lets you “▦ Lay out in tiles” or “📃 Save as playlist”. Codes (`#Hakomado …`) and older import links can be read too. Opening a shared link, or a set from the Hakomado site, skips this screen and starts playing right away (☰ on the top bar shows the collab strip). Playlist links made by an AI chat land here
- **Left/right, volume and delay**: a tile's row in the 🎚 volume mixer makes that tile heard from the left, center or right (to tell two views of a collab apart; for headphones) and changes its volume (0–200%). On a live stream, "Audio delay" in 🎚 delays only that tile's audio (the picture stays as it is), for a collab whose voices come earlier than the other tiles
- **Volume mixer**: 🎚 Volume mixer on the remote (V key) lists the tiles side by side so you can turn each tile's audio on or off and change its left/right and volume (turning all tiles on or off is here too). A bar on each row shows how loud each tile sounds right now. Turn on “Even out how loud tiles sound” (the top button) and streamers whose voices are louder or quieter than others sound as if they came from one stream (that even loudness is 100% on each tile). The “All tiles” row’s volume turns everything up or down while keeping the balance. Pick a main tile with ★ to turn the other tiles down together (30% at first). Double-click a slider to put it back to its default, or press “Reset” at the bottom to put volumes and left/right back to their defaults all at once (which tiles play audio, the ★ and “Even out how loud tiles sound” stay as they are)
- **👥 Collab play**: plays the archives of each perspective of a collab stream aligned to when they were actually streamed. Open a collab play, 🎬 watch-along or 🎵 same-song set (from the Hakomado site, a share link, a code or a playlist) and it starts playing already in sync; the strip at the bottom has ⏸, the seek knob, ★ highlights, speed and sound. “👥 Collab play” on the top bar can always be pressed; turning it on opens the strip at the bottom (if there are no archives to line up yet, it tells you so). You can also select archives in the library and press “Open as a collab” to load them into empty tiles and start right away. Tiles you lay out yourself are grouped automatically only when they are clearly archives of the same collab (streamed at the same time, with titles that mention each other's names, the same hashtag or the same project name); put the others into groups in the strip. Set a group to “📎 Group play” in the strip to pause, play and rewind just the tiles in that group together, each from where it is, without lining them up (for example, to rewind a few of them to catch up on what you missed while away).
  You can fix the offsets, reference and groups in the strip (compare 〰 waveforms, use ✨ auto-correct, or edit a row's number; for a 🎬 watch-along, press “🎬 Get ready” to set where the shared video (a movie, etc.) starts in each tile, then “③ Ready” lines up every tile and waits, and “▶ Play” starts them together). Sets, codes and playlists open with the strip's 🔒 edit lock on, so press 🔒 to unlock before editing. 〰 waveforms also open the archives in your tiles off screen to check them, so they use more data while they run
- **URL tiles and file tiles**: enter the URL of a page on a video site other than YouTube in an empty tile, and the page goes into the tile with its video filling it (URL tile; the first time for each site, access to that site is requested; if you are signed in to the site in the browser, you stay signed in inside the tile). Drop a video file from your computer on a tile to play it there (file tile). Both get volume and left/right in the 🎚 Volume mixer. Allowed sites can be removed under ⚙ Settings › General, "Sites allowed for URL tiles"
- **Screenshots**: 📷 on the top bar captures all the tiles, saves a PNG and copies it to the clipboard (danmaku and captions included). <kbd>P</kbd> (📷 on a tile bar) captures only the tile you are watching at the quality it is playing, and <kbd>Shift</kbd>+<kbd>P</kbd> raises it to the highest quality first. <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>S</kbd> captures the screen as it is. Choose a folder to save to under ⚙ Settings › General, "Where screenshots are saved" (otherwise your Downloads folder)
- **◲ Small window**: ◲ on the top bar shows the tiles in a small window that stays on top of other apps (to watch streams in a corner while a Blu-ray or the like plays full screen). It starts once you share this tab in Chrome's prompt; press it again to stop. Control the tiles in this tab
- **Network meter**: the half circle left of 🔔 on the top bar shows the bandwidth Hakomado is using now. Press it to see the record for the last hour, 24 hours or 7 days as a graph. Set a bandwidth limit in ⚙ Settings › Network, and YouTube tiles other than ★ drop in quality as it gets close (the limit is counted for each multiview tab)
- **Hakomado PR**: now and then plays the developer's videos in empty tiles and in tiles that played to the end (marked “Hakomado PR”)
- **ℹ️ Tile info**: lists each tile's type (live, upcoming, archive, video), channel and title, stream times or publish date, current viewers, views, position and whether it can be played as a collab (<kbd>I</kbd>). The mark before each channel name (＋ ✓ 📌 ⏭) shows whether the channel is in your channels, and ＋ adds it. Each row also has ≋ danmaku, 🔖 watch later, 📃 playlists, subscribe, 👍 like and ✕ close, and clicking a title opens it on YouTube (Twitch tiles open on Twitch)
- **Right-click to add**: right-click a link to a YouTube video or stream, its thumbnail, or a watch page (or, while the experimental Twitch feature is on, a Twitch channel, VOD or clip link or page), and choose "Add to an empty Hakomado tile" to put it in an empty tile of the open multi-view page (a tile is added if none is empty; a new tab opens if the page is not open). Set ⚙ Settings › General › "Right-click menu" to "Add to Watch later" or "Both" to get "Add to Hakomado Watch later" on links to YouTube videos and their thumbnails, which adds it to 🔖 Watch later without opening the page
- **Twitch** (experimental; on from the start. If you turn off "Support Twitch too" under Settings › Experimental, Twitch URLs open as URL tiles like any other site): Twitch channels (`twitch.tv/name`), VODs (`twitch.tv/videos/number`) and clips (`clips.twitch.tv/name`) can go in tiles too. VODs have danmaku and chat as well. Adding channels, live detection, auto play, collab play, speed, left/right audio, danmaku and sharing work much like YouTube tiles (access to twitch.tv is requested the first time you use it). Stretch view, 👍 like and subscribe, viewer and view counts, and upcoming streams are not available on Twitch tiles
- **Japanese / English**: follows the browser language (can be fixed in settings)

## Requirements

- Google Chrome / Microsoft Edge 128 or later (Manifest V3)

## Install

### From the Chrome Web Store (recommended)

Open [Hakomado on the Chrome Web Store](https://chromewebstore.google.com/detail/bhmbchggpdficakjfllkmfkpbdpddomp) and press "Add to Chrome".
It is unlisted, so it does not show up in store search (use this link). The browser installs new versions automatically.

### From a zip (developer mode)

New versions come out on the GitHub releases first (the store follows with the same version after review).

1. Download `hakomado-x.y.z.zip` from the [releases page](https://github.com/contee213/hakomado/releases/latest) and extract it
2. Open `chrome://extensions` in Chrome (`edge://extensions` in Edge)
3. Turn on "Developer mode" at the top right
4. Click "Load unpacked" and choose the extracted folder (the one with `manifest.json` in it)
5. Click the Hakomado icon in the toolbar (pin it from the puzzle-piece menu) to open the multi-view page

To update, extract the new zip over the same folder, press "⟳" for the extension on the extensions page, then reload the multi-view page.
The release zip fixes the extension ID to `lhafnnpnfpgogdbapeepkgohemnnifpp`, so even if you extract it to another folder it stays the same extension
and your settings and channels are carried over.

The store version and the zip version are separate extensions with different IDs. To switch, export with ⚙ Settings › "Data", import it in the other one, then remove the old one.

### Hakomado Link (the app for connecting phones)

📱 Watch on phone and 📲 Add from phones, part of the experimental "Connect phones" feature (⚙ Settings › Experimental, off by default), need a small app called Hakomado Link on your computer. It runs on Windows and Mac. The video goes straight from your computer to the phone over your home Wi-Fi, not over the internet.

On Wi-Fi shared with people you don't know, such as a dorm or café, turn on "New phones show nothing until allowed on this PC" on the "⚙ Settings" tab of the 📱 dialog. A phone that scans the QR code shows nothing until you press "Allow" in the list in the 📱 dialog. For 📲 Add from phones, untick every box in the "New people" row of "People and what their phones can do": new people then can't even see the list until you press "Allow" on the 📲 tab.

Hakomado Link is not signed, so Windows and Mac show a warning the first time you open it. Open it as follows. The same steps appear under the description when you turn on "Connect phones" in ⚙ Settings › Experimental, and any time on the "？ Troubleshooting" tab of the 📱 dialog. "Download the app" there downloads the right file for your computer right away. The steps on screen are kept short, so the details are here.

**Windows**

1. Download `hakomado-link.exe` from the [Hakomado Link release page](https://github.com/contee213/hakomado/releases/tag/link-v0.2.0) (if Chrome blocks the download, choose to keep it in the downloads list)
2. Double-click the downloaded `hakomado-link.exe` (it installs itself in a fixed place on your computer. You can delete the downloaded file afterwards)
3. If "Windows protected your PC" appears, click "More info" → "Run anyway" (it appears because the app is not signed)
4. If "Windows Security Alert" appears, click "Allow access" (this is the firewall prompt for connections from the phone)
5. Go back to the multi-view page (it checks the installation automatically, and the 📱 dialog goes back to "Start". If nothing changes, click "Try again")

On a PC with Windows "Smart App Control" turned on, apps that are not signed cannot be opened.

**Mac**

1. Download the ZIP for your Mac from the [Hakomado Link release page](https://github.com/contee213/hakomado/releases/tag/link-v0.2.0) (`hakomado-link-mac-apple-silicon.zip` for Apple silicon, `hakomado-link-mac-intel.zip` for Intel. Apple menu › "About This Mac" shows "Chip" or "Processor". If Chrome blocks the download, choose to keep it in the downloads list)
2. Double-click the ZIP to extract it, then double-click `hakomado-link` (it installs itself in the "Hakomado Link" folder in the Applications folder of your home folder. You can delete the downloaded files afterwards)
3. If it says the app cannot be opened, click "Done", then go to System Settings › Privacy & Security and click "Open Anyway" (this happens because the app is not signed. "Open Anyway" is under Security and is available for about an hour after you try to open the app)
4. Enter your password and click "OK"
5. If asked whether to accept incoming network connections, click "Allow", then go back to the multi-view page (if nothing changes, click "Try again" in the 📱 dialog)

**If the page does not open on the phone**

The same steps are on the "？ Troubleshooting" tab of the 📱 dialog.

1. Connect the phone to the same Wi-Fi as your computer (a guest Wi-Fi or mobile data cannot reach your computer)
2. If scanning the QR code does not open the page, click "Not working? Try another URL" in the 📱 dialog and scan the new QR code (it switches to a URL with the IP address, for phones that cannot find the computer by name)
3. Windows: if you closed the firewall prompt ("Windows Security Alert") without allowing access, connections to Hakomado Link are blocked and Windows does not ask again. Allow it as follows
   1. Search for "firewall" in the Start menu and open "Windows Defender Firewall"
   2. Click "Allow an app or feature through Windows Defender Firewall" on the left
   3. Click "Change settings" (click "Yes" if asked for permission), check "Private" on the "Hakomado Link" or "hakomado-link.exe" row, and click "OK" (if there are several rows, check all of them)
   4. If it is not in the list, click "Allow another app" → "Browse", enter `%LOCALAPPDATA%\Programs\Hakomado Link\hakomado-link.exe` as the file name, click "Open" → "Add", then check it as above
   5. If it still does not open, go to Settings › Network & internet › Wi-Fi › your Wi-Fi's "properties", and set "Network profile type" to "Private network" (on a public network, the "Private" permission does not apply)
4. Mac: if System Settings › Network › Firewall is on, click "Options", allow connections for "hakomado-link" in the list, and click "OK" ("Options" can be clicked only when the firewall is on)
5. On the phone, scan the QR code again

**Updating**

When a new version is out, the 📱 dialog says "A new version of Hakomado Link (x.y.z) is available". Download it with "Download the app" and open it in the same way to replace the installed one (the current version keeps working).

**Removing** (the same steps are on the "？ Troubleshooting" tab)

- Windows: in Settings › Apps › Installed apps, click "…" next to "Hakomado Link", then "Uninstall"
- Mac: open `hakomado-link` in the "Hakomado Link" folder in the Applications folder of your home folder, and answer "Yes" when asked whether to remove it

## Quick start

1. Open the multi-view page with the Hakomado icon in the toolbar
2. Press "Auto play" at the top to lay out the channels that are live
3. To pick yourself, paste a URL / video ID / `@handle` into an empty tile, or use "📺 Pick from channels" for live streams and "📚 Pick from library" for past ones
4. Switch which tile plays audio with 🎧 on the tile bar or the number keys (`1`–`9`)
5. Change the arrangement from "▦ Layout" at the top

For more controls and keys, open the ? button (help; the `?` key works too) at the top right. The tour shown the first time you open it after installing can be replayed from there too. Settings are under "⚙".
If you encounter a problem, check the error record under the ? button (Help) at the top right → "Report a problem" and report it with "Report on GitHub" or "Copy" (the record is stored only on your computer and is never sent automatically).

> [!TIP]
> - If a channel you want isn't listed, add it on the "➕ Add" tab of the "📺 Channels" window
> - To show only certain channels, pick them up with 📌 and set "Auto play channels" in ⚙ Settings to "Pickup (📌) only"
> - To watch more than 16, open another one in a separate window (auto play skips streams shown in another tab)

## Channel packs

Hakomado's default data covers Hololive channels only. Channels of other groups can be added from a "channel pack" made by someone else (on the "➕ Add" tab of "📺 Channels"). A pack you were given can be imported under "File / URL" from a URL, pasted contents or a file. Its channels are added to your channel list (channels you already have only get the labels) with labels such as the agency and generation. On the "🏷 Organize" tab you can filter by label to delete many at once, or export the selected channels with their labels as a pack.

"Groups" on the "➕ Add" tab lists the packs collected in this repository's [`packs/`](packs/) folder so you can add one with a click (packs in the list are unofficial and submitted by users). Packs you add from the list (and the built-in hololive channels) are auto-updated: when the pack's author adds channels, they reach your list within a day (channels you deleted are not added back; untick "Auto-update" on the row to keep the list as it is, and use "Update (N)" to add the new ones). New packs and updates are welcome as PRs; see [`packs/README.md`](packs/README.md) (in Japanese).

A pack is a JSON file like the one below. Besides submitting it to `packs/`, you can put it on GitHub (raw), Gist or elsewhere and share the URL.

```json
{
  "app": "hakomado",
  "type": "channels",
  "name": "Pack name (shown in the pack list and as a label, up to 50 characters)",
  "author": "Who made it (optional)",
  "updated": "2026-11-21",
  "channels": [
    {
      "channelId": "UCxxxxxxxxxxxxxxxxxxxxxx",
      "name": "Name shown in the channel list",
      "handle": "@xxxx",
      "labels": ["Labels to add (optional, up to 10, 50 characters each)"],
      "labelPaths": [["Parent label", "Child label"], ["Label without a parent"]],
      "group": "Group name (optional; without labels, the pack name and this become the labels)",
      "icon": "https://yt3.googleusercontent.com/... (optional)"
    }
  ]
}
```

- `app`, `type`, `channels` and each channel's `channelId` (24 characters starting with `UC`) are required
- Up to 1,000 channels per pack and 2 MB per file
- `icon` is used only for YouTube images (`yt3.ggpht.com`, `yt3.googleusercontent.com`, `i.ytimg.com`). Missing icons are fetched little by little when you open the channel list
- With `labelPaths` (optional, up to 10), labels are added with their parents (`[parent, child]` or `[label]`; two levels at most). Older versions of Hakomado ignore `labelPaths` and use `labels`, so when you write `labelPaths`, list the same names in `labels` too (exported packs already do this)
- Without `labelPaths`, `labels` are added. Without either, the pack name and, inside it, `group` are added (just one if they are the same). An existing label with the same name under the same parent (ignoring case) is reused
- The contents are read as data only; unknown fields and values of the wrong shape are not imported

## Permissions and privacy

| Permission | Used for |
|---|---|
| `storage` | Saving settings, tile contents, channels, watch history, stats, playlists and more in the browser |
| `unlimitedStorage` | Lets 🔖 Watch later hold any number of items, and keeps watch history from being evicted when disk space is low |
| `declarativeNetRequestWithHostAccess` | The header changes described below, and redirecting shared links (`watch_videos?…&hakomado=`) to the multiview screen |
| `contextMenus` | The right-click menu items "Add to an empty Hakomado tile" and "Add to Hakomado Watch later" |
| `scripting` | Puts the share image into the X post screen opened by "𝕏 Post". Shows a short notice at the bottom of the page where you chose "Add to Hakomado Watch later" from the right-click menu (the page is not read). Registers the scripts that run inside tiles for sites allowed for URL tiles and for Twitch's embedded player and chat (only while twitch.tv is allowed). Also registers scripts for the STPR schedule and for the Hakomado site's 🔖 Watch later button, only while you allow those sites |
| `activeTab` | Captures the multiview tab only when you press the keyboard shortcut (Alt+Shift+S by default). Shows the notice above only in the tab where you chose "Add to Hakomado Watch later" |
| `cookies` | Makes copies of the cookies of sites allowed for URL tiles, visible only inside the multiview page's tiles (so you stay signed in inside the tile if you are signed in in the browser) |
| `alarms`, `offscreen` | Only when "Keep checking for new videos while the multiview page is closed" is on in Settings › Checking for new posts: wakes up once a minute while the screen is closed to check for new videos, and reads the fetched RSS feeds in a hidden page (off by default) |
| `https://www.youtube.com/*` | Showing watch pages and live chat in tiles, getting channel info and live status |
| `https://hakomado.contee.net/*` (optional) | Lets "🔖 Watch later" on the page of a collab or "▶ Play in order" set on the Hakomado site add and remove the set right on the page (this stays inside your browser; asked for only when you press "Add directly on the site" on the page that "🔖 Watch later" opens. Without it, the set is added on that page) |
| `https://x.com/*` (optional) | Puts the share image into the post screen opened by "𝕏 Post" (asked for only the first time you press it) |
| `https://*.twitch.tv/*` (optional) | Twitch tiles and channels (the experimental "Support Twitch too" setting; asked for only when you first put a Twitch URL in a tile or add a Twitch channel) |
| `identity` (optional) | Opens Twitch's sign-in page to read your Twitch follows (asked for only when you press “Sign in to Twitch and pick” on the “➕ Add” tab) |
| `nativeMessaging` (optional) | Talks to Hakomado Link on this PC for 📱 Watch on phone and 📲 Add from phones (the experimental “Connect phones”; asked for only the first time you press “Start” or turn on “Let phones add videos”) |
| `https://schedule.hololive.tv/*` (optional) | Getting the hololive stream schedule (asked for only when you add that group in the first-run tour or on the “➕ Add” tab, or restore the initial channels to an empty list; on the “➕ Add” tab, the channels are added even if you don’t allow it) |
| `https://www.nijisanji.jp/*` (optional) | Getting the NIJISANJI live schedule (asked for only when you add that group in the first-run tour or on the “➕ Add” tab; on the “➕ Add” tab, the channels are added even if you don’t allow it) |
| `https://www.vspo-schedule.com/*` (optional) | Getting the VSPO! stream schedule (an unofficial fan site; asked for only when you add that group in the first-run tour or on the “➕ Add” tab; on the “➕ Add” tab, the channels are added even if you don’t allow it) |
| `https://schedule.stpr.com/*` (optional) | Getting the official STPR stream schedule (asked for only when you add that group in the first-run tour or on the “➕ Add” tab; on the “➕ Add” tab, the channels are added even if you don’t allow it) |
| `https://schedule-share-json.s3.ap-northeast-1.amazonaws.com/*` (optional) | Where schedule.stpr.com keeps its data. Kept so that people who allowed it in 0.4.0 can keep reading the schedule; never asked for anymore |
| `https://*/*` (optional) | URL tiles. Nothing is asked at install; only the domain of the site whose URL you put in a tile is asked for at that time (removing it under ⚙ Settings › General, "Sites allowed for URL tiles" releases it) |

- Besides YouTube (`www.youtube.com`, and `i.ytimg.com`, `yt3.ggpht.com` and `yt3.googleusercontent.com` for images), the schedule sites, Twitch (`player.twitch.tv`, `clips.twitch.tv`, `www.twitch.tv`, `gql.twitch.tv` and `static-cdn.jtvnw.net` for images; only when you use Twitch tiles or channels; when you press “Sign in to Twitch and pick”, also Twitch's official API at `id.twitch.tv` and `api.twitch.tv` to read your follows) and the sites you put in URL tiles (only shown in the tile), it only connects to GitHub to check for new versions (`api.github.com`; not in the store version), to the pack list and its packs when you open "Groups" on the "➕ Add" tab, pick another group in the first-run tour, or about once a day to auto-update the packs you added (`raw.githubusercontent.com`), to pack URLs and dragged image URLs you enter, and, while you use 📱 Watch on phone or 📲 Add from phones, to phones on the same Wi-Fi (through Hakomado Link on this PC, only within your home network, not over the internet). X (`x.com`), GitHub (`github.com`) and the Hakomado site are only opened in a new tab, for example with a post or report screen, when you press the button; the extension itself does not connect to them. No data is sent to any other server. See the [privacy policy](docs/privacy.md) for details
- Requests to YouTube use the browser's cookies (your sign-in). This is needed to show members-only streams and, in auto play, to check whether you can watch them
- YouTube watch pages and live chat forbid embedding in other pages with the `X-Frame-Options` header, so a rule that removes this header
  (a declarativeNetRequest session rule) is registered **only for the multi-view page's tab**.
  For sites allowed for URL tiles and for Twitch's embedded player and chat (only while twitch.tv is allowed), it likewise removes `X-Frame-Options`
  and a `Content-Security-Policy` that contains only the embedding rule (`frame-ancestors`) (a CSP with XSS protections is never removed).
  If you allowed the STPR schedule, `X-Frame-Options` and cookie headers are also removed, only for the hidden frame that reads `https://schedule.stpr.com/robots.txt`.
  Other headers are left as they are, and the rules are removed when the tab closes or moves to another page
- Cookie copies for URL tiles are made without changing the original cookies, and their contents are neither stored nor sent. They are removed when every multi-view page is closed
- Scripts and CSS that run inside the YouTube pages in the tiles only work inside tiles of the multi-view page, whose URLs carry `hakomado=1`.
  They don't affect normal YouTube browsing

## Limitations

- More tiles means more load. Adjust the number of tiles to your PC (the max tiles for auto play can be changed in settings)
- For the initial data channels, surprise streams that aren't on the schedule site may not show as "Live"
- For archives (after a stream ends), YouTube's chat replay is shown as danmaku and in the chat panel. Streams without a chat replay (e.g. chat was turned off) show nothing
- The initial data channels reflect information as of November 2026
- Only Japanese and English are available. Other browser languages are shown in English

## Disclaimer

- This is an unofficial tool made by an individual. It is not affiliated with YouTube / Google or with the operators of the channels included as initial data,
  so please do not contact them about it
- It is provided "as is", without warranty of any kind
- The developer is not liable for any damage arising from using or being unable to use this tool
  (including restrictions or suspension of your account, data loss, load on your PC or network, or missed streams)
- Check the YouTube Terms of Service and guidelines, and use it at your own risk
- Some features may stop working without notice when YouTube or the schedule site changes its pages. Fixes or support are not promised

## License

All rights reserved. You may install and use Hakomado for your own use, but you may not copy, modify or distribute its code. See [LICENSE](LICENSE).

The QR code components (jsQR: Apache License 2.0, qrcode-generator: MIT License) are licensed under their own terms.

The font used for share image titles, [M PLUS Rounded 1c](https://fonts.google.com/specimen/M+PLUS+Rounded+1c), is licensed under the [SIL Open Font License 1.1](https://openfontlicense.org/) (the full text is in `fonts/OFL.txt` in the release zip).

Channel names and icons (URLs to images on YouTube) in the initial data belong to each channel / rights holder.
