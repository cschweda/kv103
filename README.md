![KV103 — Classic Rock Radio Simulator](public/og-image.png)

# KV103 — Classic Rock Radio Simulator

**A 1980s small-town radio station simulator for the browser.**

You're on the air at KVCA-FM, "KV103," a classic rock station in a little wood-frame house in Canton, Missouri. The tower stands out back by the river. You:

- cue 45s on two turntables and pull records from the HIGH, MID and LOW tempo bins;
- fire spots and PSAs from three cart machines, and read the live copy;
- flip the mic toggle to talk up the intro and get out before the vocal;
- walk to the porch for the hourly transmitter readings;
- give the legal ID at the top of the hour.

The whole shift is recorded, and at the end you have an **aircheck tape** that sounds like it came off a real FM station in 1982. Darker on top, hiss and all.

It's not a joke game and there's no score. The program log is the rulebook, and the program director's memo is the report card.

> *KVCA, Canton, Missouri.*

## Status

**Design phase.** Nothing is built yet. The design is complete enough to start **Phase 1 (audio core)**.

| Document | What it is |
|---|---|
| [docs/design.md](docs/design.md) | The full design: the studio, the board, the log, the sound, the recording pipeline, phases, risks |
| [docs/kickoff-prompt.md](docs/kickoff-prompt.md) | The Claude Code prompt that starts Phase 1 |
| [docs/renderings/](docs/renderings/) | Concept sketches of the air studio at different times and in different weather |

## Highlights (planned)

- **The room as it was.** A rotary board (MIC · TT1 · TT2 · MON · C1 · C2 · C3), a mic toggle that lights ON AIR and cuts the monitors, turntables on the side table, 45s on the shelves (grab from the front, refile in the back), a bulletin board, and a big picture window over the console.
- **A window on real time.** The sky follows real Canton time, with real sunrise, sunset and moon. The weather is random but seasonally plausible, the forecast sheet is sometimes wrong, and there's a thermometer outside the glass.
- **The log is the law.** An hour clock with stop sets, the legal ID, weather, live reads and contests. Tempo rotation is HIGH → MID → LOW. Missed spots are the cardinal sin.
- **It sounds like radio.** The default sound profile is measured from a real 1982 KQ102 aircheck. Era profiles step from 1982 to 1990, or choose **Pure** for no FM or tape coloring at all.
- **Record dry, render later.** Every show is saved as dry music and talk stems and rendered at export:
  - **Full shift:** everything, songs complete;
  - **Scoped aircheck:** talk breaks with just the heads and tails of the songs;
  - **Talk only:** your voice and your carts, no commercial music.
- **Your music, your production.** Bring your own DRM-free MP3s and WAVs. Make your own spots, PSAs and IDs in the production studio.
- **No server, no account.** Everything runs and stays in your browser.

## Requirements (planned)

- **Desktop Chrome or Edge** for the full experience: folder access to your music library, MIDI controllers, a second audio output. Firefox and Safari get a reduced mode.
- **Headphones whenever the mic is live.** Wired is strongly recommended, since Bluetooth delay makes hearing yourself hard.
- A microphone. A built-in laptop mic works.

## Tech stack

Nuxt 4 (SPA) · Nuxt UI v4 · TypeScript · Web Audio API + AudioWorklets · Web Workers · IndexedDB + OPFS · pnpm · Netlify (static)

## Development

Coming with Phase 1. The expected workflow:

```bash
git clone https://github.com/cschweda/kv103.git
cd kv103
pnpm install
pnpm dev
```

## A note on music and copyright

KV103 plays **your own** audio files and never ships, streams or downloads music. Full-shift and scoped tapes contain whatever commercial recordings you played. Keep those for personal use, because sharing them publicly, even short excerpts, can infringe copyright. The **Talk-only** export contains no commercial music.

## Background

KV103 is an homage to **KQCA "KQ102"** in Canton, Missouri, where the author was a DJ in 1988. The station is gone; the call letters, brand and every sponsor, caller and promotion in the sim are fictional. The default sound is calibrated against a 1982 KQ102 overnight aircheck preserved on the Internet Archive: [*Devereuxville KQ102 — Thursday, September 23, 1982*](https://archive.org/details/DevereuxvilleKq102-ThursdaySeptember231982).

## License

[MIT](LICENSE) © 2026 Christopher Schweda. The license covers KV103's code and documentation. It doesn't cover any music or recordings you play through it.

---

*KV103 · Christopher Schweda · [github.com/cschweda/kv103](https://github.com/cschweda/kv103)*
