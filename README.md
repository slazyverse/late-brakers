<div align="center">

<a href="https://slazyverse.github.io/late-brakers/"><img src="docs/media/cover.jpg" alt="Late Brakers: open-wheel cars racing through a corner" width="100%"></a>

# Late Brakers

**Twenty cars into one corner. Whoever brakes last goes first.**

A 3D open-wheel racing game that opens in a browser tab. No download, no account.

[![Play now](https://img.shields.io/badge/▶_Play_now-in_your_browser-ff5a1f?style=for-the-badge&labelColor=121316)](https://slazyverse.github.io/late-brakers/)

![three.js r187](https://img.shields.io/badge/three.js-r187-000?logo=threedotjs)
![WebGL 2](https://img.shields.io/badge/WebGL-2-990000?logo=webgl)
![Up to 4 friends](https://img.shields.io/badge/online-up_to_4_friends-1864ab)
[![Licence: all rights reserved](https://img.shields.io/badge/licence-all_rights_reserved-555)](LICENSE)

</div>

---

## The idea

Brake late and stay on the road, and your battery fills with boost. Brake too late, and you meet the gravel. Everything else in the game, from tyres and rain to pit stops, slipstream and nineteen rivals, makes that one decision harder.

## What's in it

| | |
|---|---|
| **A championship** | Three seasons on ten circuits, ten teams, twenty drivers. Join a team or take over a driver |
| **Real consequences** | Wings, wheels, sidepods and gearbox break one by one, and the car drives accordingly. Damage can be switched off |
| **Race control** | Virtual safety car, safety car, red flag and restart, with marshals and a medical car |
| **Voices** | A commentator, a race engineer and all twenty drivers on the radio, about what is really happening in your race |
| **Weather and strategy** | Tyres that wear, rain in the middle of a race, pit stops you time yourself |
| **Friends** | Online rooms for up to four with a four-letter code, or two players on one keyboard |
| **More** | Qualifying, time trial against your ghost, a new race every day, replays from any camera, a garage with setup and upgrades |

<table>
<tr>
<td width="50%"><img src="docs/media/one.jpg" alt="A car locks its tyres in white smoke beside pastel town houses"><br><sub><b>Port Celeste.</b> Narrow streets, concrete walls and nowhere to hide a mistake.</sub></td>
<td width="50%"><img src="docs/media/two.jpg" alt="Cars racing between lit towers at night"><br><sub><b>Neon Bay.</b> A night race between lit towers.</sub></td>
</tr>
<tr>
<td><img src="docs/media/three.jpg" alt="An orange car in heavy rain on a shining wet track"><br><sub><b>Kadal Point.</b> When the rain comes, choose your tyres and your moment.</sub></td>
<td><img src="docs/media/four.jpg" alt="Three cars side by side before a corner in autumn hills"><br><sub><b>Alto Sierra.</b> Three cars, one corner.</sub></td>
</tr>
</table>

## How to play

| | One player | Player 1 of 2 | Player 2 of 2 |
|---|---|---|---|
| **Drive** | <kbd>↑</kbd> <kbd>↓</kbd> <kbd>←</kbd> <kbd>→</kbd> or <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> | <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> | <kbd>↑</kbd> <kbd>↓</kbd> <kbd>←</kbd> <kbd>→</kbd> |
| **Boost** | <kbd>Space</kbd> | <kbd>Q</kbd> | <kbd>/</kbd> |
| **Back on the road** | <kbd>R</kbd> | <kbd>R</kbd> | <kbd>.</kbd> |

<kbd>P</kbd> asks for a pit stop, <kbd>C</kbd> changes the camera, <kbd>Esc</kbd> pauses. There are buttons on the screen for phones and tablets, and gamepad support. The best experience is a computer with a graphics card; the game lowers its picture quality by itself on slower ones.

## Under the bonnet

- **Made in code.** Cars, circuits, engine sound and music are worked out when you play. The game itself is 1.3 MB; the voices are extra and load only when somebody speaks.
- **Four real wheels.** Tyres, springs, wings, engine, brakes and heat are simulated, for your car and for every rival.
- **Online without a game server.** Players' browsers talk to each other directly, so steering never waits for the network.
- **Tested like software.** 64 automatic tests drive full races on every circuit, crash cars into barriers at up to 350 km/h and check that the commentator tells the truth.

The longer story is in **[How it works](docs/how-it-works.md)**. What changed and when is in the **[changelog](CHANGELOG.md)**.

## About this repository

This is the game's public home: this page, the documents and, on the [`gh-pages`](https://github.com/slazyverse/late-brakers/tree/gh-pages) branch, the finished version that you play. The source code is private.

Found a bug or have an idea? [Open an issue](https://github.com/slazyverse/late-brakers/issues/new/choose).

## Licence and credits

© 2026 Slazyverse. **All rights reserved.** You're welcome to play, link to and stream the game. Copying it to another site, changing it or selling it is not allowed; the [licence](LICENSE) has the details.

The voices are computer voices made with Kokoro-82M; no real person was copied. The game also stands on three.js, the Poki Networking Library, the Saira typeface and three Freesound recordings. Everyone is named in [NOTICE.md](NOTICE.md). All teams, drivers and circuits are invented, and the game has no connection with any real racing series. It was made by Slazyverse with the help of Claude, an AI assistant.
