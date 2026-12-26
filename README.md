# bball-training

Basketball training dashboard: one self-contained web page, made for phones and meant to be served by an ESP32.

## Try it

Open `index.html` in a browser. It needs no build step and no internet.

## What it does

- Players with editable pixel-art avatars
- Shooting game: 2P (5 spots), 3P (5 spots) and free throws, 10 shots per spot
- Stats page per player, by day and by spot
- Badges for achievements, which can be earned many times
- MVP titles for the best 2P, 3P and free throw round among all players
- Editable court floor: patterns and colors

## Data

Players, rounds and the court style are stored in the browser's `localStorage` for now.
**Backup** in the page saves them to a file or text, and restores them in another browser.
To keep them on the ESP32, change `store.load` and `store.save` in `index.html` to call the device.

## Fonts

Jersey 10 and Handjet, both under the SIL Open Font License 1.1. See `FONT-LICENSE.txt`.
