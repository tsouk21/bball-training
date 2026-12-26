# bball-training

Basketball training dashboard: one self-contained web page, made for phones. The trainer adds players and rounds; each player can get a private, read-only page.

## Try it

Open `index.html` in a browser. It needs no build step and no internet.

## What it does

- Players with editable pixel-art avatars
- Shooting game: 2P (5 spots), 3P (5 spots) and free throws, 10 shots per spot
- Stats page per player, by day and by spot
- Progress chart by training day, and goals per shot type
- Badges for achievements, which can be earned many times
- MVP titles for the best 2P, 3P and free throw round among all players
- Editable court floor: patterns and colors

## Data

Everything is stored on the device first (the browser's `localStorage`), so the page works without a connection.
When the trainer logs in under **Data**, it is also saved online in Firebase and shared between the trainer's devices.
**Backup** saves a separate copy to a file or text.

## Player pages

A player's stats page has **Share link**. The link contains a long random code and shows only that player's avatar, stats and badges, plus who holds the MVP titles and with what score.
Anyone who has the link can open it, but nothing can be changed there. **Replace link** switches off the old one.

## Firebase setup

1. Authentication: enable Email/Password and add one user, the trainer.
2. Firestore: create the database in production mode.
3. Firestore, Rules: paste `firestore.rules` with the trainer's User UID filled in, and publish.
4. Put the project's `apiKey` and `projectId` in `FIREBASE` in `index.html`. They are not secret; the rules protect the data.

## Fonts

Jersey 10 and Handjet, both under the SIL Open Font License 1.1. See `FONT-LICENSE.txt`.
