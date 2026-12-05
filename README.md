# Mail From The Universe

A little mailbox that prints quotes. Pull the red lever, the box buzzes, and a vintage slip feeds out of the slot. A hand grabs it, tears it free and holds it up so you can read it. Pull again for another one.

<img src="docs/screenshot.png" alt="Stippled illustration of mailbox number 11 among roses, a hand holding a printed telegram slip" width="320">

The whole scene is drawn in a stippled, risograph-style print look: flat colors, ink outlines and dot shading, rendered live with WebGL.

## Run it

It's one HTML file plus a printer sound in `audio/`, with no build step and no dependencies. Serve the folder with any static server:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly from disk also works, but the browser may block the printer recording, so you'll hear a synthesized buzz instead.

It's mobile-first: it works on phones and fits any screen size.

## Using it

- **Drag** the red flag down, or **tap** it.
- **Keyboard:** press Enter or Space.
- Each pull prints the next of six slip designs: circus ticket, telegram, art-deco card, seed packet, valentine, and fortune card.
- On desktop the cursor is a hand that closes into a fist while you pull the lever.
- Sound plays after your first tap. Phones that support it give a short vibration on each pull.
- Screen readers announce each new quote. If your device is set to reduce motion, the animations are shorter and calmer.

## How it works

The scene is painted twice with Canvas 2D on every change:

1. A **color** layer with flat fills and outlines.
2. A **shade** layer that stores, for each pixel, how dense the dark ink dots should be (red channel) and how dense the light specks should be (green channel).

A WebGL fragment shader combines the two. It scatters round dots on a jittered grid, roughens shape edges slightly, and adds paper grain. Without WebGL, the page falls back to the plain color layer.

The slip is rendered into its own offscreen canvas, then drawn in thin strips that follow a curl as it feeds out of the slot.

## Customize

Everything lives in `index.html`:

- `QUOTES`: the list of quotes. They're drawn in random order without repeats until all are used.
- `STYLES`: the slip designs. Each sets its font, colors, header and footer text.
- The palette constants (`SKY`, `RED`, `PINK` for the hand, and so on) sit just below `STYLES`.

Fonts load from Google Fonts: Rye, Special Elite, Limelight, Alfa Slab One, Shrikhand, Sancreek, Yellowtail and Abril Fatface. Offline, they fall back to Georgia.

## Credits

The visual style is inspired by Jake Foreman's stippled poster illustrations. The composition, artwork and quotes here are original.

Printer sound: "Old till printer feeding receipt paper" by freesound_community (file ID 105089).
