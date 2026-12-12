# Between Floors

An interactive design portfolio by **Nikhil Krishna**, set inside a warm, copper-lit elevator.

## What's inside

- **The lift** — hover the resume in its wall holder and click to lift it out and open it; the photo sticker on the door opens an About me sheet. Call, mail and LinkedIn buttons on the panel.
- **Riding between floors** — scroll to ride, or press a floor button. The lift waits, the doors close, the window light streams past, it stops with a ding and the doors open.
- **02 · Development Archive** — a sunlit, three-hall WebGL museum (three.js) with the product and furniture work, a map, a collection view and project panels. Scrolling past the last work walks you back into the lift.
- **04 · The Playground** — the doors open onto a camera gallery; scrolling zooms into the camera's viewfinder and moves through photographs.
- **01 · Lobby** — the doors stay shut.

Sound is synthesised in the browser with Web Audio; nothing is downloaded.

## Running it

It's a single static page. Open `index.html` through any static server, for example:

```sh
python3 -m http.server 8000
```

then visit <http://localhost:8000>. It also works as-is on GitHub Pages.

## Editing

Contact details and projects live in the `CONFIG` block near the top of the script in `index.html`. Images sit beside the page.

The "Arrange order" button in the Collection view saves through the Claude artifact host, so it only saves when the page runs there.
