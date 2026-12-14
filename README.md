# KNS Tablet - Player Guide

## What is it?

**KNS (Kuka Neighbouring System)** is a field tablet for Arma Reforger. Take it out of your inventory and you get a small computer in your hands, running its own system, **kukaUX**.

Everything happens on your screen only - other players don't see what you do on your tablet.

Note: The tablet is a physical item - make sure to pick it up from the faction arsenal (equipment box).

---

## Getting started

The first time you switch the tablet on in a life, it boots up - give it a second.

| Action | Default key |
|---|---|
| Take out / put away the tablet | **Ctrl + M** |
| Take out the tablet straight to the kukaOS screen (works from any screen, and when the tablet is away) | **F4** |
| Take out the tablet straight into the terminal, ready to type (works from any screen, and when the tablet is away) | **Ctrl + Alt + T** |
| Toggle input in the terminal / confirm | **ENTER** |
| Auto-complete the command | **TAB** (PC only) |
| Navigate through command history | **Up / Down Arrows** (PC only) |
| Inspect the tablet | **R** when in hands (vanilla bind) |
| Tablet actions (map, camera, list…) | **F** on the tablet when inspected (vanilla bind) |
| Screen brightness | **F + scroll** on the tablet button (Backlight action) |
| Volume of KNS sounds / radio | **F + scroll** on the tablet button (Volume / Radio volume action) |
| Back / close a program / turn off the tablet | **ESC** |

Other keybinds and their functions are listed below by program, and are essential for the tablet (kukaUX) to fully function. Without setting up these keys on console (or if you lack a numpad on your PC keyboard) you won't even be able to navigate its UI.

| General | Default key |
|---|---|
| Up | **num8** |
| Down | **num2** |
| Left | **num4** |
| Right | **num6** |
| Center | **num5** |
| Plus | **num+** |
| Minus | **num-** |

All keys can be changed in **Settings → Controls → KUKA**.

**The tablet remembers where you were.** If you put it away (e.g. to sprint) and take it out again, the map, AIRCRACK, the KNS camera, LIST, STATS, STATUS, SCANNER, TAXI, PHONE, BugGO, LASTDAM, POCKETPET and the KNS menu come back exactly as you left them. Other programs return to the terminal. A BATTLE game keeps going in the background - type `battle` to get back to it.

Note: The tablet supports virtual keyboard input for typing in the terminal on Xbox and PS5.

---

## Main screens

### KNS - helmet cameras
Live view from a teammate's camera. Your own faction only.
- No teammate camera available → you see your own camera. No camera at all → *NO SIGNAL* (it keeps trying).

| KNS | Default key |
|---|---|
| Toggle camera / fullscreen | **Ctrl + U** |
| Next camera | **Ctrl + I** |
| Previous camera | **Ctrl + Y** |

### MAP
The map on your tablet.
- **Num 8/4/6/2** - move, **+ / -** - zoom, **Num 5** - center on you
- **Hold Num 5** - follow (auto-center)
- **F** on the map button while the map is open - closes the map (back to the terminal or the kukaOS screen)
- `map <id>` in the terminal - map on a teammate, following him
- Opening the big map (M) switches the tablet off.
- Saved map options (type them in the terminal):
  - `map autocenter on` / `off` - the map starts following you right away
  - `map height <m>` - starting zoom (e.g. `map height 800`)
  - `map marker on` / `off` - your own arrow on the map
  - `map marker size 1` / `2` / `3` - arrow size
  - `map marker color black` / `blue` / `red` / `other` - arrow color

### LIST, STATS, STATUS
- **LIST** - players by faction: ids, kills, deaths, score (scoreboard shows kills and deaths only if enabled on the server - vanilla scoring component).
- **STATS** - your stats for this session and in total: time, distance, your longest vehicle jump (STUNT), kills, deaths, taxi distance, caught bugs, BATTLE wins and your best game scores (BLOX, BRIX, SNAKE, TANX, VOIDRUN, LANDER, MOTO, FPV, SKI, SKIJUMP, CPTR flight, HELL, NEVERON CHASE, POCKETPET) and your best BENCHMARK score.
- **Num 5** in STATS - **STATS 3D**: your character with all your gear, turning slowly (**Num 4/6** turn, **Num 8/2** tilt the camera, **Num + / Num -** zoom). **Enter** - free camera to get really close (**Num 8/2** move, **Num 4/6** turn, **Num + / Num -** down / up, **Num 5** speed), **Enter** again - back. **ESC** back to STATS.
- **STATUS** - time, wind, weather, your deployment time (with the whole scenario time in brackets) and a log of events.

TIP:  use **Num 8 / Num 2** to scroll.

### STUNT - vehicle jumps
Jump with a wheeled vehicle - as the driver, with the tablet in your inventory.
- Every jump from 5 m shows up in the terminal, e.g. `[kukaUX] Stunt: 2.1 s, 17 m`.
- Your longest jump (distance and time in the air) is in **STATS**, or type `stunt` - this session and overall.
- Only landings on the wheels count - rolls and landing on the roof don't.
- On servers with ranks, a long jump also gives rank points (**Stunt**), then a short break before the next ones.

