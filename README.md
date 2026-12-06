# Mech Royale Bot

An autonomous TypeScript bot for **Mech Royale**, a 16-mech battle-royale AI competition. Each match drops
16 bots into a shrinking arena, and the bot has to loot, fight and survive with no human input. Finals are
free-for-all, scored by placement (16 − place).

Built as a two-person team project. This is a fork of the team repository,
[25liujustin1/frag](https://github.com/25liujustin1/frag).

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

## How the bot plays

- **Aiming** (`src/aim.ts`): leads moving targets and corrects for projectile travel time.
- **Navigation** (`src/map/`): rasterizes the arena and finds paths around obstacles; the bot keeps moving toward the safe zone as it shrinks.
- **Game-mode detection:** works out from the kill feed whether it's in a team practice match or a free-for-all,
  then switches strategy. In a free-for-all it opens on the edge of the zone and lets other bots thin each other out.
- **Loot priority:** ranks weapon pickups (lasers first) and decides when a detour is worth the risk.
- **Threat assessment:** classifies nearby bots as passive or aggressive based on distance and how fast they're closing,
  and retreats at low health.
- **Tuning** (`params.json`): every behavior is driven by parameters, so versions can be compared and changed
  without touching code.

## Results

The team iterated through dozens of versions, testing each in a local simulator on paired seeds before
submitting. Best official practice score: **5.22**.

## Layout

```
src/        bot logic (main loop, aiming, map, game protocol)
params.json tuned behavior parameters
test/       recorded match stream for offline testing
tools/      benchmarking, replay and rendering scripts
arena/      local arena setup
Dockerfile  container used for submission
```
