# HSR Endgame Simulator

A desktop Honkai: Star Rail endgame simulator where I'm also training a neural network from scratch to see how the game's meta evolves on its own.

Built for testing Memory of Chaos (Floor 12) clears, running competitive draft matches with friends, or playing directly against an AI that learns without hardcoded tier lists.

## What it does

- **MoC 12 Combat Engine** — Deterministic Action Value (AV) turn-order simulation with multi-hit toughness break, Super Break, DoT, Follow-Ups, Memosprites, Elation, and full boss mechanics (currently 4.6 Floor 12: *Borisin Warhead: Hoolay* and *Blood of the Fallen God: Yabuli*).
- **PvP Draft (Local & Online P2P)** — 20-turn pick/ban draft under cost-limit rulesets (`Cipher Draft Cost`). Host or join rooms directly via room code with no central game server required.
- **Bring Your Own Account** — Play in **Free Mode** (full roster E0–E6), **Account • Roster** (only the characters and Eidolons you actually own), or **Account • Real Builds** by dropping in a `.json` export from Reliquary Archiver, Kel-Z HSR Scanner, or Fribbels HSR Optimizer.
- **Neural Draft AI & Meta Lab** — Draft against a neural network trained purely from kit interactions, draft budgets, and simulated MoC clears. Browse character performance, Top 10 teams, Eidolon value (E0–E6), and neural kit-compatibility duos in the AI Meta Lab.

## Play Online or Download

I completely get why most people don't want to run a closed-source `.exe` from a random GitHub repo. Honestly, I wouldn't either.

Because of that, you can run the full simulator directly in your browser with nothing to install:

- **Web Version (Recommended):** [Play in your browser](https://hsr-endgame-simulator.pages.dev) - runs entirely inside your browser's sandbox (Singleplayer, PvP Draft, Online P2P, Account JSON import, and Vs Neural AI).
- **Windows Desktop (.exe):** Grab it from the [Releases](../../releases) page if you prefer a local desktop app with offline asset caching.

## Download

Grab the latest Windows installer from the [Releases](../../releases) page.