### AIRCRACK
Scans for drones nearby and connects to their cameras. **Ctrl + I / Ctrl + Y** switch between drones.

### LIDAR
`lidar` - the world in front of you drawn from laser rays, in ASCII, up to 200 m. **ESC** back. PC only.

### 3DWORLD - 3D map (PC only)
`3dworld` (or `3dmap`, or **3DWORLD** in the KNS menu) - an auto-generated heightmap 3D model of the whole map with your marker (red diamond). Your grid and altitude are in the top left.
- **Num 4/6/8/2** - rotate, **+ / -** - zoom
- **Num 5** - whole map / camera over you, **hold Num 5** - auto-rotate on / off
- **Enter** - free flight: **Num 8/2** forward / back, **Num 4/6** turn, **+ / -** up / down, **Num 5** speed 1x / 2x / 4x / 8x, **Enter** back to the model
- `3dworld <grid>` - a yellow pin on that spot, e.g. `3dworld 071 112` (100 m squares) or `3dworld 0712 1124` (10 m squares). Top right: the pin's grid and altitude, in the middle: your distance and bearing to it.

### kukaOS screen
The **kukaUX** button (or `kukaux` in the terminal, or **F4** from anywhere) switches between the terminal and the kukaOS screen. It shows your FPS, server FPS and ping, the time, day and date.

At the bottom there is a bar of quick actions (**F** on the icon):
- **Phone** - the PHONE app (who you can call); during a call it becomes **Hang up**
- **Camera** (also **BugGO**), **Selfie** - tablet cameras
- **Taxi** - calls a taxi; if you are a driver on duty, it opens your taxi calls
- **Programs** (the boxes icon) - shortcuts in one list: **MAP**, **KNS**, **OBD**, **CCTV**, **HEALTH**, **SCANNER**, **AIRCRACK**, **MATERIAL**, **ORIGIN**, **3DWORLD**, **LIDAR**, **LIST**, **STATS** and **STATUS**, plus **MORE** with **RADIO**, **PLAYER**, **VIDEO**, **KPAD**, **RC**, **SYNTH**, **MUSICBOX** and **DRAGON** - **back** or **ESC** returns to kukaOS
- **Games** (menu of the tablet games - see **Games**)
- **KNS** (the **i** icon) - opens the **KNS menu** (see below)

You can also use the keyboard on the kukaOS screen:
- **Num 4 / Num 6** - choose an icon (the selected one glows)
- **Enter** / **Num 5** - open it
- **Num 8** - map, **Num 2** - SEA

Notifications appear on the right side of the screen: invites from other players (BATTLE, LASTDAM), your turn and missed calls. They disappear when you open the program.

### KNS menu
`menu` (or the **i** icon on the kukaOS screen) - everything the tablet can do, in one list:
- **SEA** (the tablet assistant), **MANUAL** (the tablet manual), **ABOUT**
- **LOG**, **OFFSET** (tablet position in your hand), **BENCHMARK**, **TERMINAL** and **REBOOT**
- **Num 8 / Num 2** - choose, **Enter** / **Num 5** - open, **ESC** - back to kukaOS
- In the MANUAL, **Num 5** opens SEA.

### Themes and wallpapers
- `theme` - terminal colors, `wallpaper` - backgrounds of the kukaOS screen. Both list what you have; `theme green` / `wallpaper mucha` switches (saved). `default` and `gray` are always available, and `wallpaper black` too.
- Some are **locked**. Catch a very rare **StackOverflow** with BugGO and type `stackoverflow` - it unlocks a random theme or wallpaper you don't have yet.

### SYNTH - simple synthesizer
`synth` (or **PROGRAMS > MORE > SYNTH**) - play music on an XY pad. Notes snap to the chosen scale, so it always sounds right.
- **Num 4/6** - note (2 octaves), **Num 8/2** - the board's Y axis, **Enter** - sound on / off
- Top bar: **+ / -** pick **SOUND** (sine, saw, square, pad, bell), **BOARD**, **SCALE**, **TEMPO** or **SENSITIVITY** (cursor speed), **Num 5** - next value, **hold Num 5** - previous
- Boards (Y axis): **GATE** - the sound chopped in rhythm (1/4 to 1/32), **VOLUME**, **PITCH** - octave down / up, **ARP** - arpeggio up, down, up-down or random, **CHORD** - a chord: single note, fifth, triad or seventh (with **bell** struck like a strum)

### MUSICBOX - spinning music box
`musicbox` (or **PROGRAMS > MORE > MUSICBOX**) - dots spinning around the centre play music box notes: the first dot turns once per cycle, the second twice and so on, each one plays its note when it passes the top. They keep making spirals and lines and meet in one line again at the end of the cycle. Inspired by John Whitney's *Digital Harmony*.
- Top bar: **+ / -** pick **ROOT**, **SCALE**, **ROTATION** (speed) or **DECAY** (how long a note rings), **Num 5** - next value, **hold Num 5** - previous
- **Enter** - pause

---

## Phone & channels

Talk to other players through your tablet - voice, any distance, without a radio.

### Who can call you
Before your first call, choose who can reach you (saved):
- `phone off` - nobody, your phone is off
- `phone faction` - your own faction only
- `phone all` - everyone, enemies too

