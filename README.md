# Kings Knight (Prototype)

An 80x60 ultra-low-resolution homage to the 1986 Famicom game *King's Knight*, built with HTML5 Canvas 2D (no external assets).

## Play

Open `index.html` in a modern browser, or visit the GitHub Pages deployment.

## Controls

| Action | Keyboard | Gamepad |
|--------|----------|---------|
| Move (8-way) | Arrows / WASD | Left stick / D-pad |
| Shoot | Z / Space | A / X / R1 |
| Jump | X / Shift | B / Y / L1 |
| Confirm | Z / Space | Start |

## Features

- **80x60 internal resolution**, scaled with `image-rendering: pixelated`.
- **Inertia-based movement** (acceleration + friction in sub-pixel floats).
- **Forced vertical scroll** with pixel-precise crush detection.
- **Destructible / indestructible / low (jumpable) walls.**
- **Item system** (Power / Speed / Jump / Life / Element).
- **HUD** using dots and bars instead of text.
- **Boss + gate** stage clear (Good / Bad End based on element count).
- **Hidden stairs** warp to bonus rooms.
- **Stage progression** with quadratic difficulty scaling (`1 + 0.12 * n²`).
- **USB gamepad support** via the Gamepad API.

## Tech

Single HTML file. Canvas 2D `fillRect` only. NES-inspired palette.
