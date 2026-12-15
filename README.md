# Lantern Cove — Spot the Difference

[![Make.fun](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![Rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/Jhoni1098/best-spot-the-difference-game-20261215-0400/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![Reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/Jhoni1098/best-spot-the-difference-game-20261215-0400/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

A cozy spot-the-difference game in one static page — no build step, no network,
no assets. Every picture is drawn live on canvas.

Four hand-drawn scenes, each hiding more differences than the last:

1. **Harbor at Dusk** — 8 differences, 2:30
2. **Lantern Market** — 9 differences, 2:50
3. **Moonlit Garden** — 10 differences, 3:10
4. **Snowy Village** — 11 differences, 3:30

Click either picture where the twins disagree and a gold ring marks the find
on both. Quick finds build combo bonuses; wrong clicks cost one of five
hearts; three hints per scene ring a hiding spot in teal. Beat the lanterns'
countdown for a time bonus and up to three stars per scene.

**Controls:** mouse to click · arrow keys move the lens, `Tab` switches
picture, `Enter` marks · `H` hint · `P` pause · `M` mute · `1`–`4` jump scenes.
Sound is synthesized with WebAudio — chimes that rise with your combo.

## Run it

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # hand-in: copies game/ + screenshots/, writes dossier.json
```

Deterministic screenshot states live behind `?shot=cover|start|garden|winter|win`.