`phone` shows your current setting.

### Calling
- `phone list` (or the **Phone** icon on the kukaOS screen) - the **PHONE** app with everyone you can call right now: **Num 8 / Num 2** - select, **Enter** - call.
- `call <id>` - call a player directly (IDs: `players` / `ids`). Your screen shows **Calling NAME..** - **ESC** cancels.
- The other player hears a ring and sees **NAME calling..**:
  - **Enter** - answer, **ESC** - decline
  - or type `answer` / `decline`
- If the tablet is put away, it rings anyway - take it out (**Ctrl + M**) and the call screen is there.
- No answer in 30 s and the call ends.

### During a call
- Your **microphone is on all the time** - just talk, like on a phone.
- The tablet works as usual (map, KNS, terminal…), the call keeps going.
- Your normal radio / voice keys still work - after you release them, you're back on the call.
- `hangup` (or **Hang up** on the kukaOS screen) - end the call. It also ends when one of you dies, leaves the server or loses the tablet.
- If someone can't be reached, you only see *not available* - you never know why.

### Shared channels
A voice channel for a whole group - everyone on the same number hears each other.
- `channel <1-9999>` - join a channel
- `channel talk` - microphone on / off (any voice key turns it off)
- `channel off` - leave
- `channel` - which channel you're on

Channels and phone calls never mix - nobody on a channel can listen to a call. While you're on a channel, others can't call you; `call` takes you off the channel first.

### Good to know
- Calling the same player again after a decline or no answer needs a short wait.
- `ringtone` - your phone ringtone: `ringtone list` - all of them, `ringtone <number>` - switch (saved, you hear it for a moment).
- `call help`, `channel help` - a short summary in the terminal.

---

## Taxi

Need a ride, or want to drive for your team? The tablet has a taxi service - for **your own faction** only.

### Calling a taxi
- `taxi` (or the **Taxi** icon on the kukaOS screen) - call a taxi to where you stand. Drivers on duty get your call with a sound and see you on their map.
- `taxi cancel` - cancel your call (or the ride).
- While a taxi is coming, you see it on your tablet map.
- After a call or a cancel you have to wait a moment before calling again.

### Working as a driver
- `taxi start` - go on duty (confirm with `taxi start yes`), `taxi stop` - off duty.
- `taxi list` (or the **Taxi** icon on the kukaOS screen while on duty) - opens the **TAXI** app:
  - **Num 8 / Num 2** - select a call, **Enter** - take it
  - **Num 5** - show the call on the map (**ESC** back to TAXI)
- `taxi take <id>` - take a call by the player ID.
- During a ride the TAXI app shows **map**, **taxi done** and **taxi cancel** - select with **Num 8 / Num 2**, confirm with **Enter**.

### The ride
- It starts when you get within **3 m** of the client, or when they get into your vehicle.
- `taxi done` - finish the ride at the destination.
- It also ends by itself when you and the passenger are **100 m apart for 30 s** (they got out and walked away).
- Finished rides add the distance you drove to **TAXI** in **STATS**.
- On servers with ranks, a finished ride of at least 3 km with the client in your vehicle gives you rank points (**Taxi**) - a bit more for every further kilometre.

### Good to know
- Max **5 drivers on duty** per faction.
- Drivers go **off duty when they die**. If a driver dies or leaves before picking you up, your call goes back to the other drivers.
- `taxi start` cancels your own waiting call.
- `taxi help` - a short summary in the terminal.

---

## Games

`games` (or the **Games** icon on the kukaOS screen) opens the **GAMES** menu: **Num 8 / Num 2** - select, **Enter** or **Num 5** - start, **ESC** - back. Games that work only on PC are not shown on consoles.
**RETRO CLASSICS** opens its own list - **BLOX**, **BRIX**, **LANDER**, **PADDLE** and **SNAKE**; **back** or **ESC** returns to GAMES.
The last item, **EXTRA**, lists more to play that you type in the terminal (dice, coin, joke, BATTLE with players, sandboxes, your own games) - **Enter**, **Num 5** or **ESC** takes you back to the list.

`help games` lists them all in the terminal, `<name> help` gives a short summary. **ESC** always takes you back.

### BATTLE - battleships against other players
Classic battleships, played over the server against another player - or against the tablet.
- `battle <id>` - invite a player (IDs: `players` / `ids`), `battle quit` - cancel the invite
- The invited player sees the invite in the terminal: `battle accept` or `battle decline`
- `battle cpu` - play against the tablet (BATTLE in the GAMES menu does the same)
- **Num 5** - new random fleet, **Enter** - ready, then **Num 8/2/4/6** aim and **Enter** fire
- **ESC** hides the game - it keeps going in the background, even if you die. `battle` brings it back; the terminal tells you when it's your turn.
- `battle quit` - end the game (leaving the server ends it too)
- Who can invite you (saved): `battle off` - nobody, `battle faction` - your faction only (default), `battle all` - everyone, enemies too. `battle settings` shows it.
- Wins against other players count as **BATTLE WINS** in STATS.

