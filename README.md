# Copperton

**A 3D property-trading board game that runs in the browser. The board is on the TV, your phone is the controller.**

[Website](https://copperton.app) · Public release: **December 18, 2026** · Free · English and Polish

<img width="3840" height="2160" alt="copperton-epic-dzien-3840x2160 (13)" src="https://github.com/user-attachments/assets/27fa9b3d-ef60-4178-85cd-55fd1bbcc788" />


Copperton is a board game about buying land, building and collecting rent in a living 1920s city. The board is rendered in 3D on a shared screen (a computer, ideally connected to a TV). Every player scans a QR code and plays from the phone browser. No app to install.

This repository is a project page. The game's source code is not public.

## What you get

- **Phone as a controller.** Up to 6 players at one screen. Your cash, cards and trades stay private on your phone.
- **Online rooms.** Play with friends who are somewhere else, or mix: two people at one screen plus friends online. Empty seats are taken by computer players.
- **A city that lives.** Day and night, weather, a tram, and buildings that go up round by round, with scaffolding and a crane.
- **More than rolling dice.** Auctions, trades with counter-offers, shares in other players' districts, loans and a pawn shop, secret missions, mayoral elections, town hall permits.
- **Events and disasters.** Festivals, tram strikes, fires, floods, earthquakes, and insurance against them.
- **Minigames** in the funfair: wheel of fortune, high striker, roulette, copper mine, shooting gallery.
- **Banker Penny**, a sarcastic talking copper coin who enjoys your debt more than you enjoy your hotel. Voiced characters in both languages.
- **Graphics levels** from Light (older laptops and tablets) to Ultra, plus an optional Epic add-on.

## Screenshots

**Epic graphics:**

| | | |
|:---:|:---:|:---:|
| <img src="epic-1.jpg" width="300" alt="Jail and the pawnshop"><br>Jail and the pawnshop | <img src="epic-2.jpg" width="300" alt="Mill Street and the stadium"><br>Mill Street and the stadium | <img src="epic-3.jpg" width="300" alt="Town Hall"><br>Town Hall |
| <img src="epic-4.jpg" width="300" alt="Town Hall and the tram"><br>Town Hall and the tram | <img src="epic-5.jpg" width="300" alt="The bank"><br>The bank | <img src="epic-6.jpg" width="300" alt="Merchants' Palace"><br>Merchants' Palace |
| <img src="epic-7.jpg" width="300" alt="Skyline with the tram"><br>Skyline with the tram | <img src="epic-8.jpg" width="300" alt="The city at night"><br>The city at night | <img src="epic-9.jpg" width="300" alt="The harbour at night"><br>The harbour at night |

**In the game (lower graphics level, not Epic):**

| | |
|:---:|:---:|
| <img src="auction.jpg" width="300" alt="Auction"><br>Auction | <img src="event.jpg" width="300" alt="Event in the city"><br>Event in the city |
| <img src="minigame.jpg" width="300" alt="Funfair minigame"><br>Funfair minigame | <img src="day-night.jpg" width="300" alt="Day and night"><br>Day and night |

**Gameplay (Polish version of the board):**

https://github.com/user-attachments/assets/53ce17a5-cb25-4ac1-ac60-5f64f3784a85

**Flyover of the city (Epic graphics):**

https://github.com/user-attachments/assets/395c4aa1-a2c2-4b30-b9d8-626efa390dd5

**Your phone is the controller:**

<img src="phone-card.png" width="300" alt="Plot card on the phone"> <img src="phone-auction.png" width="300" alt="Auction on the phone">

Trailer and more: https://copperton.app

## How it is built

People ask, so here is the short version.

**Game logic is separate from graphics.** The rules engine is plain JavaScript (ES modules) with no dependencies. It runs unchanged in the browser and in Node 22. It is deterministic: randomness comes from a seeded generator stored in the game state, so the same state and the same moves always give the same game. That makes replays and automated tests easy. Every number and rule variant lives in one rules file, so the economy can be tuned without touching the code.

**Every move goes through one gate.** The engine publishes the list of allowed moves for the current player. Anything else (from a phone, the network or a computer player) is rejected. All money moves through a single transfer function, and a ledger check confirms that no money appears from nowhere.

**The 3D view knows nothing about the rules.** It is built on three.js (r180, bundled, no CDN). The engine emits events (dice rolled, pawn moved, building started) and the view plays them as animations. Buildings and the city are generated in code from parameters. Epic has the most detailed models; lower levels use lighter versions of the same buildings.

**Phones are thin clients.** The big screen shows the board, and each phone gets only its own private view: your cash, your cards, your trades. The phone sends an intention ("buy", "bid 300") and the game accepts it only if it is on the list of allowed moves.

**The server is small on purpose.** One Node.js process with zero npm dependencies. It serves the game, keeps rooms over WebSockets and keeps them alive across restarts.

**Computer players** come in three levels. Medium and hard players value a trade by comparing their position before and after it: cash, property and the rent they expect to collect and pay over the next rounds. The same engine plays itself to check the rules: over a thousand simulated games run in every engine test before a release.

**Testing.** About a hundred test scripts: engine rules, economy, online play, disconnects, room limits, and headless browser runs of complete games with screenshots.

**Two languages from day one.** Every visible text lives in translation files. Nothing is hard-coded.

**Made with AI agents.** Copperton was designed by one person and built with a team of AI agents running on Anthropic models, mostly Claude Opus 5.5 and sometimes Claude Fable 5.2. The work happens in FabDesk, our own environment for working with AI agents. Character voices are AI-generated in both languages and so is the background music. From the first sketch to launch took about two weeks.

## The setup

Built at home, on our own hardware.

- **Home server** (Proxmox, in a 42U rack): AMD Threadripper 1950X (16 cores) on a Gigabyte X399 AORUS XTREME, 128 GB RAM, **2x NVIDIA Tesla V100 32 GB**, Lanberg 4U server case with Noctua NF-F12 industrialPPC-3000 cooling, Corsair RM1000x. The AI agents work here, and the V100s run automated full-game browser tests and recordings.
- **Workstation:** AMD Ryzen 9 9950X3D on an ASUS ProArt X870E, 32 GB RAM, NVIDIA RTX 5070 Ti, liquid cooling. Daily work in FabDesk, plus image experiments in ComfyUI.
- **Game server:** a VPS at OVH.
- **AI:** Claude Opus 5.5 and Claude Fable 5.2 through Claude Code, organised in FabDesk. Voices: ElevenLabs. Music: Gemini.

## Tech at a glance

| Part | Technology |
|---|---|
| 3D board and city | three.js r180, WebGL |
| Game engine | JavaScript ES modules, no dependencies, browser + Node 22 |
| Server | Node.js 22, WebSockets, no npm packages |
| Phone controller | plain web page, QR code to join |
| Languages | English, Polish |

## Links

- Website: https://copperton.app
- Publisher: Fabria Games
