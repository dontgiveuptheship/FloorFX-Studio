# Floor FX — floor-projection overlay for Pureplay

© 2026 Josh Grund · Free for personal and noncommercial use under the PolyForm Noncommercial License 1.0.0 (see `LICENSE.md`). Selling it or using it commercially requires permission. Not affiliated with or endorsed by Pureplay, ProTee or OBS.

Floor FX projects onto the turf around your hitting mat:
- **Shot tracers** and **shot stats**: speed, launch, spin, carry, total, distance left.
- **Info box**: distance to pin, plays-like yardage (elevation plus rough/bunker penalties), club suggestion.
- **Real-scale putting line**: rolling arrows at true ball speed, MPH markers, uphill/downhill adjustment, speed in MPH from a stimp chart.
- **Hitting box** that flashes while waiting for the ball and turns solid when ready.
- **Funny animations and sounds** (plus your own recordings) for every kind of shot, in an **adult** and a **kid** version.
- **Floor FX Studio**: change everything with buttons and sliders, no code.


## Pureplay Accessory API terms
Floor FX uses the Pureplay Accessory API and follows the [Pureplay Accessory API Terms](https://github.com/PureplayGolf/Pureplay-Accessory/blob/main/TERMS.md):
- It's a free app for players. Using it for a business (a commercial bay, bar or venue) needs written OK from Pureplay Golf (legal@pureplaygolf.com) as well as from me.
- It only connects after you approve it in Pureplay's pairing prompt and only uses what the API offers. It never plays shots or changes launch data (the optional auto-club switch uses Pureplay's own club command, only when you turn it on).
- What it does with your data: see `PRIVACY.md`.
- At Pureplay's request, nothing in Floor FX learns from players' putts: green-speed learning and the automatic cup-height correction are switched off and can't be turned on (a hand-set green speed correction still works).
- The game picture on the floor starts off until Pureplay confirms screen captures are fine.
- Floor FX works with Pureplay but isn't made, approved or endorsed by Pureplay Golf.

## Get started
1. Read **`SETUP-GUIDE.pdf`** (or `SETUP-GUIDE.html`). It walks through every step with pictures.
2. Quick version: unzip to a permanent folder → open **`Floor FX Studio.html`** in Chrome or Edge → **Connect Floor FX folder** → add a Browser source in OBS with the address from Studio → **OBS & Pureplay** → send OBS to the projector → approve "Floor FX Overlay" in Pureplay.

## What's in the folder
| File / folder | What it is |
|---|---|
| `floorfx.html` | The overlay that OBS shows on the projector |
| `Floor FX Studio.html` | The settings app (open in Chrome or Edge) |
| `settings.js` | Your settings. Created by Studio; don't edit by hand |
| `SETUP-GUIDE.pdf / .html` | Step-by-step setup with pictures |
| `START HERE.txt` | The short version |
| `custom/` | Your own sounds, pictures, GIFs, videos and fonts (Studio copies them here) |
| `backups/` | A copy of your settings each time Studio saves |
| `clips/` | Optional: drop-in video clips for specific shots (advanced) |
| `LICENSE.md` | License and permissions |

**Sound rules for your own clips:** only one plays at a time (a new one waits silently if a clip is still playing), and the same clip never plays twice in a row. If the only clip for a moment is the one that just played, you get silence.

## v49: Putt learning switched off (Pureplay's request)
- At Pureplay's request, green-speed learning and the automatic cup-height correction are switched off for everyone and can't be turned on. Anything older versions learned is deleted. You can still set a green speed correction by hand (Putting → Step 2b).

