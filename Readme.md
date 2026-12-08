# JS Jigsaw Puzzle

A picture-reveal quiz game built with plain HTML, CSS and JavaScript, no libraries.

**Play:** https://aldrinjenson.github.io/js-jigsaw-puzzle/

![Uncovering squares to guess the hidden saint, then revealing the answer](ScreenShots/demo.gif)

A picture is hidden behind a 10 × 10 grid of numbered squares. Click squares to uncover parts of it and guess who it is. You start each round with 100 gold, and every square you open costs 2, so the fewer you need, the better. Press **Reveal** to show the full picture and the answer, then **Next** for the next round.

Made in October 2020. The pictures in this repo are of saints, but you can swap in any set.

## Use your own pictures

1. Fork or clone this repo.
2. Put your images in the `images/` folder.
3. Edit `people.js` with each person's name, an optional subtitle (`alt`) and the image's file name:

   ```js
   const people = {
     0: { name: "Ada Lovelace", alt: "First programmer", imgSrc: "0.jpeg" },
     1: { name: "Alan Turing", alt: "", imgSrc: "1.jpeg" },
   };
   ```

4. Open `index.html` in a browser.

## How it works

- `script.js` builds the grid as 100 `div`s laid over a container whose CSS `background-image` is the hidden picture.
- Clicking a square makes it transparent, so that part of the picture shows through, and updates the gold and tries counters.
- **Reveal** removes the grid. **Next** rebuilds it over the next image, and after the last round the page reloads to start over.