### BLOX - falling blocks
`blox` - **Num 4/6** move, **Num 8** rotate, **Num 2** faster, **Num 5** drop. Full rows disappear, the game gets faster. Best score in STATS.

### BRIX - break the bricks
`brix` (or **RETRO CLASSICS** in the GAMES menu) - **Num 4/6** move the paddle. Where the ball hits the paddle decides the angle. Clear all the bricks and the next level comes with a faster ball. Lose the ball and it's over - **AGAIN?** yes / no. Best score in STATS.

### LANDER - moon landing
`lander` (or **RETRO CLASSICS**) - land on the moon in white vector lines. **Num 4/6** turn, **Num 8** engine. Touch down slowly, straight and level on a **2X** or **4X** pad - space wind keeps pushing you sideways. Score: (250 + leftover fuel × 5) × pad multiplier, then **AGAIN?** yes / no. Best landing in STATS. Altitude, speeds, angle, fuel and wind are shown on screen.

### PADDLE - table tennis
`paddle` (or **RETRO CLASSICS**) - you against the tablet. **Num 8/2** move your paddle (left), **Num 5** serve - move to where you want to serve from first. Where the ball hits the paddle decides the angle. Whoever loses the point serves; the tablet serves by itself. Plays until **ESC**.

### SNAKE
`snake` (or **RETRO CLASSICS**) - eat apples and grow. **Num 4/6/8/2** turn, the walls wrap around, don't bite yourself - **AGAIN?** yes / no. Best score in STATS.

### HANGMAN
`hangman` - guess the word letter by letter. **Num 4/6** choose a letter, **Num 8/2** other row, **Enter** or **Num 5** guess. 7 mistakes and you hang.

### THE LAST DAM - beaver game
`lastdam` (also `thelastdam`, `dam`) - you are a beaver. Fight intruders, gather wood, build and protect your dam, and recruit fellow beavers to help you keep it standing. The dam must survive!
- **Num +** in the game shows the controls, hints and your progress.
- Hide the tablet and the game comes back as you left it, but time on the server keeps going.
- **Multiplayer:** the sign next to your lodge (**Num 5** facing it) lists bobers of other players on the server. Invite one to a meeting: give WOOD, fight a friendly duel (no XP) or a duel for XP (the winner gets XP, the loser loses half XP), or vibe together - dance to the music and nudge each other. On the sign, **Num 4/6** sets who can invite you: faction, all or off.
- Saved only on PC, on consoles until you leave the server.

