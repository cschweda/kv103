# KV103 — Design Document

*A 1980s (1982–1988) small-market classic rock radio station simulator*
*Christopher Schweda · December 2026 · Draft 2*

---

## 1. Vision

KV103 puts you on a shift in a small-town radio station in the 1980s. You cue 45s on two turntables, pick records by tempo from the shelves, play commercials and PSAs from cart machines, open the mic to talk up intros, take the hourly transmitter readings, and give the legal ID at the top of the hour. Everything you do is recorded. The result is a 15-, 30- or 60-minute **aircheck tape** that sounds like it came off a real station.

The sim takes the job seriously. Nothing is jokey or arcade-like, and there's no score. The station log works as the rulebook and the program director's memo works as the report card. The pleasure is the same as the real job: a tight segue, nailing the post, a clean top of the hour.

The music is yours: a folder of your own DRM-free MP3s and WAVs. The spots, PSAs, bumpers and IDs are yours too, made in the production studio.

### Design pillars

1. **Physical, not menu-driven.** You work the equipment. Turntables need cueing. Carts need loading. The mic has to come down and get keyed.
2. **The log is the law.** The station runs on a printed program log, and the sim enforces it the way a PD would.
3. **It has to sound like radio.** The finished tape is the deliverable. The air chain and tape emulation are first-class features, not polish.
4. **Your station, your stuff.** You supply the music and the production. The app supplies the room.

---

## 2. The station

### Name

The station is the fictional **KVCA-FM, "KV103 Classic Rock Radio,"** licensed to Canton, Missouri. It's an homage to KQCA "KQ102," and the name follows the same pattern: one letter changes, and the brand still rhymes (Q/two becomes V/three). A fictional call sign avoids borrowing a real license: the KQCA calls now belong to a TV station in Stockton, California.

- **Legal ID** (top of hour): *"KVCA, Canton, Missouri."* Only the licensee's name and/or the frequency may sit between the call letters and the city ("KVCA 103.3, Canton").
- **On-air brand:** "KV103," and jocks shorten it to "KV," the way KQ102 was "KQ." The K is always part of the name. Never use "V103" on its own, in copy, logos, sample liners or generated scripts, because WVAZ in Oak Park, Illinois (Chicago) and WVEE in Atlanta both brand as V103/V-103.
- **Domain:** kv103.com.

Call letters, slogan, frequency, city of license and legal-ID text all live in a **Station Profile** setting. The public build ships as KV103. Your own copy can be set to anything, including KQ102.

### The house

The station is a small single-story wood-frame house in a Mississippi River town, with a gravel lot out front. The tower stands well away from the building, out back. Each room is a screen:

| Room | Real use | In the sim |
|---|---|---|
| **Living room** | Office | Title / home screen: library prep, the log binder, the tape shelf (finished shows), settings |
| **Bedroom 1** | Live air studio | The main play screen (§3) |
| **Bedroom 2** | Production studio | Make spots, PSAs, IDs and bumpers; dub them to cart (§5) |
| **Enclosed porch** (off the prod studio) | Transmitter | Meter readings for the log (§4.3) |
| **Out back** | Tower | Scenery: visible through a window, red beacon blinking at night |

Moving between rooms costs real time. If you walk to the porch for readings, your record keeps playing and the clock keeps running. That's the point.

---

## 3. The air studio

Layout as remembered from KQ102, from the operator's chair:

```
                 [ big picture window: backyard + tower ]
            [ CART 1 ] [ CART 2 ] [ CART 3 ]        ← above the board
  45 SHELVES                                      ┌─ side table ─┐
  (left)     [ MIC  TT1  TT2  MON  C1  C2  C3 ]   │ TURNTABLE 1  │  (far)
  HIGH /         ↑ toggle above mic pot            │ TURNTABLE 2  │  (near)
  MID / LOW          (the board, in front)         └──────────────┘
                     🎙 boom mic (pulls down)
        wall clock · ON-AIR light (bulletin board below it) · log clipboard · studio monitors
```

The turntables sit on a separate table to the operator's right, one behind the other. On screen they stack vertically, not side by side.

### 3.1 The board

An analog broadcast console with rotary pots, styled after late-70s/80s rotary broadcast boards. Details are evocative, not a replica of any one model.

**Pot order, left to right** (as at KQ102):

| Position | Pot | Notes |
|---|---|---|
| 1 | **Mic** | The **mic toggle switch** sits directly above this pot (see below) |
| 2 | **Turntable 1** | |
| 3 | **Turntable 2** | |
| 4 (center) | **Studio monitor volume** | The master pot in the middle sets the studio speakers, not the program level |
| 5 | **Cart 1** | Each cart deck has its own pot |
| 6 | **Cart 2** | |
| 7 | **Cart 3** | |

Each source pot can also be turned fully counter-clockwise into the **cue detent**, which sends that channel to cue (§ below) instead of air.

**The mic toggle switch** is the most important control in the room. Flipping it up does three things at once:
1. **ON AIR light** goes on, in the studio and in the hall.
2. **Studio monitors cut off immediately,** so there's no feedback; you hear yourself and the program in headphones only.
3. **The mic is live** to program, at whatever level the mic pot is set.

Flipping it down reverses all three: the light goes off and the monitors come back at the level set by the center pot.

**Mic pot vs. mic toggle:** the toggle decides *whether* the mic is live; the pot decides *how loud*. The mic pot has no cue detent. If the toggle is up and the pot is all the way down, you're live at zero level, which is a mistake the PD memo catches ("open mic, no audio, 0:14").