## v48: Plays-like putting is back
- Pureplay confirmed that `elevationToPinM` (the cup's height above the ball, in meters, positive = uphill) is open to every app. It's sent on `lie.changed` when each shot is set up and when the ball stops, and in the snapshot. Floor FX already reads it, so **uphill/downhill plays-like is On again** (turned back on once for everyone; turn it off in Studio → Putting → ⛰ Plays-like if you prefer).
- Exact pin and ball positions stay restricted to apps Pureplay approves. Floor FX doesn't need them for plays-like.

## v47: 💡 Room lights (Govee, WLED, Hue, Home Assistant, webhook)
- Your light strips react to the game: pulse gold on a birdie, rainbow on an eagle or ace, blue waves for water, sand for bunkers, red flashes for OB and big numbers, green on a made putt, and (optional) red/green ball-ready lights.
- New Studio page **💡 Lights**: connect, pick your light type (Govee has a "Find my Govee lights" button), set the resting color, and choose the effect, colors, times and length for each moment, with ▶ test buttons.
- A small helper program does the talking to the lights: the **lights** folder → `floorfx-lights.py`. Run it on a Raspberry Pi (`bash install-on-raspberry-pi.sh` makes it start by itself) or on the sim PC ("Start Floor FX Lights.bat", needs Python 3). It stays on your home network and needs nothing else installed.

## v46: Animations on top
- New switch in Studio → Hitting box & layout: **Animations play over everything**. Confetti, fireworks, rain clouds, rings, Clean-style scenes and other floor effects draw on top of the info box, player tab, logo and score strip instead of underneath. The hitting box and the putting ball spot always stay dark. Off by default.

## v45: Second-screen extras + plays-like off for now
- **⛰ Plays-like is Off by default.** Pureplay's December 10 build stopped sending reliable cup height, so putts are now read at their real distance and the plays-like numbers are hidden. Turn it back on in Studio → Putting → ⛰ Plays-like once Pureplay restores the data.
- **🗺 Putting map on the floor:** Studio → Putting → Game picture → "Use Pureplay's second-screen map". Capture the second screen in OBS (named "Pureplay Putting Map"). It shows under your putt line while you putt.
- **📐 Line it up:** crop, turn and stretch that capture from Studio, live in OBS.
- **🧾 Score strip by the ball** (Studio → Hitting box & layout): hole strokes, putts, round score to par and last shot for whoever is up. Works in Classic and Clean.
- **🎛 Floor FX Remote** (floorfx-remote.html, Studio → 🎛 Remote): big touch buttons for Classic/Clean style, heckle clips, all sound, logo, score strip, game picture, walkout songs on demand, and putt-speed stats (how often you hit the called speed, made putts, firm/soft). Runs on Pureplay's second screen, any monitor, or as an OBS dock. It talks to Floor FX through OBS's WebSocket server.

## v42: Cup height fix, part 2
- **Fixed:** v41 ignored Pureplay's cup height whenever the "ball at rest" message arrived before the "shot finished" message, which made putts flat again. Now the height only counts as old once the ball is hit again.
- Pureplay's value is the cup height minus the ball height (positive = uphill), so Floor FX uses it as sent. Studio can still flip it if needed.
- The cup height is also picked up from any other game message that carries it.
- The problem log now records the cup height Pureplay sends with every lie (as a `LIE` line).

## v41: Cup height fix for Pureplay build 20261210
- **Cause:** Pureplay's December 10 build (20261210-1108) stopped sending positions. Pin, ball location and shot start/end all come through empty, so Floor FX could no longer work out the cup height and every putt played flat.
- **Fix:** Floor FX now uses the new `elevationToPinM` value Pureplay sends with each lie. Over the first few putts it checks which way that number points against the green's uphill/downhill slope, and flips it if needed. Studio → Putting → Uphill / downhill rule → **Cup height from the game** lets you force it (Automatic / As sent / Flipped).
- Older Pureplay builds that still send positions keep working exactly as before.

## v39: ✨ Clean style (a second look)
- New Studio page: **✨ Clean style**. One switch changes the whole floor to a dark, simple look in one glowing color:
  - faint topo lines
  - a dashed aim line
  - a glowing shot line with ball speed
  - big carry/total numbers in the corner
  - clean full-floor scenes for water, bunker, out of bounds, scores (birdie/eagle/bogey…), slice/hook, new hole and player turns
  - a clean putt line with target ring and speed
- Putting math, hitting box and ball lock, sounds, walkout songs, logo, game picture and the problem log all keep working the same.
- Pick the glow color, turn each piece on or off, move and turn the corner numbers, and choose which scores get a scene.
- Want both looks? Add `?style=clean` (or `?style=classic`) to an OBS browser source's path, and that source always uses that look.

## v38: Walkout songs
- New card: Studio → Sounds → **🎵 Walkout songs**. Add a player by their Pureplay name (capitals don't matter), pick their song, choose where in the song to start, how long to play, and words to show under their name.
- Plays on the first time they're up this round, every hole when they step up on the tee, or every turn.
- Fades out when they hit, or when the next player is up. Your other sound clips stay quiet while it plays. Players without a song hear nothing.
- Also: the hidden problem-log recorder in Studio can no longer play sound clips on your computer.

## v37: Putt line timing + cup height fix
- New card: Studio → Putting → **Putt line and animations**:
  - **Wait for animations to finish:** the putt line appears only once the animation is done (it draws itself out fresh). If an animation starts while the line is up, the line fades out. Pause after the animation is adjustable.
  - **Clear the putt line after the putt:** keep it until the next shot (as before), or clear it 0, 1, 2 or 4 seconds after the ball stops.
- **Fixed: putts playing the same as their distance (no uphill/downhill).** Two causes are now handled:
  - Pureplay sending positions as {x, y, z} instead of [x, y, z].
  - A pin height sitting well above or below the green surface. Floor FX now learns any steady offset from balls that stop near the cup, usually within the first couple of holes.
- The info box and problem log say exactly why when the cup height can't be used.

## v36: Your sim logo on the floor
- New card: Studio → Hitting box & layout → **🏷 My sim logo**. Pick your logo picture, then drag it on the layout map or choose a corner. You can also turn it, resize it, and set its brightness.
- It fades out while an animation plays (banners, scoreboards, video clips, your own animations) and while you're on the green. It comes back for every full swing.
- If your logo has a black background, turn on **My logo has a black background** so the black disappears on the floor.

## v35: Game picture only while putting
- Floor FX now checks every 2 seconds that OBS is really showing or hiding the capture the way it should, and corrects it. A missed command, the Studio test, or a click on the eye icon can't leave it showing anymore.
- The capture is found even inside an OBS group, and the name match ignores capitals and extra spaces.
- The problem log records which OBS scene the capture was found in.

## v34: Game picture fix
- **Fixed: the game picture showed in Studio's Test but not during play.** OBS loads the overlay as a page where the browser's built-in password tool isn't available, so Floor FX couldn't log in to OBS. Floor FX now works out the OBS password itself.
- Rotating the game picture: in OBS, right-click the capture → Transform → Rotate 90°, or Edit Transform… → Rotation for any angle.

## v33: Game picture on the floor (putting)
- New option in Studio → Putting → **🎥 Game picture on the floor**: puts Pureplay's own green picture on your floor while you putt.
- Pureplay's API sends only numbers, not pictures. So the picture comes from an OBS Window/Game Capture of Pureplay placed **under** the Floor FX source. Floor FX switches it on and off through OBS's built-in WebSocket server (OBS 28+).
- Choose when: while putting, whenever the ball is on the green, or all the time. While it shows, Floor FX's own ground and stripes step aside so the game shows through, and the ball spot stays black.
- **Test** button in Studio shows it for 8 seconds so you can line it up.
- Off by default. Nothing changes until you turn it on.

## v32: Stability fix (stuck putting screen)
- **One bad piece of game data can't freeze the floor anymore.** Each part of handling a game event now runs on its own. Before, one unexpected value could stop a shot from registering, and the floor stayed on the last putt.
- **If drawing fails, the floor keeps running.** The error is written to the problem log instead.
- **Connection watchdog.** If Pureplay sends nothing for 30 s, Floor FX asks it for the current state. After 90 s of silence it reconnects by itself (no re-pairing). A connection that went quiet used to freeze the floor until the OBS source was refreshed.
- After a reconnect or a settings reload, putts use the same distance check as normal shots.
- Any error is now written into the problem log as an `FFX ERROR` line, so a report shows exactly what broke.
- No settings changed.

## v31
- **Divots built from photos** when ground photos are present (your own pictures, or a `ground/` folder with tee/fairway/…/waste.jpg). Otherwise the drawn divots are used. Tile size can now be set for any ground picture.

## v30: Real-looking ground + divots
- **Ground under the ball** (Fonts, colors & size): the floor shows the lie you're hitting from: tee box, fairway, fringe, rough, deep rough, sand, putting green or waste area. It changes with every shot and fades between them.
  - The built-in textures are drawn at real size for your floor: mowing stripes, grass blades, raked sand, tee-box scars.
  - You can swap any of them for your own photo (tile it by feet or stretch it).
  - Settings: strength, follow the target direction, putting green while putting, and an optional "show inside the hitting box". It's off by default so the ball area stays dark.
- **Divots:** iron, wedge and hybrid shots leave a divot where the ball was, and the turf flies forward. Bunker shots leave a sand splash. Size, flying turf, sand splash and "leave the turf until the hole is over" are all adjustable. Divots inside the hitting box disappear when the next ball is set up.
- Preview buttons for every lie and divot type.

## v29
- **MPH marker numbers can be turned:** Putting → What shows on the putt line → "Which way the numbers face" (Normal, 90° either way, upside down, or any angle), so they read the right way from where you stand.

## v28: Left-handed golfers
Pureplay reports each local golfer's handedness (RH / LH / Unknown). Studio → Hitting box & layout → **Left-handed golfers**:
- **Off** (default), **Automatic** (switches whenever a lefty is up and back for righties), or **Always**.
- Mirrors the layout across the target line: the info box, player tab, putt chart, putting spot and putt read, ball spot and animations area move to the other side. The target direction stays the same.
- You can pick a fixed spot for lefties instead of the mirror image. Anything whose mirror image would land on the hitting box stays put.
- Optional: turn the text 180°. "Preview: lefty up / righty up" buttons let you check it.

## v27
- **Hitting box when the ball is detected:** pick the lock color, and choose "Outline only" (default) or "Solid square" with a fill strength (Hitting box & layout → Ball detected?). A filled square shines light on the mat, so lower it if the launch monitor misses balls.
- **My own animations can use built-in sounds** ("Built-in sound with it", e.g. splash + laugh), and a "max height" keeps tall videos clear of the hitting box.

## v26: Email a problem log
Studio → Problem log → **✉ Email this log**: saves the log to Downloads and opens the person's own email app, addressed to jgrund85@gmail.com (changeable under "Send logs to"). The subject and body are filled in, including any problems they marked. They drag the file in and press Send. Earlier logs can be emailed from the same card. Nothing is sent without them pressing Send.

## v25: Studio is easier to find your way around (no change to how Floor FX works)
- **🔎 Find a setting** box at the top left: type "stimp", "black turf", "info box", "my own sound"… and jump straight there.
- **"I want to…" buttons** on the Start page for the most common jobs.
- **Fold-away cards:** click any card title to fold it. Advanced cards start folded (projection tone, club carry, lie penalties, uphill/downhill rule, animations area…), and Studio remembers your choice.
- **Sensible order:**
  - Putting runs 1 · floor size → 2 · stimp → 3 · learn green speed → 4 · uphill/downhill, then what shows on the line.
  - Fonts, colors & size starts with "What are you projecting onto?" and the fairway stripes.
  - My own animations is first on the Animations page.
- Every setting, file and feature is unchanged. Only how the Studio pages are arranged changed.

## v24: Problem log
Floor FX Studio → **🧾 Problem log**. While Studio is open, a hidden, silent copy of the overlay listens to Pureplay and writes everything to `logs/` in the Floor FX folder:
- every message from Pureplay
- what Floor FX worked out: each shot's distance (the game's number and the one used), and each putt read with height, cup rise, plays-like, mph, stimp, game stimp and learned green factor
- connection status

When something looks wrong, click **⚑ Mark it in the log** (optionally with a note), then attach the newest `logs/floorfx-log_….txt` in your chat with Claude and say when it happened.
- Pairing tokens are never written. "Hide player names" swaps names for Player 1/2… (on by default in the public version).
- The newest 20 logs are kept, and each file starts a new part after 4 MB. Without a connected folder, use "⬇ Download log".
- Pureplay asks once to approve "Floor FX Overlay (problem log)".

## v23
- **Long putts showed the wrong distance** (e.g. a 106 ft putt read as 76 ft). Pureplay's "next shot" message can carry a stale distance. Floor FX now checks it against where your last shot actually stopped (the reliable number) and uses that when they differ by more than 5%. It also follows Pureplay when it corrects the distance afterwards, and picks the ball position more strictly for the cup-height reading.
- **Game stimp followed automatically:** when Pureplay reports the course stimp, the chart for that stimp is used, together with what Floor FX has learned for it. You can switch this off in Putting → Step 2.
- **Putt chart on the floor** (Putting → Putt chart on the floor): shows only the current stimp, with the learned correction applied, and highlights your row. You can place it (8 spots or drag it on the layout map), turn it and size it.
- **Putt start line** (Putting → "Which way did my putt start?"): after a putt, a line from the cross shows the start direction with the real angle ("STRAIGHT", "1.2° RIGHT"). It's drawn wider so it's easy to see (adjustable) and can be switched off.
- **Rolling speed arrows on/off:** Putting → "What shows on the putt line" → Rolling speed arrows.
- **Floor type:** Fonts, colors & size → "What are you projecting onto?". One click sets everything for Green turf, Black turf (new: vivid colors, glowing text, stronger fairway stripes) or a dark mat/screen.
- **My own animations** is now the first card on the Animations page. New options: how often it plays, "instead of the built-in animations", turn it (90/180°), and new spots: top/bottom middle, on the putting cross, at the cup.

## v22: Floor FX learns Pureplay's real green speed
Pureplay's greens can roll farther than a real green at the same stimp. Reviewers noticed it too. Floor FX now learns this from your putts:
- When you putt, it records the ball speed. When the ball stops, it measures how far it really rolled and takes out the uphill/downhill part (1 ft per inch).
- That roll divided by your chart's distance for that speed is one sample. After 3 putts (adjustable), the median of your last 25 putts at that stimp scales the whole chart: recommended mph, MPH markers, arrows and the putt verdict.
- Holed putts and putts that roll off the green are skipped, because the cup or the fringe stopped the ball early.
- The putt panel shows the progress ("Learning green speed: 2 of 3 putts", then "Greens roll 18% farther than the chart · 7 putts"), and so does a short message after each putt.
- Studio → Putting → "Step 2b": learn it (default), turn it off, set a percentage by hand, or start over.
- It's saved in OBS's browser storage, separately for each stimp setting.

## v21 fixes
- **The hitting box is hidden while putting.** Only the putting cross shows, and it still goes red or solid with the ball light. Turn it back on in Putting → "Hide the hitting box while putting".
- **Putt speed now uses your stimp** (the Studio setting, 11 by default). Before, a green speed found in Pureplay's data replaced it, and that number may not be a true stimp: a 10 ft putt read about 4.3 mph instead of 4.0. The panel now shows "Game green speed X (not used)" when the game reports something different. To use the game's number, turn on "Use the game's green speed instead".
- **The second "Firm … mph" speed is gone** from the putt panel. It was 17 in past the cup (10 ft → 4.3 mph) and easy to mistake for the real speed. There is now one speed: the chart speed for the putt distance.
- **Par 3 / forward tees:** Pureplay can report the first shot's distance from the back tee. If that's more than 4% longer than the hole yardage in the top tab (your tee), the tab's yardage is used.

## Ball light (red = no ball, solid = ball detected)
Pureplay's published API (Version 1 preview) does not list a ball-detected field yet. It's an open feature request (issue #11), with `launchMonitor.status_changed {connected, ballDetected, armed}` proposed. Floor FX now picks up the ball status in any form a new Pureplay build sends it:
- a launch-monitor or ball event (e.g. `launchMonitor.status_changed`, `ball.detected`, `ball.removed`)
- fields such as `ballDetected`, `ballPresent`, `ballLocked`, `armed`, `connected`, or a `readyState`/`status` text
- an `awaiting_ball`-type blocker on `shot.ready_changed`, or a `launchMonitor` section in the snapshot

When it finds the data, the box mirrors Pureplay's ball icon: **red flashing = no ball, solid = ball detected**, and the projection briefly shows "Ball sensor data from Pureplay found ✔ (where it came from)". Without that data, the box still goes solid when Pureplay is ready for the shot. Add `&debug=1` to the OBS address to see every new event name Pureplay sends.

## Moving and turning things
All of these are in Floor FX Studio (drag on the map in **Hitting box & layout**, or use the cards under it):
- **Putting cross and putt line on their own:** turn on "Place the putting cross on its own", drag the yellow cross anywhere and pick which way the line points (or keep "same as hitting box").
- **Putt read ("Putt 11.0 ft / 4.2 mph") on its own:** turn on "Show it in its own spot" and drag it, turn it (0/90/180/270 or any angle) and size it. The target mark stays on the line.
- **MPH markers** (Putting page): add or remove any speed, presets, color, number size, tick length, which side of the line, optional "mph" after the number.
- **Player / hole tab:** pick what shows (golfer name, hole number, par, hole length, score), change the words (e.g. "H" for "Hole"), one line or stacked, separator, where it goes, which way it faces, size.
- **Info box:** where it goes (8 spots or dragged), which way it faces, size, and outline on/off with thickness.
- **Animations area:** banners, gags and your own animations can be moved, turned and shrunk (e.g. top half, upside down for players on the far side). Tracers, the putt line and the hitting box stay put.
- **Arrows stop on your marker** (on by default; Putting page → "Use my markers for the putt speed"). The speed you need comes from the putt chart at your stimp, after the uphill/downhill adjustment. The rolling arrows and the yellow target bar then stop where YOUR marker for that speed sits. Example: a putt that needs 3.5 mph stops on your 3.5 mph marker, wherever you placed it. Between two markers it lands proportionally between them, and the info box says e.g. "between your 3.5 and 4 mph marks". Putts longer than the floor still run off the edge, labelled **PLAY 5.6 MPH** with the feet past the edge.
- **Placing the MPH markers** (Putting page → What shows on the putt line): a table lists every speed with where your chart puts it. Type feet in “Put it at” to move any one marker (↺ puts it back on the chart). There are also sliders to slide all markers along the line (inches), stretch or shrink all of them, and set how far the numbers sit from the line.
- **Striped fairway on/off:** a switch on the Hitting box & layout page and in Floor background. In OBS Interact mode, the **F** key flips it until the next reload.
- **Striped fairway floor** (Fonts, colors & size → Floor background): stripes or checkerboard, stripe width in feet, running toward the target or at any angle, both colors, strength, grass texture, on/off while putting. The hitting box always stays dark.

## Putting height
The uphill/downhill adjustment uses the ball and cup heights from Pureplay (1 ft per inch). If the game sends no usable height, the putt panel says "no height data from game". A small **cup height correction** is learned automatically; you can also set it in Studio → Putting.

## Your own voice lines
Floor FX has no built-in voices. Record your own (MP3/WAV/OGG) and add them in Studio → **Sounds → My own sounds**, then pick the shots. With several on the same shot, one is picked at random.

## Advanced: address options
Anything added to the end of the OBS address **overrides Studio**. Examples:
- `&demo=1`: automatic demo round.
- `&debug=1`: show Pureplay messages.
- `&calibrate=1`: on-floor calibration mode.
- `&profile=kid`: kid version.
- `&host=OTHER-PC&port=9770`: Pureplay on another computer.
- `&stimp=10`, `&sat=0.9`, `&cupIn=auto`.

Remove them if a Studio change doesn't seem to apply.

## Privacy & safety
- Floor FX only connects to Pureplay on your own computer (`localhost:9770`). The one internet request is for two free display fonts from Google Fonts; choose a system font in Studio to avoid it.
- The Pureplay approval key stays inside OBS's browser on your PC. It isn't stored in this folder.
- Studio can only change the folder you pick, after you allow it, and only deletes files you added in `custom/`.
- Only load backups or `settings.js` files from people you trust. Only add media you have the right to use.

## License
Copyright (c) 2026 Josh Grund. PolyForm Noncommercial License 1.0.0: https://polyformproject.org/licenses/noncommercial/1.0.0. See `LICENSE.md`.
