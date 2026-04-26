# InterceptSim

A native C + raylib ground-to-air missile intercept sandbox.

The sim loads the included `model/AVMT300.obj` missile model, spawns multiple aircraft (some evading, some on predictable orbits), computes a lead solution, and guides the interceptor toward the real moving targets with a radar screen and tab-targeting.

## Preview

![Ground launch view](docs/images/ground.png)

![Aircraft in flight](docs/images/air.png)

![Interceptor close-up](docs/images/plane.png)

## Features

- **Multiple aircraft** — 3 normal orbiters + 3 evading targets with realistic weave, climb, and dive maneuvers.
- **Radar screen** — Circular HUD radar with green (normal) and orange (evading) blips; `TAB` to cycle targets.
- **Guidance modeling** — Simple atmosphere (density vs altitude), dynamic-pressure drag, thrust curve, and turn-limited steering.
- **Live telemetry HUD** — Speed, altitude, lateral G, and acceleration charts.

## Build

```sh
make
```

## Run

```sh
./rocket_sim
```

## Controls

- `I`: launch interceptor
- `TAB`: cycle target
- `Space`: pause or resume
- `Left / Right`: halve or double time scale
- `Down`: set time scale to `0.10x`
- `Up`: reset time scale to `1.00x`
- Double-click window: toggle borderless fit-to-screen
- Mouse drag: orbit camera around the missile
- Mouse wheel: zoom camera