**Program level** has no front-panel master. The board's internal program trim is set in Settings (an "engineer's adjustment"), and the **VU meter** shows program level. The VU has authentic ballistics: it's an averaging meter, so peaks go past it, which is why the air chain exists.

**Cue:** any pot in its cue detent goes to the cue speaker and the headphones. The cue speaker is part of the monitor system, so it goes quiet when the mic toggle is up. This is how you find the start of a record.

**Monitors and headphones on one computer (no extra hardware).** Most players have one audio output, so the sim maps the studio's two listening paths onto it:

| Mic toggle | What you hear | Level set by |
|---|---|---|
| **Down** (music playing, no talk) | "Studio monitors": program + cue | The center **MON** pot |
| **Up** (you're talking) | "Headphones": program + cue + **your own voice** | A **headphone level** setting (default: same as MON) |

When the toggle goes up there's a small, deliberate change in the sound (the room speakers drop out, and the program sounds slightly closer and drier) so you can *feel* the monitors cut, even though it's the same physical output. Players with a second output device (Chrome/Edge can route to one) can optionally send "monitors" and "headphones" to separate devices; that's an advanced setting, never required.

**Aux / remote:** reserved for later (phone line, network news feed); not on the original seven-pot board.

### 3.2 Turntables

Two broadcast turntables with platters, tonearms, start/stop buttons and a 33/45 switch. The music is 45s.

- **Loading:** drag a 45 from the shelf onto a platter. Its label shows title, artist, intro time and ending (cold or fade).
- **Cueing:** with the channel in cue, drag the record or tonearm to find the first note, then back-cue a quarter turn. Audio scrubs at platter speed while you drag.
- **Starting:**
  - Hit START and the platter needs a fraction of a second to reach speed. You hear the pitch slur up ("wow-in").
  - **Slip-cue:** hold the record while the platter runs underneath, then let go for an instant, tight start.
- **Mistakes are audible:** dead air from a bad cue, wow from a late slip, a needle drop mid-song. The tape keeps them.
- **Run time:** a counter shows elapsed and remaining time, plus a warning when the outro starts.

### 3.3 The 45 shelves

Shelves on the left hold sleeved 45s in three bins marked **HIGH**, **MID** and **LOW** (fast, mid and slow tempo). Each 45 maps to one of your audio files (see §6, Library). You browse by bin; the log tells you which bin to pull from next.

You can pull out sleeves, flip to the label and read the intro time.

**Rotation within a bin, the KQ102 way:** each bin is a queue.
- **Grab from the front,** which is the right-hand end of the bin, nearest the board.
- **Play it.**
- **Refile it at the back,** the left-hand end.

Every record works its way forward again, so nothing repeats too soon. In the sim:
- the front record in each bin is highlighted as "next up";
- after a record comes off the turntable it goes to a small "to refile" slot, and you slide it into the back of its bin;
- **reaching past the front** (pulling a sleeve from the middle) is allowed, but it's logged. If the song played recently, the PD memo notes it: *"Grab from the front. Refile in the back. Every time."*
- a setting can automate refiling for players who don't want the chore.

### 3.4 Cart machines

Three cart decks sit above the board, and a rack of labeled carts sits beside them.

- **Load:** pick a cart from the rack and slot it in. The label shows type (SPOT, PSA, ID, BUMPER, PROMO), title, length and client.
- **Play:** the START button lights. When the audio ends the cart keeps running until the cue tone, then stops and re-cues itself. The deck's READY light comes back on.
- **Eject** and return the cart to the rack.
- Sound effects: the *ka-chunk* of loading, the motor hum, the stop.

### 3.5 Mic

A boom mic swings or pulls down to talking position. Flipping the **mic toggle** above the mic pot (§3.1):

- lights the ON AIR sign,
- cuts the studio monitors (and with them the cue speaker), so you're on headphones,
- routes your voice, through the mic processing chain (§7.2), to program.

Push the boom back up when you're done and the mic visually parks. Talking up an intro means watching the turntable's intro countdown and finishing before the vocal (the **post**).

**The basic talk-up, the way it's done:** ride the outgoing record's pot down, flip the mic up, and talk with the music under you; start the next record and bring its pot up under your voice; talk over the intro; get out before the vocal; flip the mic down. All of this is manual, done with the pots. An optional **ride assist** (off by default) dips music under the voice automatically, for players who want it.

**Hearing yourself (headphones assumed while the mic is live).** The sim assumes headphones (earbuds count) whenever the mic toggle is up. That's how it was done in the studio, and it's the only way to hear your voice over the music without the music leaking back into the mic. No extra hardware beyond what most people already own:
- **Your voice is mixed into your headphones** on a direct, low-latency path that skips the station processing, so it arrives as fast as the browser allows.
- **Wired headphones or earbuds are strongly recommended.** Bluetooth adds roughly 150–250 ms of delay, which makes hearing yourself very hard. The app reads the browser's reported output latency and suggests wired headphones, or turning self-monitoring off, when the latency looks like Bluetooth. It can't tell for sure whether you're on headphones or speakers, so it asks at first launch and in Settings rather than trying to detect it.
- **"Monitor my voice" can be turned off.** Some jocks just hear themselves acoustically. With it off you hear only the program in your headphones.
- **Like a video call, but stricter:** Webex and Zoom get away with speakers by using echo cancellation, which strips anything coming out of the speakers from the mic. KV103 turns echo cancellation *off* (§7.2), because it smears the voice and can chew on the music. So headphones are the rule whenever you talk, the same way a jock always had the cans on.
- **Speakers with the mic live:** allowed if you insist (a setting), but you're warned once: music will bleed into the mic and end up on the tape twice, slightly delayed.
- **Recording isn't affected by any of this.** The tape takes the mic straight from input, and the timing is corrected for the input delay (§7.7).

### 3.6 The picture window

A big picture window over the console looks out on the backyard and the tower. It isn't just scenery; it's how you know what to say on the air.

- **Real time by default:** the window runs on your computer's actual date and time.
  - The sun, sunrise and sunset are computed for Canton, Missouri (about 40.1°N, 91.6°W), using a standard solar-position algorithm. A 9 p.m. shift is dark in December and dusky in June.
  - The moon phase is computed too, with the moon in the sky when it should be.
  - Dawn, dusk and night with the tower's red beacon blinking all follow the real clock.
  - **Station time is Canton time** (America/Chicago, Central). Real-time mode follows the current Canton time, not your computer's time zone, so the clock, the sky and the sun always agree. If you're elsewhere, your own local time appears in small type on the log binder for reference.
  - **Show clock options:** *Real time* (the shift starts now, and the top of the hour arrives when it really does) or *Scheduled* (pick a start time; the window follows the show clock instead). See §4.1 for how the legal ID works with each.
  - **The 1980s calendar:** the station year can be set anywhere from 1982 to 1988. Today's month and day are carried over to that year, with that year's weekday (December 5, 1988 was a Monday), so the log, J-card and "this is Friday, isn't it?" all agree. Time of day, the sun and the season stay real.
- **Random weather, seasonally plausible:** weather comes from a simple model of northeast Missouri's climate, not from a dice roll each minute.
  - **Season sets the odds:** summer afternoon thunderstorms, muggy hazy evenings, autumn fog off the river, winter snow and ice, spring storm lines.
  - **Weather drifts:** conditions change gradually during a shift (a state machine with transition probabilities per season). Clear can turn overcast, then to rain over an hour. It never jumps from blizzard to sunshine.
  - **Temperature follows a daily curve:** a seasonal normal, adjusted for clouds, rain and wind, cooling overnight.
  - **A seed per day:** the same date gives the same weather, so a replayed shift looks the same.
- **The forecast sheet comes from the same model,** run ahead with some deliberate error, like a real 1988 forecast. It's usually right, sometimes not. If the sheet says "partly cloudy" and it's pouring outside your window, a good jock says so on the air.
- **Optional: live Canton weather.** A setting could pull actual current conditions for Canton from a free public weather service instead of the random model. That adds an internet dependency, so it's off by default.
- **What the window shows:** sun, overcast, rain streaking the glass, snow piling on the sill, fog swallowing the tower, lightning flashes in summer storms.
- **The thermometer:** an outdoor dial thermometer hangs just outside the window frame. That's where "it's 56 degrees right now" comes from.
- **Reduced motion:** with that setting on, rain and snow are drawn still.

### 3.7 Clock and log

- **Wall clock:** analog with a sweep second hand. It and the window run off **one shared time source**: the show clock (§4.1), which is your real clock in *Real time* mode or the scheduled time otherwise. The clock and the sky can never disagree. At 6:15 a.m. it's dawn or fog outside; at 12:10 a.m. it's dark with the beacon blinking.
- **Log clipboard:** the current hour's printed log page (§4). You initial each event as you do it, by clicking.

### 3.8 The bulletin board

A cork bulletin board hangs on the wall below the ON AIR light. Pinned items are the station talking to the jock. Some are permanent fixtures, and some come from the game state, so the board is worth reading at the start of every shift.

**Permanent fixtures (house rules):**
- A PD memo, all caps and underlined twice: *"PLAY ONLY WHAT'S ON THE LOG."*
- An index card: *"Grab from the FRONT (right). Refile in the BACK (left)."*
- A typed card with the legal ID wording and a reminder to take transmitter readings every hour.
- The prize-phone rules: callers must be 18 or older, one win per 30 days. Plus the request-line number.

**Generated each shift:**
- **Upcoming remotes:** a fictional car dealer, a county fair, a softball tournament. Each has a date and time, and a live read about it appears on the log during the week before.
- **This week's promotion,** the station's equivalent of Miller Week, tied to its live-read copy.
- **Recent contest winners,** so you don't give a prize to the same caller twice.
- **Notes from the PD** that echo the last shift's memo (*"Two HIGHs in a row Tuesday. Don't."*).
- **Local color:** a lost-dog flyer, a church supper, the high school football schedule. All fictional, and all usable as ad-lib material.

Click any item to read it close up. A screen reader reads the board as a list.

### 3.9 Concept renderings

These are rough first-pass concept sketches of the air studio from the operator's chair, showing how the picture window changes with time and weather. They aren't final art: flat vector placeholders, with the layout per §3 and §3.1 (board pot order, mic toggle, turntables stacked on the side table, bulletin board under the ON AIR light). The SVG source sits beside each PNG in `renderings/`.

| | |
|---|---|
| ![Night, clear](renderings/01-night-clear.png) **Night, clear (12:10 a.m.):** moon, stars, the tower beacon. | ![Day, sunny](renderings/02-day-sunny.png) **Day, sunny (3:40 p.m.):** summer afternoon, thermometer high. |
| ![Day, overcast](renderings/03-day-overcast.png) **Overcast (10:25 a.m.):** flat gray autumn light. | ![Rain](renderings/04-rain.png) **Rain (1:30 p.m.):** streaks and drops on the glass. |
| ![Snow at dusk](renderings/05-snow-dusk.png) **Snow at dusk (4:55 p.m., December):** winter, snow drifting on the sill, thermometer low. | ![Fog, morning](renderings/06-fog-morning.png) **Fog, early morning (6:15 a.m.):** the tower fading into the river fog. |
| ![Thunderstorm, night](renderings/07-storm-night.png) **Summer thunderstorm, night (10:45 p.m.):** lightning over the tower. | |

Things to settle for the real art: wall finish and colors (pending Chris's KQ102 photo), lighting inside the room (desk lamp at night, daylight spill by day), and whether the ON AIR sign is dark when the mic toggle is down. In these sketches it's always lit.

### 3.10 The prize phone

A five-line phone sits on the console.
1. The log calls for a contest; you announce it ("caller number 7…").
2. Over the next 30–90 seconds of real time, lines start lighting up.
3. Click a lit line (or press its key) to answer. A card shows the caller: their count in line ("caller 4"), first name, town, and answer if it's trivia. Callers come from the content library (§4.5).
4. Hang up on the wrong callers until you reach the winning number. The winner's card stays on the console.
5. Announce the winner in a later break. The bulletin board's "recent winners" list updates.

There's no caller audio in the core game; it's a card-based interaction. (Recorded caller voices are a possible later feature.)

## 4. The log — the rules of the station

### 4.1 Show clock

Length is 15, 30 or 60 minutes, or **Open** (run until you stop). The clock always runs at real speed.

- **Scheduled** (default for new players): the show starts a few minutes before the top of an hour, so every show includes a legal ID.
- **Real time:** the show starts now, on real Canton time. The start screen offers **"Start at :55"** (wait for the next top of the hour) or **"Start now."** The log is generated for the actual time window, so a 15-minute show from 10:20 to 10:35 has no legal ID in it and isn't flagged for one.

### 4.2 The program log

Generated before the shift from a **log template** and printed, styled like a tractor-feed printout. Each hour lists:

| Time | Event | Detail |
|---|---|---|
| :00 | **LEGAL ID** | Mandatory: call letters plus city of license, at the top of the hour |
| :00 | XMTR READING | Mandatory, taken hourly |
| ~ | MUSIC — HIGH | Tempo slot |
| ~ | MUSIC — MID | |
| ~ | MUSIC — LOW | |
| :12 | STOP SET A | Cart numbers listed: spot, spot, PSA |
| ~ | LIVE READ | Copy-book number: sponsor or PSA script read live (§15) |
| ~ | WEATHER | From the wire sheet, plus the current temperature |
| ~ | CONTEST | Prize phone or trivia: announce now, winner in a later break |
| … | … | … |

**The hour clock (the "hot clock").** Every log hour is built from a template:

| Element | Target | Window (on time) | Late | Missed |
|---|---|---|---|---|
| Legal ID | :00 | :58–:02 | :02–:10 | not by :10 |
| Stop set A | :15 | :12–:20 | to :30 | not in the hour |
| Stop set B | :30 | :27–:35 | to :45 | not in the hour |
| Stop set C | :45 | :42–:50 | to :58 | not in the hour |
| Weather | :20, :50 | ±8 min | — | not in the half-hour |
| Live read / contest | Where scheduled | ±10 min | — | not in the hour |
| Transmitter reading | :00 | :55–:10 | to :20 | not in the hour |

Music fills the space between: the generator lays out tempo slots from the template, but the jock decides when to break, so actual song lengths never break the log. The PD memo judges against these windows. Every number is a setting.

**Rotation:** the default is **HIGH → MID → LOW**, repeating.

**Discretion:** playing two HIGH records in a row is allowed. It gets logged as a **deviation** with a small mark in the margin, and the PD memo notes it, without praise. Other deviations (LOW–LOW, skipping a bin entirely) are also allowed but flagged more firmly.

**Commercials are never optional.** A missed spot is the most serious log violation, because to a real station that's lost revenue and a make-good.

**The log only schedules what exists.** If the cart rack has no spot for a slot (for example, on day one, before you've produced anything), the generator turns that slot into a **LIVE READ** from the copy binder instead. This is period-correct: small stations read plenty of spots live.

**Legal ID:** at the top of the hour, as close to :00 as practical at a natural break, with the full station ID read live or played from an ID cart. If it's missing or late, it's flagged.

**Initials:** you initial each event as it airs. The log records the actual air time beside the scheduled time.

### 4.3 Transmitter readings

Taken **hourly** and written into the log. You walk to the enclosed porch, where the transmitter cabinet has analog meters:

- PA plate voltage
- PA plate current
- Forward power
- Reflected power
- Modulation
- Frequency deviation, or a frequency monitor
- Tower lights status

While you're on the porch you hear the program faintly through a small speaker on the transmitter rack (the room sound changes). You can't open the mic from the porch. If you leave the studio with the mic toggle up, it stays live, and the PD memo calls out the open mic and the dead air.

The values drift slightly over the shift. You read them and enter them in the log fields. Out-of-tolerance readings (rare, and optional as a difficulty setting) would call for a logged note to the engineer. Skipping a reading gets flagged.

### 4.4 End of shift: the PD memo

When the show ends, the office prints a short memo in the program director's dry voice. It covers:

- spots aired versus logged,
- legal ID timing,
- rotation deviations,
- dead air (anything over two seconds),
- whether you talked over vocals (only on records where you've marked the post, §6.3),
- transmitter readings taken.

It's feedback, not a score.

### 4.5 The content library (where all the words come from)

The sim needs a steady supply of fictional words:
- live-read copy and PSAs,
- forecast sheets and sports scores,
- bulletin-board items,
- contest callers,
- PD memo lines.

**The core game ships with a hand-written, template-based content library and needs no AI and no server:**

- **Fictional sponsors** around Canton, Quincy, Hannibal and Keokuk: a feed store, a car dealer, a supper club, an appliance store, a sporting-goods shop. Each has a few copy variants with fill-in slots (date, sale item, price).
- **PSA templates:** fun runs, fish fries, blood drives, library sales, scholarship deadlines.
- **Forecast phrasing** generated from the weather model (§3.6) in 1980s wire style, with temperatures and the deliberate forecast error.
- **Sports scores:** fictional team names and plausible scores (no real leagues or teams).
- **Callers:** pools of period first names and real area town names (Canton, LaGrange, Palmyra, Quincy, Hannibal, Warsaw, Keokuk), combined at random.
- **PD memo lines and bulletin-board items:** a written phrase bank in the PD's dry voice.

Templates are plain JSON in the repo, so new copy can be written and added the same way.

**Optional AI copy desk (later phase):** bring your own API key, stored only in your browser, used directly from the browser. It writes fresh copy in the same formats. No KV103 server is ever involved.

**Day one:** the log falls back to live reads when the cart rack is empty (§4.2), so a new player can run a complete, legal shift before producing a single cart.

---

## 5. The production studio

A second, simpler board with one mic, two "playback" sources (a music-bed player and a reel-to-reel style recorder), and one cart recorder. It's a small multitrack editor dressed as 1988 gear.

**Workflow:**
1. Choose a **music bed** (any audio file you mark as a bed) and a **cart type** (SPOT, PSA, ID, BUMPER or PROMO).
2. **Record** your voice over the bed live: bed down under the voice, up at the end.
3. **Trim and fade** on a simple waveform view, shown as a reel-to-reel splicing block.
4. **Dub to cart:** the result is printed through the prod chain and saved as a cart.
5. **Label the cart:** title, client, length (auto), type, and optional start and kill dates. Kill dates keep stale spots off the log.
6. The cart appears in the **air studio rack**, as if you'd carried it down the hall.

You can also **import** a finished audio file straight to cart, for spots you made elsewhere.

**Optional, later phase:** a **copy desk** that drafts spot copy for fictional local clients. Examples: a feed store, a car dealer in Quincy, a supper club across the river. The copy is generated by an LLM, voiced by you or by text-to-speech. This is off by default; the core loop is your voice.

---

## 6. Library — stocking the shelves

### 6.1 Import

- **Point at a folder** (Chrome/Edge: File System Access API). The app keeps a persistent handle and reads files in place without copying. New files dropped into the folder appear on the next scan.
- **Fallback:** a drag-and-drop or file picker for other browsers, which copies files into the browser's private file storage (OPFS). The app asks the browser to keep that storage permanent and shows how much space is used and left. Browsers may refuse or limit space, so for large libraries (more than a few GB), Chrome or Edge with the folder method is the supported path, and the import screen says so.
- **Permissions:** Chrome and Edge may ask you to re-approve folder access when you start a new session. That's one click, and the app explains why it's asking.
- Formats: MP3 (primary), WAV, AAC/M4A and FLAC where the browser decodes them.

### 6.2 Analysis (once, at import, in a worker)

- **Tags:** artist, title, year, album, and BPM if present (ID3 / Vorbis comments).
- **Leading/trailing silence trim:** detect the first and last audible sample and store offsets. This removes encoder padding and rip dead air so cueing is tight.
- **Tempo estimate** when there's no BPM tag. This suggests a bin: HIGH, MID or LOW, with thresholds you can configure.
- **Ending guess:** cold or fade, from the shape of the energy envelope over the last few seconds.
- **Loudness:** measured (integrated LUFS) and stored, so records play at consistent levels without you riding every pot.

### 6.3 Library prep (the office)

A table of every record: artist, title, year, bin, **intro (post) time**, ending, and loudness. Things you can do there:

- **Mark the post:** play from the top and tap a key when the vocal comes in. The intro time is stored and printed on the 45 label.
- Override the bin. Mark a song as a **music bed** for production use. Exclude songs from rotation.
- Make a 45's label: the app generates a period-plausible paper label (fictional label names) with the title, artist and intro time.

---

## 7. Audio engine

Everything runs in the Web Audio API. Custom processing lives in AudioWorklets.

### 7.1 Signal graph

**Principle: record dry, render later.** Everything the player hears live is a *preview*. What's saved is dry audio plus a timeline, and the finished tape is rendered at export time with whatever sound profile and cut you choose.

```
LIVE (what you hear)
TT1, TT2 ──(pots)──► MUSIC BUS ─┐
CART1-3  ──(pots)──► TALK BUS ──┼─► PROGRAM ─► air-chain preview (era profile) ─┐
MIC ─(mic chain)─(toggle·pot)─► TALK BUS                                         ├─► OUTPUT
MIC ─(direct, low-latency, unprocessed)─► self-monitor (only while toggle up) ───┤   (monitors or
cue detents ─► CUE BUS ────────────────────────────────────────────────────────┘    headphones mix, §3.1)

RECORDED (what's saved), streamed to disk in chunks
MUSIC BUS (post-pot, dry) ──► music stem
TALK BUS  (post-pot, dry) ──► talk stem
event timeline: every pot move, toggle, cart start/stop, record start/stop, log event

EXPORT (offline render)
music stem + talk stem ──► mix ──► era profile (air chain + tape) or Pure ──► cut (Full / Scoped / Talk-only) ──► WAV / MP3
```

### 7.2 Mic chain

- Browser capture with **echo cancellation, noise suppression and auto-gain all off**.
- High-pass filter, then a gentle proximity-style low-mid lift and presence bump, then a compressor, then a de-esser (optional).
- **Self-monitoring** goes through a separate direct path that skips the air chain (whose look-ahead adds delay), so you hear your voice with only the browser's minimum round-trip delay. Settings show the measured input and output latency.
- **Headphones are assumed while the mic is live** (§3.5). The app can't detect headphones, so it asks rather than guessing, and warns about Bluetooth-sized output latency.

### 7.3 Turntable model

- Varispeed playback (sample-accurate resampling in a worklet) supports platter startup ramp, scrubbing during cueing, and slip-cue release.
- **Memory:** a decoded 4-minute stereo song is about 90 MB in the browser's working format. Each deck holds only its loaded record. Decoding starts the moment a sleeve is pulled from the shelf, so the record is ready by the time it's on the platter; the "to refile" record is released from memory.
- Optional subtle vinyl character: surface noise and a slight high-end rolloff. Off by default, since the source files aren't vinyl.

### 7.4 Sound profiles: what the tape sounds like

**Default: "Devereuxville 1982."** Out of the box, KV103 sounds like the 1982 KQ102 aircheck (§15). It's an off-air FM signal recorded to cassette:
- darker on top,
- audible hiss, with the noise partly in the stereo difference,
- moderate rather than crushed density,
- a soft low end.

The §15.2 measurements are the calibration targets for this profile.

**Era profiles.** A year selector steps the sound forward, slightly better each year, the way station gear and home decks improved through the decade:

| Profile | Character |
|---|---|
| **1982 — Devereuxville** (default) | The reference tape: dark, hissy, warm |
| **1984** | A touch more top end, slightly less hiss |
| **1986** | Brighter, tighter low end, processing a bit denser |
| **1988** | The KV103 "house" sound of Chris's era: a clean Type II tape, a punchy FM processor |
| **1990** | The best tape off the best receiver: open highs, low noise, still unmistakably FM |

Between profiles, settings interpolate (high-frequency rolloff, hiss level, processor density, wow and flutter), so the year can be any value from 1982 to 1990, not just these five.

**Pure.** No FM air chain and no tape emulation, just the clean board feed. This is for when you want your music and voice exactly as recorded. It's available for every export cut (§7.7).

### 7.5 Air chain (inside the era profiles)

An approximation of a late-80s FM processor of the Optimod 8100 sort, in stages:

1. **Slow AGC:** program-level riding.
2. **Multiband compressor:** three to five bands. This is the dense "radio" sound.
3. **Pre-emphasis-aware high-frequency limiting** (75 µs).
4. **Safety clipper.**
5. **15 kHz low-pass**, as the FM stereo band limits.

Its settings come from the era profile (§7.4); the 1982 profile is deliberately gentle, with a crest factor around 13–15 dB per §15.2. Tuning is by ear, A/B against the Devereuxville tape.

### 7.6 Tape emulation (inside the era profiles)

The off-air signal goes through a cassette model. Each tape type has a profile:

| Tape | Character |
|---|---|
| **Vexor C II** (chrome, Type II) | Clean highs, low hiss, mild head bump |
| **Vexor M II** (metal, Type IV) | Highest headroom, the most "hot" sound |
| **Off-brand Type I** (bonus, ferric) | Duller highs, more hiss — the tape you found in a drawer |

The model covers: record EQ and saturation, hiss (with optional noise reduction on or off), wow and flutter, a low-frequency head bump, high-frequency loss, and small channel azimuth error.

The era profile sets the baseline (the receiver, the deck, the year); the tape type adjusts on top of it. A Vexor M II in the 1982 profile is still a 1982 off-air recording, just a little cleaner.

### 7.7 Recording and export

- **Recording:** recorder worklets capture the dry **music** and **talk** stems (§7.1) and stream them to the browser's private file storage (OPFS) in short chunks as 24-bit audio. Nothing large is held in memory, so a 60-minute or open-ended show is safe. An hour is roughly 1 GB for both stems together at 48 kHz.
- **Crash recovery:** if the tab or browser dies mid-shift, the chunks and timeline already written survive. On next launch the office offers to recover the partial tape.
- **Mic timing correction:** the browser's measured input latency is subtracted from the talk stem's timeline, so your voice lines up with the music on the tape exactly as you heard it.
- Export **WAV** (master) and **MP3** (encoded in a worker). Rendering happens offline at export (faster than real time) with the chosen sound profile (§7.4) and cut.
- **Three cuts of every show,** chosen at export. All of them are built from the same dry stems plus the event timeline the engine keeps: when each song, cart and mic open started and stopped.

| Cut | What's on it | Default use |
|---|---|---|
| **Full shift** | Everything, songs complete | Personal listening. This is the default for your own tape shelf |
| **Scoped aircheck** | Talk breaks with song heads and tails trimmed to N seconds (default 3 seconds; adjustable 0–10), crossfaded. The Devereuxville format | Reliving the talk; sharing with friends |
| **Talk only** | Mic-open segments and carts: PSAs, spots, IDs, sweepers. An **Include carts** toggle (on by default) lets you drop them for a pure-voice tape. Carts whose bed is flagged as a commercial song get a warning, or can be skipped automatically. Songs are removed completely, with a short fade into the break and out of it | Sharing safely; reviewing your own talk breaks |

- **Copyright notice:** shown once per export of the Full or Scoped cut. It's plain and short, not a wall of legalese: *"This tape contains commercial recordings. Keep it for personal use. Sharing it publicly, even short song excerpts, can infringe copyright."* There's a "don't show again for personal exports" checkbox. Talk-only exports skip the notice.
- **Stems:** the two dry stems are what make the cuts possible; music can't be removed from under your voice after the fact without them. Each cut is mixed first and *then* processed through the air chain and tape in one pass, because the station processing reacts to everything playing at once. Processing stems separately would sound wrong.
- **Talk-only safety:** music under the mic (talking over an intro or outro) counts as music. In the Talk-only cut, the music channels are muted for the whole break, so only your voice and your own carts remain. The music bed under a prod spot is yours if you made the bed; flag beds made from commercial songs.

---

## 8. The tape shelf

Finished shows go on a shelf in the office as cassettes with **J-cards**: station, DJ name, date, show length, tape type, and a hand-written-style track list from the log. Click a cassette to play it back, download WAV/MP3 (full or scoped), or print the J-card and log as a PDF.

---

## 9. Controls

- **Mouse and keyboard** for everything, with a full keyboard map: pots, cart starts, turntable starts, mic toggle.
- **Keyboard cueing and slip-cue** (per turntable): with the deck focused, **← / →** scrub the record (fine with Shift); **Space held** = hold the record; **S** = start the platter (it spins under your held record); **release Space** = let the record go. Without Space held, **S** is a plain start with the wow-in.
- **MIDI controllers** via Web MIDI, with a "MIDI learn" mapping screen. A cheap fader box gives real pots and keys, which is the single biggest boost to feel. Chrome/Edge only.
- **Touch** on tablets is a nice-to-have, not a target.

---

## 10. Accessibility

The equipment is visual and skeuomorphic, but everything must be operable and announced:

- Every control is a real focusable element with an accessible name and value ("Turntable 1 pot, 7 of 10"). Pots act as sliders with arrow-key control.
- An **operator panel** mode: a plain list of channels, decks and log events, usable with a screen reader.
- Status announcements through a live region: "Cart 2 ready", "Record ending in 10 seconds", "Top of hour in 30 seconds".
- Reduced-motion setting: no platter animation, no wobbling needle meters.
- Color is never the only signal; ON AIR, READY and flagged log entries also use text or shape.

---

## 11. Tech stack

| Layer | Choice | Notes |
|---|---|---|
| Framework | **Nuxt 4**, SPA mode (`ssr: false`) | There's no server-side work; everything is client-side audio |
| UI chrome | **Nuxt UI v4** | Office screens, settings, tables, dialogs |
| Equipment | Custom **SVG** components | Board, turntables, carts, meters, transmitter |
| Audio | Web Audio API + **AudioWorklets** | Varispeed turntables, air chain, tape emu, recorder |
| Background work | Web Workers | Analysis (tempo, silence, loudness), MP3 encoding |
| Storage | IndexedDB (via a small wrapper) + **OPFS** | IndexedDB: library metadata, logs, tape-shelf index, folder handles. OPFS: recorded stems (streamed in chunks), carts' audio, and the fallback music library. Music is read in place via File System Access handles in Chrome/Edge |
| Package manager | **pnpm** | |
| Hosting | **Netlify** (static) | No backend, database or functions needed |

**Browser target:** desktop Chrome/Edge is primary (File System Access, Web MIDI, audio output device selection). Firefox and Safari get a degraded mode: file-picker import and no MIDI.

**Not SQLite:** the data is per-user and lives in the browser. There is nothing to sync.

---

## 12. Phases

| Phase | Goal | Done when |
|---|---|---|
| **1. Audio core** | Board (MIC, TT1, TT2, MON, CART1), mic toggle with monitor/headphone switching and direct self-monitoring, dry music/talk stems streamed to OPFS with event timeline and input-latency correction, WAV export (Pure only); folder import with tags and silence trim | You record a crude 5-minute show with music, talk and one spot, hear yourself while talking, and the WAV lines up |
| **2. The room** | Air studio in SVG; cue detents; turntable cueing physics (scrub, back-cue, startup ramp, slip-cue, keyboard slip-cue); 3 carts with auto-recue; 45 shelves with front-to-back rotation; boom mic | Starting a record feels like starting a record |
| **3. The log** | Show clock (Scheduled/Real time, Canton time, 1980s calendar), hot clock, log generation, rotation rules, mandatory spots and legal ID, live-read fallback, initials, deviations, PD memo; content library v1 (copy, PSAs, forecast text, memo lines) | A 30-minute show on day one produces a filled-out log and a memo |
| **4. Prod studio** | Bed + voice recording, trim/fade, dub to cart, labels, kill dates | You make a spot and it airs from the rack |
| **5. The sound** | Mic chain, era profiles (1982 Devereuxville default → 1990), Pure, Vexor tape emulation, offline rendering of Full/Scoped/Talk-only cuts, MP3 export, crash recovery, tape shelf with J-cards | The 1982 tape A/Bs convincingly against Devereuxville |
| **6. The house** | Window with real-time sky and seasonal weather model, forecast sheet, thermometer, bulletin board, prize phone, office, transmitter porch, room navigation, title screen, MIDI learn, accessibility pass | The full shift loop works |
| **7. Optional** | AI copy desk (bring your own key), live Canton weather, caller audio, network news aux feed, second output device for monitors | — |

---

## 13. Non-goals

- Live streaming or real broadcast.
- Multi-user or cloud accounts.
- DRM-protected sources (Apple Music, Spotify streams).
- Automation. You are the automation.

---

## 14. Open questions and risks

1. **Hearing yourself late:** the biggest risk to feel. Browser round-trip delay on wired headphones is usually tolerable; Bluetooth isn't. Prototype in Phase 1 on Chris's own machine, wired and Bluetooth, before building anything else on top.
2. **Cueing feel with a mouse:** needs prototyping early in Phase 2. MIDI is the fallback for feel.
3. **Tempo estimation accuracy:** fine for bin suggestions, never authoritative; you override.
4. **Air chain tuning:** subjective. Only 1982 has a measured reference (§15). The 1984–1990 profiles are informed guesses until late-80s airchecks are found and measured (archive.org is the first place to look).
5. **Board styling:** a generic rotary broadcast console, period-plausible, with no manufacturer names or logos on the equipment.
6. **Sharing tapes:** Full and Scoped tapes contain commercial recordings; whether a particular use is allowed is a legal question, not something the app decides. The app's job is the plain notice in §7.7 and a Talk-only cut that contains none. Publishing shows with commercial music is a licensing matter; Mixcloud-style platforms are the usual route.
7. **Anachronistic songs:** with the station year set (§3.6), a record whose release year is later than the station year could show a small warning on its label. Off by default.
8. **Browser storage limits:** OPFS quotas vary by browser and disk; the recorder must handle a "disk full" error mid-show gracefully (stop recording, keep the tape so far, tell the player).

---

## 15. Reference aircheck: "Devereuxville," KQ102, September 23, 1982

Source: Bob Devereux's overnight shift (to 2 a.m.), a scoped cassette of 32 talk breaks, 9–62 seconds each, about 18 minutes in all (archive.org item `DevereuxvilleKq102-ThursdaySeptember231982`). It was transcribed and measured with signal analysis, so these are real targets, not guesses.

### 15.1 What a break actually contained

Almost every break follows one formula: **back-sell → content → forward-sell → "on KQ102."**

Example shape: "That's Take It Away… [copy] … Music right now from Heart, this is Little Queen on KQ102."

The content items, roughly in order of frequency:

| Element | How it was done | Design impact |
|---|---|---|
| **Sponsor live reads** | The Miller Week / Miller High Life copy was read live about six times in four hours, and flubbed and joked about each time ("I blow it every time") | **New log event type: LIVE READ.** A copy book on the clipboard holds the scripts. The log says *read copy #12 here*, not *play cart*. The flubs are the charm, and they stay on the tape |
| **PSAs read live** | Fun run, chili cook-off, arts festival, engineering scholarship, correspondence course | Same copy book. PSAs can be carts *or* live copy |
| **Weather** | Same forecast every half-hour or so, with the current temperature and a running bit ("beautiful downtown Devereuxville") | A **wire sheet** with the forecast, and an outside thermometer that drifts during the night. Weather is a log event |
| **Sports scores** | Pennant-race scores updated through the night | Optional wire sheet of period-style scores, all fictional |
| **Prize phone** | "Caller number 7," the phone number given twice, then a separate winner break with the name and town | **Contest events in the log.** A phone with lines that light up. You announce the contest, then the winner, from a pre-generated caller (fictional names, real-sounding area towns) |
| **Trivia** | Question break, then a winner break | Same mechanism as the prize phone |
| **Requests and dedications** | "Send this one out to the folks at…" | Optional request slips on the console |
| **Time checks** | "It's 11:03…" or "1:25, this is Friday, isn't it?" | The wall clock exists for this |
| **Sweepers and jock promos** | A produced "KQ102, where you'll hear Bob Devereux" | A cart type: **SWEEPER** / **JOCK PROMO** |
| **Format handoff** | The 2–6 a.m. satellite overnight service, commercial-free, gets plugged | Optional end-of-shift event |

**Implication:** live talk and live copy are the heart of the job. Carts are only part of it. The log needs to schedule LIVE READ, WEATHER and CONTEST events alongside the music and cart slots, and the PD memo should check that live reads were done, not how cleanly.

### 15.2 How it sounds (measured)

These measurements come from the 44.1 kHz FLAC transfer of an off-air cassette, averaged over all segments.

| Measure | Value | Meaning for the tape emulation |
|---|---|---|
| Overall tilt | About −10 dB at 1 kHz, −24 at 4 kHz, −35 at 8 kHz, −40 at 10 kHz (relative to the 100–200 Hz peak) | **Much darker than modern audio.** The top octaves roll off steeply. The tape models need a stronger high-frequency loss than a "clean" cassette preset would suggest |
| Low end | Full to about 60 Hz, −6 dB at 50, −14 at 40, −23 at 30 | A gentle high-pass around 40–50 Hz |
| Noise floor | 31–42 dB below peak in pauses | **Clearly audible hiss.** The off-air path and cassette together sit around −35 dB. Hiss in the emulation should be obvious, not subtle |
| Crest factor | 12.5–15.8 dB | Processed but not crushed. The "Small-Market" air-chain preset should be **gentler** than a modern loudness-war setting |
| Stereo | L/R correlation 0.4–0.94; side channel 4–15 dB below mid | It's stereo, but noisy. FM stereo puts its noise in the L−R difference, so the hiss should be partly *uncorrelated* between channels |
| Artifacts | Faint comb of tones from 16.7–21 kHz, spaced about 727 Hz | Almost certainly from the digitizing or off-air pickup. **Don't emulate it** |

**Calibration caveat:** these numbers describe the *whole* signal: the songs and Bob's voice *plus* the receiver and tape. Music is naturally darker on top, so the tilt must not be copied as an EQ curve (that would double the darkness). The method is to render similar material (early-80s rock plus a voice) through the 1982 profile and match its *long-term* spectrum, noise floor and crest factor to these figures.

The upload itself is a scoped aircheck, songs faded in and out around the talk. That's exactly the format §7.7 proposes. It's the target output format, confirmed by the real thing.
