# KV103 — Claude Code Kickoff Prompt

Paste everything below the line into Claude Code at the root of the `cschweda/kv103` repo. The design doc is already at `docs/design.md`, with its concept renderings in `docs/renderings/`.

---

```
You're starting a new project: KV103, a browser-based simulator of a 1988
small-market classic rock radio station. The player cues 45s on two turntables,
plays spots from cart machines, talks over intros on a live mic, follows a
printed program log, and records the shift as an aircheck tape.

The complete design is in docs/design.md. Read all of it before writing any
code. It is the source of truth; if something in this prompt conflicts with
it, the design doc wins, and you should point out the conflict.

## Your job right now: Phase 1 only — "Audio core"

Build the smallest thing that proves the audio engine. Phase 1 has NO
skeuomorphic equipment art, NO log, NO prod studio, NO air chain or tape
emulation. Plain, well-labeled Nuxt UI controls are fine. Later phases build
the room on top of this engine, so get the engine's shape right.

### Phase 1 scope

1. **Project setup**
   - Nuxt 4, SPA mode (ssr: false), Nuxt UI v4, TypeScript strict, pnpm.
   - Static deploy target: Netlify. No server routes, no database.
   - Vitest for unit tests of pure logic (analysis, rotation math, etc.).

2. **Library import**
   - "Choose music folder" using the File System Access API (Chrome/Edge);
     persist the directory handle in IndexedDB and re-request permission on
     load. Fallback: a multi-file picker that stores files in IndexedDB.
   - Read tags (artist, title, year, BPM if present) in a Web Worker.
   - Detect leading/trailing silence and store start/end offsets in ms.
   - Store library metadata in IndexedDB. Show it in a simple table.

3. **Audio engine** (a framework-independent TypeScript module under
   `engine/`, with a thin composable for Vue to use it)
   - One AudioContext owned by the engine.
   - Board layout per design doc §3.1, pots left to right: MIC, TT1, TT2,
     MONITOR (center), CART1–3. Phase 1 needs MIC, TT1, TT2, MONITOR, CART1.
   - Each source pot: gain to program; fully counter-clockwise = cue detent
     (routes to the cue bus instead of program).
   - MIC TOGGLE (separate from the mic pot): up = mic live to program,
     ON AIR state true, "studio monitors" cut; down = reverse.
   - One physical output (design doc §3.1 table): toggle down = "monitors"
     mix (program + cue) at the MON pot level; toggle up = "headphones" mix
     (program + cue + your own voice) at a headphone-level setting.
   - Self-monitoring: the mic also feeds a DIRECT, unprocessed, low-latency
     path into the headphones mix while the toggle is up (setting to turn
     it off). Show AudioContext baseLatency/outputLatency and the input
     latency in Settings; warn when output latency looks like Bluetooth.
     Headphones are assumed while the mic is live; don't try to detect them.
   - Program bus → internal program trim (a setting, no front-panel pot)
     → VU meter. In Phase 1 there is no air chain; output is "Pure".
   - Turntable decks: load a track (honoring the silence-trim offsets),
     play, stop, show elapsed/remaining. Design the deck so Phase 2 can add
     varispeed (startup ramp, scrubbing, slip-cue) without a rewrite —
     plan for an AudioWorklet-based playback node, even if Phase 1 uses a
     simpler source.
   - Cart deck: load an audio file as a cart, play to end, auto-recue,
     READY state.
   - Mic: getUserMedia with echoCancellation, noiseSuppression and
     autoGainControl all OFF. Show measured/estimated latency.
   - Meter: program level (a simple VU-style averaging meter is fine).

4. **Recording — record dry, render later** (design doc §7.1, §7.7)
   - Two AudioWorklet recorders capture the dry, post-pot MUSIC bus
     (turntables) and TALK bus (mic + carts) and stream them to OPFS in
     short chunks (24-bit). Never hold a whole show in memory.
   - Keep an event timeline (pot moves, toggle, deck/cart start/stop)
     alongside, also persisted incrementally.
   - Correct the talk stem for measured input latency so voice and music
     line up on the tape as heard.
   - Record / Stop, then export: mix the two stems offline and download a
     WAV. Phase 1 export is "Pure" only (no air chain/tape yet), but the
     export path must be the offline-render pipeline later phases extend.
   - If the tab dies mid-show, the chunks written so far must be
     recoverable on next launch (a basic "recover tape" prompt is enough).
   - Handle a storage-quota error by stopping cleanly and keeping what's
     recorded.

5. **Accessibility from day one**
   - Every control has an accessible name and value; pots are sliders with
     arrow-key control, and the cue detent is announced as part of the
     pot's value ("Turntable 1, cue"). The mic toggle is a switch
     (role="switch", aria-checked) that also announces "On air"/"Off air".
   - A polite live region announces deck state changes ("Cart 1 ready").
   - Full keyboard operation; document the key map in the README.

### Done when

I can: point the app at my MP3 folder, see my songs, load one on TT1 and one
on TT2, load a cart, flip the mic toggle and hear myself in my (wired)
headphones over the music without a distracting delay, record a 5-minute
show segueing between two songs with talk over the intro and a spot in the
middle, and download a WAV where my voice lines up with the music and
there are no clicks at starts/stops. Killing the tab mid-show and
relaunching offers to recover the tape.

## Working rules

- **Verify library APIs before using them.** Use Context7 (or the official
  docs) for Nuxt 4, Nuxt UI v4, and any audio/tag/IndexedDB library you pick
  — don't rely on memory for their APIs.
- Prefer the platform (Web Audio, AudioWorklet, File System Access,
  IndexedDB) over dependencies. Before adding any dependency, tell me what
  it is, why, and its size.
- Keep the engine free of Vue imports so it can be tested and reused.
- Small commits with clear messages. Do NOT add Claude as a co-author:
  no "Co-Authored-By" lines and no session trailers in commit messages.
- The README already exists (project overview, status, og:image). Update
  it rather than replacing it: add setup/run commands, browser support
  (Chrome/Edge primary; Firefox/Safari degraded) and the key map, and
  move the Status section to "Phase 1 in progress".

## Before you start

1. Read docs/design.md.
2. Reply with a short plan: folder structure, the engine's public API
   (types and method names), which dependencies you propose (if any), and
   anything in the design you think is wrong, unclear, or risky for
   Phase 1.
3. Wait for my OK, then build.
```

---

## Why the prompt is structured this way

- **Phase 1 only, scoped tight.** The temptation with this project is to start with the gorgeous turntable art. The prompt holds Claude Code to the engine, because everything later sits on it.
- **Engine isolated from Vue.** The audio graph is the hard, long-lived part. Keeping it framework-free makes it testable and keeps Phase 2's varispeed rewrite contained.
- **Phase 2 is named in advance.** Telling Claude Code that slip-cueing is coming stops it from painting the decks into a corner with a simple buffer source.
- **Plan-then-wait.** You see the API and the dependency list before any code exists, which is the cheapest moment to redirect.
- **Your standing rules are baked in:** pnpm, Nuxt 4 + Nuxt UI v4, Netlify static, no co-author trailers, accessibility from the start, Context7 checks.
