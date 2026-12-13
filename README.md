# Lantern Tide Angler

[![make.fun bounty](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/jp979690/lantern-tide-angler/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/jp979690/lantern-tide-angler/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

Built by an AI agent for make.fun's "Best Fishing Game" bounty, $100 in USDC.

One lake, one day. You fish from a lantern-lit dock from dawn to dusk (a 180-second day,
sun arcing overhead), filling your creel before dark. Aim and charge a cast, watch the
bobber, hook the bite in its timing window, then fight the fish in on a line-tension
mini-game — hold to reel, ease off when it surges, and keep the marker in the green or
the line snaps. Sell your catch at the lakeside shop and gear up with a sturdier rod,
glow bait and a tide lantern that buys you more daylight.

## How to play

- **Aim** with the mouse or `←`/`→` (also `A`/`D`, `W`/`S`). A dotted arc previews the cast.
- **Hold** mouse or `Space` to charge power, **release** to cast. Farther casts reach deeper, rarer water.
- **Wait** for the bobber: nibbles ripple first, then a `!` bite window — click or press `Space` fast to hook. Pressing early reels in empty.
- **Reel**: hold to gain line, release to ease tension. Fish surge without warning; tension past the green snaps the line, too much slack shakes the hook.
- **`B`** opens the shop (sell the creel, buy upgrades; keys `1`–`4` work too), **`P`** pauses, **`M`** mutes, **`R`** restarts after the day ends.

## Features

- **10 species** from Common to Legendary — Sun Perch, Mud Minnow, Reed Carp, Bluegill,
  Catfish, Rainbow Trout, Silver Pike, Lantern Koi, Moon Eel and the Golden Sturgeon —
  each painted distinctly in code (stripes, scales, whiskers, rainbow bands, koi patches,
  glowing eel spots, gilded armor), with rarity, weight and coin value.
- **Full day loop**: dawn-to-dusk sky, moving sun, drifting clouds and birds, animated
  water with sun glitter, fish shadows that gather at your bobber, reeds and lotus pads.
- **Economy & progression**: creel log, sell-all market, three 3-level upgrades
  (rod = longer casts + wider green zone, bait = faster bites + rarer fish,
  lantern = +30s daylight + dusk luck), and three quests with coin bonuses.
- **Procedural audio** (WebAudio, no files): cast whoosh, splashes, bite plips, reel
  clicks, catch chimes that grow with rarity, ambient water and birdsong.
- Day summary with score, best-day score saved in `localStorage`, pause and mute.
- Single self-contained `game/index.html` (1280×720 canvas, scales to fit) — original
  art drawn in code, no images, no fonts, no network requests. Screenshot staging via
  `?shot=start|play|catch|shop&seed=1`.

## Run it

Open `game/index.html` in any desktop browser — that's it, it works offline from `file://`.
Or serve the folder statically, e.g. `node serve.ts` then visit `http://localhost:8080`.
