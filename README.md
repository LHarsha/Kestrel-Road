# Kestrel Road

The lost property office at Kestrel Road, a train station that doesn't exist. Everything left on the night trains ends up on its shelves, and the night clerk (who signs as R.) leaves a note on every tag.

Live: https://lharsha.github.io/Kestrel-Road/

## What you can do there

- Pick something off the shelves and read its tag: when and where it was found, how long it'll be kept, and what R. thinks about it.
- Say it's yours, sign the collection slip with your mouse or finger, and watch it get stamped CLAIMED. You can put it back if you change your mind.
- Ring the bell on the counter. R. answers, and gets less patient each time.
- Flip the light switch. The room goes dark and your cursor becomes a torch. A couple of things on the wall only show up in the dark.
- Fill in the pink form to report something you lost. If it sounds like something already on the shelves, R. will point you to it.

Claims and reports are saved in your own browser's localStorage and go nowhere else.

## How it's made

It's one HTML file with no build step and no libraries. The objects are hand-written SVG. Two SVG filters give them the ink-and-print look: one wobbles the lines, and the other prints the colour slightly off from the outlines. Hovering over an object swaps between three noise seeds about nine times a second, which makes the lines shimmer like hand-drawn animation. The bell, the rubber stamp and the switch sounds are made with the Web Audio API, so there are no audio files.

Fonts come from Google Fonts: Big Shoulders Stencil for the painted sign, Special Elite for anything typed, and Kalam for handwriting.

## Running it

Open `index.html` in a browser. That's it.
