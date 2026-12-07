# Drive Safe Simulator

A browser-based driving game that demonstrates how a usage-based insurance (telematics) program scores driving behavior and turns it into a premium discount.

**Live demo:** https://adityap2009.github.io/drive-safe-simulator/

<!-- ![Drive Safe Simulator screenshot](screenshot.png) -->
> Screenshot: add `screenshot.png` to the repository root and uncomment the image line above.

## Overview

Drive Safe Simulator is a concept demo inspired by telematics programs such as State Farm's Drive Safe & Save. You drive a short route while the game records the same kinds of signals a real telematics device or app would collect, then produces a driving score and a mock insurance quote based on how you drove.

## Features

- **Roughly two-minute route** through city streets, a 25 mph school zone, a 65 mph highway and a series of sharp 35 mph curves, with posted speed limit signs and AI traffic.
- **Pseudo-3D road renderer** with curves, hills, fog and procedurally drawn cars, trees, buildings and road signs.
- **Driving physics:** centrifugal force pushes the car outward on curves, so taking a sharp bend too fast runs you off the road; driving off-road slows you down.
- **Telematics-style scoring** for hard braking, rapid acceleration, fast cornering, speeding, phone distraction, collisions and off-road time.
- **Live HUD** showing speed, the current limit, a running driving score and the estimated discount.
- **Phone distraction events:** incoming text notifications that you can read or ignore.
- **End-of-trip report** with a weighted 0-100 score, a per-category breakdown with tips, and a mock six-month premium quote with a reference code.
- **Mobile support** through on-screen touch controls.

## Controls

| Action                  | Keyboard            | Notes                                          |
|-------------------------|---------------------|------------------------------------------------|
| Accelerate              | `W` / `Up`          | Throttle ramps up gradually                    |
| Brake                   | `S` / `Down`        |                                                |
| Steer                   | `A` `D` / `Left` `Right` |                                           |
| Handbrake               | `Space`             | Sharper turns, but logged as hard braking      |
| Read phone notification | `R`                 | Counts as distracted driving                   |
| Pause                   | `P` / `Esc`         |                                                |

On mobile, equivalent touch controls are shown on screen.

## How scoring works

Each category is scored from 0 to 100 during the trip and combined into a weighted driving score.

| Category     | Weight | What is measured                                            |
|--------------|--------|-------------------------------------------------------------|
| Braking      | 20%    | Hard braking events, including handbrake use                |
| Acceleration | 15%    | Rapid acceleration events                                   |
| Cornering    | 15%    | Excessive lateral force through turns                       |
| Speed        | 20%    | Percentage of the trip driven more than 5 mph over the limit |
| Phone use    | 15%    | Notifications read while driving                            |
| Road safety  | 15%    | Collisions and time spent off the road                      |

**Discount calculation.** The final score maps linearly to a discount: a score of 40 or below earns 0%, a score of 100 earns 30%, and values in between are interpolated and clamped to that range. The discount is applied to a mock base six-month premium to produce the quote.

## How it works

The entire game is a single `index.html` file written in vanilla JavaScript and rendered with the HTML5 Canvas 2D API. There are no frameworks, no build step and no dependencies beyond a Google Font.

- **Road model.** The track is a list of short road segments, each with its own curvature and elevation. Curves and hills are built by easing these values in and out across runs of segments.
- **Projection.** Each frame, segments ahead of the camera are projected from world space to screen space and drawn as trapezoids, accumulating curvature to bend the road and using elevation to create hills. Segments hidden behind a hill crest are clipped.
- **Fog.** Distant segments are blended toward the fog color to give depth and hide the draw distance.
- **Sprites.** Roadside scenery and traffic are drawn back to front after the road, so nearer objects correctly overlap farther ones. All sprites (cars, trees, buildings, speed limit and warning signs) are drawn procedurally on canvas rather than loaded from image files.
- **Telemetry.** Speed, acceleration, braking force and lateral force are sampled every frame and compared against thresholds to log events for each scoring category.
- **Visual design.** A red, white and black palette: primary red `#ED1D24`, black `#1A1A1A`, white `#FFFFFF`.

## Run locally

No installation is required. Clone or download the repository and open `index.html` in a modern browser.

Alternatively, serve the folder with a local web server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Project structure

```
.
├── index.html       # Drive Safe Simulator (the complete game)
├── car-dodge.html   # Earlier browser prototype game
├── statefarm.py     # Original prototype built with Python turtle
└── README.md
```

## Disclaimer

This is an independent portfolio project. It is not affiliated with, sponsored by or endorsed by State Farm. All quotes, premiums and discounts shown in the game are mock numbers for demonstration purposes only and do not represent any real insurance product or pricing. State Farm and Drive Safe & Save are trademarks of their respective owner.

## Author

Built by [adityap2009](https://github.com/adityap2009).
