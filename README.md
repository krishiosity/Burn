# Goodbye 2026

Two small web pages for New Year's Eve. Let go of the old year on one, and pin up the new one on the other.

## Goodbye 2026 (`index.html`)

A campfire at night. Tap the fire, write what you're leaving behind, then tap again to toss the note in and watch it burn.

- The fire is drawn live in the browser with WebGL.
- Every note gets its own paper, with different creases, torn edges and stains.
- The crackle starts softly and builds. Each burning note has its own crackle.

## Bring into 2027 (`board/index.html`)

A cork bulletin board. Pin what you want to carry into the new year as a torn note, postcard, photo print, flower print or lilac note. Tap a post to edit it or take it down.

## Nothing is saved

Neither page stores or sends what people write. Burned notes are gone, and the board clears when the page closes, so take a screenshot to keep it.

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
| `board/index.html` | The bulletin board |

Made by Krishna Parekh ([@krishiosity](https://github.com/krishiosity)).
