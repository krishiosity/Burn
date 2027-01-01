# Goodbye 2026

Two small web pages for New Year's Eve. Let go of the old year on one, and pin up the new one on the other.

## Goodbye 2026 (`index.html`)

A campfire at night. Tap the fire, write what you're leaving behind, then tap again to toss the note in and watch it burn.

- The fire is drawn live in the browser with WebGL.
- Every note gets its own paper, with different creases, torn edges and stains.
- The crackle starts softly and builds. Each burning note has its own crackle.

## Bring into 2027 (`board/index.html`)

A golden cork vision board with a border of colorful reclaimed wood planks. Write what you want to carry into the new year on a word card, botanical print, wrinkled paper or a cut-out shape (flower bouquet, book, heart, star, suitcase, house), choose a picture, or add your own photo. The big note shrinks as it flies to the board and gets pinned. There's also a lined sticky note, things to write on like a typewriter, open book and mug, and stickers to decorate with. Hold a post to move it, and let them overlap. Tap a post to edit it or take it down.

Bach's Prelude in C major plays softly while you write, and each post lands with a pin sound.

## Nothing is saved

Neither page stores or sends what people write or the photos they add. Burned notes are gone, and the board clears when the page closes, so take a screenshot to keep it.

## Run it

There is nothing to install or build. To run it on your computer:

```
python3 -m http.server
```

Then open `http://localhost:8000` for the fire, or `http://localhost:8000/board/` for the board.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The fire |
| `fire-start.wav` | The crackle as it builds |
| `fire.wav` | The crackle that loops after that |
| `burn.wav` | A note burning |
| `backup.mp4`, `backup.jpg` | A recording of the fire, shown if a device can't draw it live |
| `board/index.html` | The vision board |
| `board/prelude.mp3` | The Bach prelude, played by code for this page |
| `board/pin.wav` | A pin going into cork |

Made by Krishna Parekh ([@krishiosity](https://github.com/krishiosity)).