### NEVERON - steal, drive, run (PC only)
`neveron` (or `city3d`, or **NEVERON** in the GAMES menu) - Neveron, a whole 3D city: walk around, steal cars, outrun the police.
- Menu: **continue** (the story goes on from the first chapter you haven't finished - your chapters and favours are saved), **new story** (from chapter 1, favours back to zero - asks first), **free roam** - just the city, **watch** - watch the city from the different perspectives, **exit**.
- The story starts with a ride through the city with the guy from the gas station (**Enter** twice skips it). After that he has jobs for you, chapter by chapter - the yellow ping appears when he has one; talk to him with **Enter** (not while **WANTED**). Kill him or lose what the job needs and the mission is **FAILED**. Finish the job, report back and it's **JOB DONE** - the city goes on. Civilians sometimes need help (also in free roam) - one gets a **green ping**: talk to him (**Enter**), search the green street on the minimap for what he lost, pick it up and bring it back (**DONE**). Your favours are counted on the NEVERON start screen. The yellow ping on the minimap shows where to go.
- **On foot:** **Num 8/2** forward / back, **Num 4/6** turn, **Num 5** jump, **hold Num 5** walk / run, **Num + / Num -** camera
- **Enter** - get in a car (any car - stealing one makes you wanted), talk, or knock down someone in front of you
- **In a car:** **Num 8** gas, **Num 2** brake / reverse, **Num 4/6** steer, **Num 5** handbrake, **hold Num 5** look back, **Enter** get out
- Hitting a civilian or another car makes you **WANTED** - stay still next to the police too long and you are **BUSTED**. Crash at full speed and you are **TRASHED**. To lose the police, get far away from them and stay away - only inside the city, hiding in the forest doesn't count! Your longest chase is in STATS (**NEVERON CHASE**). You can't jump out of a car going faster than 20 km/h.

- Stand still on foot for a few seconds and your character lights a cigarette.
- In a car you see your speed above the minimap. **Num + and Num -** together - view from above (**Num + / Num -** zoom).
- **WATCH** in the NEVERON menu - no player, no mission, just the city living: traffic, civilians and a police patrol. **Num 4/6** switch cameras (next to a car's front wheel or a civilian's eyes), **Num 8** view from above the roofs (**Num + / Num -** zoom), **Num 2** back close, **ESC** back to the menu.

### TANX - vector tank battle
`tanx` (or **TANX** in the GAMES menu) - green vector tanks seen from your turret. **Num 8/2** drive, **Num 4/6** turn, **Num 5** or **Enter** fire. Enemy tanks keep coming and shooting - one hit and you're out (**AGAIN?** yes / no). Your score shows up for a moment after every kill. Best score in STATS.

### VOIDRUN - vector space flight
`voidrun` (or **VOIDRUN** in the GAMES menu) - fly through space in green vector lines. **Num 4/6/8/2** steer (the ship tilts and slowly drifts back to the centre), **Num 5** or **Enter** fire. Meteors come faster and thicker the longer you fly - dodge them or shoot them. Every now and then an enemy ship shows up ahead and shoots at where you are, so keep moving. 3 shields - a meteor or an enemy shot takes one (**AGAIN?** yes / no at the end). Score: distance + 50 per meteor + 500 per enemy ship. Best score in STATS.

### POCKETPET - virtual pet
`pet` / `pocketpet` - your virtual pet. Name it first (**Num 4/6/8/2** letter, **Enter**), then the egg hatches.
- **Num 4/6** choose, **Enter** / **Num 5**: FEED, PLAY, SLEEP (WAKE when it sleeps), CLEAN.
- It lives in real time, also when you are not playing. Leave it alone for about 2-3 days and it dies.
- Every 30 minutes on servers gives 1 point. FEED, PLAY and SLEEP cost 1 point, WAKE and CLEAN are free.
- The longest living pet is in STATS (**POCKETPET**). `pocketpet clear` - a new egg instead of your pet (points stay).
- Saved only on PC, on consoles it lives until you leave the server.

### Kuka Virtuality (KV) - the tablet's 3D engine (PC only)
MOTO, FPV, SKI, SKIJUMP, DREAM, VOXEL and also the LIDAR share one engine: **Kuka Virtuality**, a 3D world drawn with ASCII characters.
- `kv hd 1` / `2` / `3` - sharper picture (more characters on the screen, needs more CPU, 1 by default), `kv hd off` - normal (saved).
- It works from the next start of a game; `kv` shows what you have set now.

### MOTO - motorcycle trial (PC only)
`moto` - ride a track high above a valley, first-person, to the finish gate. **Num 8** gas, **Num 2** brake / reverse, **Num 4/6** steer. Drops, kickers and gap jumps - take them with enough speed. Fall off the track and you lose a life (3 per run). Every finish gate is a new level. Best finished level in STATS.
- `moto sandbox` - free ride on flat ground full of jumps, no lives, no record.

### FPV - drone racing (PC only)
`fpv` - fly an FPV drone through the rings. The **yellow** ring is the one you need, the **orange-red** ones come next. Miss a ring and you have to turn back - the next ones don't count until you fly through it.
- **Num 8** nose down (faster), **Num 2** nose up, **Num 4/6** turn, **Num 5** turn around, **Num + / Num -** up / down, **Enter** short boost
- The battery drains all the time - every ring adds a few seconds.
- Hit the ground or a rock and the drone explodes (the crater stays) - *NO SIGNAL*. Empty battery - *BATTERY EMPTY*.
- Most rings in one flight - **BEST FPV** in STATS.
- `fpv voxel` - race over the world you built in **VOXEL** (each block becomes a building block 2 m wide and 3 m tall). No record here, and craters disappear when you leave - your world stays as it was.
- `fpv voxel free` - free flight over your VOXEL world: no rings, no battery. Crash, wreck your buildings and go again - the destruction stays until you leave.
- `fpv sandbox` - free flight over random land or a canyon: no rings, no battery, no record.

### SKI - slalom (PC only)
`ski` - a slalom on time down a long slope, first-person, with your skis in front of you. Every run is a new slope.
- **Num 4/6** turn (a sharp turn brakes), **Num 8** tuck (faster, weaker turns) - when slow it pushes with the poles, **Num 2** plough (brake), **Num 5** jump
- Pass between the poles of each gate (red and blue in turns) - a missed gate is **+5 s**.
- Trees knock you down - you get up a bit further on the slope, but the clock keeps running.
- At the finish you see your time and missed gates, then *AGAIN?* (**Num 8/2** choose, **Enter** / **Num 5** confirm).
- Best time - **BEST SKI** in STATS.

### SKIJUMP - ski jumping (PC only)
`skijump` - ski jumping cup, camera behind the jumper. The K-point is 95 m, the hill ends at about 110 m. Uses KV engine.
- On the bar: **Enter** starts. The wind changes all the time (bottom right: green = headwind, helps; red = tailwind) - wait for a good one.
- Inrun: hold **Num 5** - deeper tuck, more speed.
- Take-off: **Enter** at the very edge of the table - *JUMP %* shows how well you timed it.
- In the air: **Num 8** lean forward, **Num 2** back - keep the *LEAN* bar green. It slowly drops on its own; full bar at landing = fall.
- Landing: **Num 5** just before you touch the snow - *TELEMARK!*. Too early = landing on two feet, much too early = fall. Landing past the end of the hill = fall too.
- A replay follows every jump without a fall - **Enter** / **Num 5** skips it. Then the result and *AGAIN?*.
- **BEST SKIJUMP** in STATS counts only jumps with a telemark. 100 m+ with a telemark wins a cup - your cups are counted in STATS too.

### DREAM (PC only)
`dream` - walk through dreams: islands in the void, empty cities, hills, forests of pillars. **Num 8/2** walk, **Num 4/6** turn. Sometimes you are not alone in the dream - keep your distance.

### VOXEL - build with blocks (PC only)
`voxel` - a time killer: walk around, jump, stack blocks, climb your towers and fall off them. No goal, just build.
- **Num 8/2** walk, **Num 4/6** turn, **Num + / Num -** look up / down
- **Enter** switches the mode (shown under the picture):
  - walk - **Num 5** jump (one block high you climb by yourself, two need a jump)
  - **BUILD** - **Num 5** puts a block where the frame is, **hold Num 5** - next color
  - **REMOVE** - **Num 5** removes the top block in the red frame
- Your world is **saved when you leave** and comes back next time. `voxel new` - start with an empty floor.
- Blocks stack in columns - towers, walls and stairs yes, arches and floating blocks no.
- Built something big? Fly through it with `fpv voxel`.

### CPTR, HELL
- `cptr` - fly a copter through a tunnel (**Num 8 / Num 2**), best flight in STATS
- `hell` - ASCII HELL shooter, port from JS game (PC only), best time in STATS

### BugGO - bug hunting
- `buggo` - a bug hides somewhere near you.
- Find it with the tablet camera - **BugGO** on the Camera icon of the kukaOS screen or `buggo cam` - and catch it with **Enter**.
- `buggo clear` - removes the waiting bug.
- Caught bugs count in **STATS**. Some are rare… **StackOverflow** unlocks a new feature with `stackoverflow` (see **Themes and wallpapers**).

### CHIP-8 emulator (PC only)
The tablet runs real **CHIP-8** games - a tiny game computer from the late 70s, still loved by homebrew makers today.
- Put `.ch8` files into `profile/KNS/chip8/` on your PC
- `chip8 list` - your files, `chip8 <name>` - run one (e.g. `chip8 minefield`)
- Keys: **Num 8/2/4/6**, **Num 5**, **Enter**, **Num + / Num -** (CHIP-8 keys 5/8/7/9, 6, 4, A, 0)
- **MINEFIELD** - a free example game, with its source code, is available on the GitHub page.
- Use only **free / homebrew games** or ones you have the rights to.

### Z-machine - text adventures (PC only)
The tablet runs classic text adventures - the kind Infocom made famous, and hundreds of free games written in Inform since then (`.z3`, `.z5`, `.z8`).
- Put the game files into `profile/KNS/zmachine/` on your PC
- `zmachine list` - your games, `zmachine <name>` - run one
- Type commands like in the terminal (`open mailbox`, `go north`, `take lamp`…), the status line (room, score) is at the top
- The game is **saved when you leave** - next time it asks *Continue? (yes / no)*. The game's own `save` and `restore` use the same slot.
- **EDEN** - a free text adventure, set on Everon during the 1989 evacuation (about 1-2 hours, three endings). Get `eden.z5` from the `eden` folder in our GitHub repo and type `zmachine eden`.
- Use only **free / homebrew games** or ones you have the rights to.

### ELIZA
`eliza` - the famous 1966 computer therapist by Joseph Weizenbaum, one of the first chatbots ever. Talk to her in English, she will answer like a psychotherapist. `bye` ends the session, **ESC** back.
`parry` - PARRY (1972), ELIZA's paranoid patient. `eliza parry` - watch the two of them chat.

### Quick ones
`dice`, `dice 20`, `coin`, `joke` / `lol`

---

## Terminal

The heart of the tablet.

- **Enter** - start typing, **Enter** - run the command, **ESC** - stop typing
- **ESC** in the terminal (when not typing) - switches the tablet off
- **Arrow keys** - last commands, **Tab** - complete a command
- `help` - commands by topic: `help programs`, `help games`, `help players`, `help tools`, `help system`, `help misc`; `help all` - every command
- `<command> help` - what it does (e.g. `map help`)
- **Num 8 / Num 2** - scroll the history
- Commands with a player ID also take a nick: `call kuka`, `map kuka`, `health kuka`

### SEA - tablet assistant
`sea` (or **Num 2** on the kukaOS screen, or **SEA** in the KNS menu) - ask SEA in English:
- how something works - "how do I call someone?", "what is taxi?" (she quotes the help and the manual)
- live info - "my ping?", "where am I?", "is ACE Medical on the server?", "what's the wind?", "my kills?"
- or just chat

She runs info commands herself and asks before opening a program or running a command ("Open map?" - **yes** / **no** with **Num 8 / Num 2**, **Enter** to confirm, **ESC** = no). Things that do something (call, report, taxi…) you type yourself. **bye** ends, **ESC** back.

### Useful commands

**Navigation and info**
- `map`, `kns`, `list`, `stats`, `status`, `aircrack`, `lidar`, `3dworld` - open the screens above
- `kns <id>`, `map <id>` - a specific teammate; `players` / `ids` - player IDs
- `call <id>`, `phone`, `phone list`, `channel <n>` - voice calls and shared channels (see **Phone & channels** section)
- `health`, `h <id>` - your body or a teammate's: health in %, blood, consciousness, bleeding
- `taxi` - call a taxi (or work as a driver - see **Taxi** section)
- `where <id>` - distance and direction to a teammate
- `gps` / `me` - your grid position, `az <x> <y>` / `azimuth <x> <y>` - distance and direction to a grid (e.g. `az 0482 1135`)
- `compass` / `c` - the direction you are facing
- `stunt` - your longest vehicle jump (see **STUNT**)
- `trap` - set the vehicle trap
- `obd` - your vehicle: engine, rpm, gear, speed, fuel, damage
- **Num 5** in OBD - **OBD 3D**: the model of the vehicle you sit in, with its parts (**Num 4/6/8/2** rotate, **Num + / Num -** zoom). **Enter** shows or hides its colliders, **Num 5** goes to the next one - with its name, size and layer. **ESC** back to OBD.
- `scanner` / `scan` - deployed radios and placed CCTV cameras nearby (rough distance and direction; your own camera shows *(yours)*)
- `material` / `mat` - what the surface you look at is made of (ballistics, the collider you hit, up to 5 m)
- `origin` / `ori` - which mod the object you look at comes from, all mods that changed it and its base prefabs (up to 5 m)
- **Num 5** in ORIGIN - **ORIGIN 3D**: the whole object you look at in 3D, with its parts - the same view as OBD 3D (**Enter** colliders, **Num 5** next one with its name, size and layer, **ESC** back to ORIGIN).

**Server and connection**
- `net` - server name, server FPS, your FPS, ping, packet loss
- `fps`, `ping`, `ip`, `server` / `host`, `mods` (server mod list)
- `ids`, `players` - player names and IDs, (`id` - your name and player ID)
- `bench` / `benchmark` - BENCHMARK: **Num 4** tests how fast your tablet runs scripts and drawing (SCORE at the end, best one in STATS), **Num 6** - network test: server FPS, your FPS, ping and packet loss for 10 s. If the server allows it, **Enter** sends your results to the admins. **Num 5** back, **ESC** exit.

**Camera and CCTV**
- `camera` - back camera; **hold Num 5** to take a photo
- `selfie` - front camera
- `camera list` - your saved photos (folder `profile/KNS/screenshots`)
- **KNS CCTV camera** - an item (from the arsenal): take it in your hand and place it like a charge - on a wall, an object or a vehicle (it rides along). `cctv` - connect (up to 500 m, the server can set 100-600 m), `cctv off` - disconnect. One placed camera per player - placing a new one removes the old. It stays when you die; everyone can see it, one or two shots destroy it, and if someone picks it up your signal is gone.

**RC car**
- **KNS RC car** - an item (from the arsenal): take it in your hand and place it on the ground like a charge. `rc` - drive it from the tablet with the camera on the car: **Num 8/2** throttle / reverse, **Num 4/6** steer, **Num 5** horn. Up to 24 km/h, it follows the terrain and stops at walls and high steps. Everyone can see it drive and hear its motor; it can be shot. One car per player - a new one replaces the old. Range like CCTV (500 m, the server can set 100-600 m).

**Fun**
- `games` - see the **Games** section (`games` opens the menu)
- `radio` - radio stations: `radio <n>`, `radio next`, `radio list`, `radio off`, `radio vol 0-100` (needs the Project Sonar mod on the server)
- `video list`, `video <name>` - short videos (PC only)
- `player list`, `player <name>`, `player next / prev / stop` - sounds that keep playing in the background; `volume 0-100`
- `wiki <word>` - the start of a Wikipedia article (PC only, asks for permission the first time)
- `bf <code>` - run Brainf*ck, the famous esoteric language (8 commands: `+ - < > [ ] . ,`). `bf <name>` runs a file from `profile/KNS/bf`, `bf convert <text>` writes the code that prints your text (saved as `converted.bf`, run it with `bf converted`). PC only.
- `armahints`
- `joke` / `lol` - a random joke

**Other**
- `kukaux` - the kukaOS screen
- `menu` - the KNS menu (see **KNS menu**)
- `report <text>` - a message to the server admins, saved on the server with your name and position. One per session.
- `admin` - lets the server admins know (a line in the server console). One per session.
- `log` - notifications, players joining / leaving, killfeed and kukaUX messages with real time
- `print <text>` - write your name, position, time and text to the STATUS log; `save` - export STATUS and terminal logs to a file
- `kv hd 1` / `2` / `3` / `off` - resolution of the 3D games (see **Kuka Virtuality**)
- `kpad` - new note, `kpad list` - saved notes, `kpad <n>` - open one (inside a note: Enter new line, `:q` or ESC exit)
- `ls` - what is in your `profile/KNS` folder (PC only)
- `theme` - terminal colors, `wallpaper` - kukaOS backgrounds, `stackoverflow` - unlock a new one (see **Themes and wallpapers**)
- `clear` - clear the terminal history, `run <program>` - same as typing the program
- `reboot` - restarts the tablet.
- `tabletposition <up> <side>` - move the tablet in your hand a little (up/down -1..1 cm, left/right -0.5..1 cm, saved), `tabletposition reset` - default.
- `exit` / `off` - switch the tablet off

---

## Quick shortcuts

You don't have to type full commands - these short ones do the same:

| Type | Instead of |
|---|---|
| `l` | list (players by faction) |
| `m` | map |
| `s` | stats |
| `st` | status |
| `ac` | aircrack |
| `az` | azimuth |
| `h` | health |
| `id` | your own ID |
| `ids` | player IDs |
| `cm` | camera |
| `c` | compass |

Tip: start typing and press **Tab** - the tablet completes the command for you.

Reminder: Use the arrow keys to cycle through recent commands.

---

## Good to know

- The tablet works only **in your hands** - put it away and it switches off (and remembers where you were).
- KNS cameras, map following and health of other players work only for **your own faction**.
- On servers with ranks, every 10 km on foot with the tablet gives rank points (**Globetrotter**). The distance is the FOOT counter in STATS for this session.
- Some features are **PC only** (files, videos, Wikipedia, HELL, LIDAR, 3DWORLD, DREAM, MOTO, FPV, SKI, SKIJUMP, VOXEL, NEVERON, CHIP-8, Z-machine, BF) - on consoles you'll see *"This is PC-exclusive feature."* BATTLE, BLOX, BRIX, PADDLE, SNAKE, TANX, HANGMAN, CPTR, ELIZA, LASTDAM, POCKETPET and BENCHMARK work everywhere - PC and console players can play BATTLE together.
- Settings (brightness, volume, map options, phone, battle, theme, wallpaper, tablet position…) and what you unlocked are saved on your PC in `profile/KNS/` - they stay after leaving the server or restarting the game.
- On some special days (New Year, Pi Day, Pizza Day, Christmas…) the terminal greets you with a *Today:* line.
- Not sure about a command? Type it with `help`, e.g. `cctv help`. Or open the **Manual** in the KNS menu.

---

## For server admins

The first start of the server creates `profile/KNS/server.json` in the server's profile folder. Change it and restart the server:

```json
{
  "version": 1,
  "message": "Thanks for using KNS tablet, have fun! github.com/kuka42/kukaUX",
  "features": {
    "phone": true,
    "taxi": true,
    "battle": true,
    "trap": true,
    "report": true,
    "admin": true,
    "lastdam": true,
    "benchmark": false,
    "cctv": true,
    "cctvRange": 500
  },
  "rewards": {
    "stunt": true,
    "stuntCooldown": 120,
    "stuntSmallMeters": 15,
    "stuntSmallXP": 10,
    "stuntMediumMeters": 30,
    "stuntMediumXP": 20,
    "stuntBigMeters": 50,
    "stuntBigXP": 30,
    "taxi": true,
    "taxiMinMeters": 3000,
    "taxiXP": 25,
    "taxiXPPerKm": 5,
    "taxiMaxXP": 50,
    "globetrotter": true,
    "globetrotterKm": 10,
    "globetrotterXP": 50,
    "globetrotterMinMinutes": 25
  }
}
```

- `message` - a message for the players (`""` = none; by default a short thanks with the GitHub link). Each player gets it once per session in the terminal: *"[kukaUX] received server message: ..."*. One line, up to 300 characters.
- `features` - `false` switches a feature off on your server: `phone` (phone calls and shared channels), `taxi`, `battle` (BATTLE between players - `battle cpu` always works), `trap`, `report`, `admin`. Players get *"Disabled on this server."*
- `report` - players' messages (`report <text>`, one per session) are saved as files in `profile/KNS/reports/` (date and time in the file name; name, GUID, faction, platform, position and text inside). The server console shows *"[kukaUX] Server received message from NAME { GUID }."*
- `admin` - a player's ping (`admin`, one per session) shows in the server console and log: *"[kukaUX] Server received ping from NAME { GUID }."*
- `lastdam` - LASTDAM with other players (the sign next to the lodge: bober list, meetings, duels, vibe). Solo LASTDAM always works.
- `benchmark` - **off by default.** When on, players can send their BENCHMARK and network test results (one of each per session) - saved in `profile/KNS/benchmarks/` (name, GUID, faction, platform, versions and results). The server console shows *"[kukaUX] NAME sent a benchmark to the server."*
- `cctv` - the CCTV view of a placed KNS CCTV camera (the camera item itself is an ordinary item - it's in the arsenal equipment box). `Range` - how far from the camera the view works, 100-600 m (500 by default).
- `reports/` and `benchmarks/` keep at most 500 files each - when a folder is full, nothing new is saved until you delete old files (a warning goes to the server log).
- `rewards` - rank points for STUNT jumps: `stunt` on / off, points for a jump from `stuntSmallMeters` / `stuntMediumMeters` / `stuntBigMeters`, and `stuntCooldown` - seconds between rewards for one player.
- `rewards` - rank points for TAXI drivers: `taxi` on / off, `taxiXP` once per finished ride, if the driver drove the client in the same vehicle for at least `taxiMinMeters`, plus `taxiXPPerKm` for every further full kilometre, at most `taxiMaxXP` per ride.
- `rewards` - rank points for walking (**Globetrotter**): `globetrotter` on / off, `globetrotterXP` for every `globetrotterKm` on foot with the tablet in one session, at least `globetrotterMinMinutes` between two rewards (and after joining).
- Rank points work only in game modes with ranks.
- Everything is on by default, except benchmark. Missing entries are added automatically with default values.

Have fun! - *kukaUX, made by kuka*
