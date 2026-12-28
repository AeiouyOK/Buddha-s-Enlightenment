# The Second Stage of Buddha’s Awakening

An animated ASCII-art scene of the Buddha’s enlightenment beneath the Bodhi tree, rendered on HTML canvas in a single file.

## The scene

A lotus seat, the seated Buddha and the Bodhi tree appear in turn. At the moment of awakening, a halo unfolds and the words “Buddha's Enlightenment” appear.

## Features

- **3D ASCII rendering:** point clouds are projected, depth-sorted, lit and drawn as characters.
- **Sculpted Buddha:** a signed distance field blends the body into one surface, with a robe that leaves the right shoulder bare, earth-touching and meditation gestures, and facial details.
- **Living halo:** rippling bands of gold, rose, teal and violet expand and contract in a breathing rhythm of about six seconds.
- **No dependencies:** plain HTML, CSS and JavaScript, with no build step or network requests.

## Getting started

Download the HTML file and open it in a modern browser.

To host it with GitHub Pages, rename the file to `index.html`, push it to your repository, then enable Pages under **Settings → Pages**.

## Controls

| Action | Effect |
| --- | --- |
| Move the pointer or drag | Turn and tilt the view |
| Tap or click after the sequence finishes | Replay |

If your system asks for reduced motion, the page opens on the awakened scene and the halo ripples stay still.

## Configuration

Edit the options passed to `mountBodhiScene` at the bottom of the file.

| Option | Default | Purpose |
| --- | --- | --- |
| `message` | `"Buddha's Enlightenment"` | Text shown at enlightenment |
| `cellSize` | `6` | Character grid size |
| `speed` | `1` | Timeline speed |
| `seed` | `108` | Seed for the generated scene |
| `petals` | `1` | Amount of falling petals |
| `interactive` | `true` | Pointer control and replay |

## Known limitations

On narrow phone screens the Buddha’s face covers only a few characters, so fine details are hard to see.
