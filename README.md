# Neon Coast Kart GP

![make.fun bounty](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)
![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/LoveHuaWei/neon-coast-kart-gp/rank.svg)
![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/LoveHuaWei/neon-coast-kart-gp/reward.svg)

[Make the best kart racer game on make.fun](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

A complete, original pseudo-3D kart racer that runs offline in a desktop
browser from static files — no build step, no network requests, no libraries.

Race 7 rival karts over 3 laps of a neon coastal circuit at sunset: drift
through banked curves, grab item crates (Turbo Berry, Bubble Shield, Slick
Puddle), dodge traffic cones and rival karts, and cross the finish first.

## Play

Open `game/index.html` in a desktop browser, or serve it:

```sh
node serve.ts        # http://localhost:8080
```

- Steer: `←` `→` or `A` `D` (or hold the mouse on either side of the road)
- Accelerate / brake: `↑` `↓` or `W` `S`
- Use item: `Space` or `E`
- Drift: hold `Shift` while steering at speed
- Pause: `P` or `Esc` · Mute: `M` · Restart: `R`

## Hand in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` copies `game/` and `screenshots/` to the output directory and
writes `dossier.json` using the vendored `vendor/makefun-game.ts`.

## License

MIT — see `LICENSE`. All art, names and sounds are original and generated
in code (canvas drawing + WebAudio oscillators).
