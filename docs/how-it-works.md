# How it works

## One set of rules, no graphics

The race knows nothing about pictures or sound. It moves in fixed steps, and its randomness comes from a seed. That is why tests can drive whole races in a moment, why the daily race is the same for everybody without a server, and why online play can be tested with several pretend computers inside one test.

## The car

Each car has four wheels with their own load, slip and temperature, springs, wings, a hybrid engine with gears, brakes that heat up and tyres that wear. Driving help sits on top of that: it helps you drive the car, it does not replace the physics.

## Crashes

A car collides with twelve separate parts, checked about every 2 milliseconds. The weaker side gives way first. Steel rails bend and tear, concrete only chips, and energy-absorbing blocks are pushed back and take the speed out. In the game's model, a head-on hit at 153 km/h into such blocks gives 47 g; the real accident it was compared with measured 42 g. It is a game model, not an engineering simulation.

## Voices

```mermaid
flowchart LR
  R["What just happened<br>in the race"] --> L["A sentence that is true<br>right now"]
  L --> Q{"Who may speak?<br>rank, age, repeats"}
  Q --> B["Booth"] --> M["Mixing desk<br>engine steps back"]
  Q --> D["Radio<br>narrow and rough"] --> M
```

Every sentence was recorded beforehand with a free speech model. Nothing is sent to a server while you play. At most one voice from the booth and one on the radio speak at a time, and old news is dropped.

## Racing friends without a game server

- **Your own car is always local.** Steering never waits for the network.
- **One player is the referee.** The room maker's computer keeps the clock and settles the result.
- **Everyone else is predicted** between messages and corrected gently.
- **Lost connections are covered.** If a friend goes quiet, the computer takes the wheel.

There is no chat, and typed names are filtered.

## Known limits

Cars do not roll over or fly. Replays show the crash, but not the marshals. The engine sound is generated and not a recording. It has been measured on one fast computer; reports from phones and older laptops are very welcome.
