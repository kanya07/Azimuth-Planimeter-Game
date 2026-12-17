# Azimuth Planimeter – Territory Mapping Challenge

An interactive browser-based mathematical puzzle game combining navigation, coordinate geometry, and environmental challenges.

## Project objective
Use azimuth-needle planimeter controls to enclose exact territory areas on a grid as ambient temperature cycles between expansion and contraction phases. Avoid shifting declination storms while tracing closed boundaries.

## Features
- Interactive 15 × 10 sea chart
- Directional azimuth needle
- Polygon area calculation using the Shoelace formula
- Temperature cycles every 20 seconds: normal (1.0×), expansion (1.25×), contraction (0.8×)
- Shifting storm obstacles
- Target areas, levels and scoring

## Technologies
HTML5, CSS3, JavaScript and Canvas API. No external dependencies.

## Getting started
Download or clone this repository and open `index.html` in a modern browser.

## Controls
| Control | Action |
| --- | --- |
| Arrow keys / direction buttons | Move the needle |
| Enter / Capture Territory | Capture a closed boundary matching the target |
| R / Reset Boundary | Start tracing again |
| Restart Game | Reset the expedition |

## Mathematics
The Shoelace formula calculates the polygon's base area. Effective area equals base area multiplied by the current temperature factor. Each successful capture awards 100 points.

## Scope
This is a game prototype: thermal changes are modeled as area multipliers rather than physical grid resizing, and the planimeter is simulated using directional grid movement.
