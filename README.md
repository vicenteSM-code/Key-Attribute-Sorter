# Key Attribute Sorter

A workshop tool from Sonic Minds for sorting the words that describe a brand into attributes.

- **Word bank (bottom):** add words, then drop words onto each other to bundle them before the workshop. Dragging a bundle moves the whole bundle; hold Shift to pull out a single word.
- **Board (left):** everything dropped here becomes a bubble. Drop words, bundles or bubbles onto a bubble to fuse them. Dragging a word in a bubble moves the whole bubble; hold Shift to pull out a single word. Bubble area grows with the number of words.
- **Trash (right):** drop anything on the bin to discard it. Click the bin to open it and get words back. A speaker icon mutes the sounds.
- **Projects:** use the arrow next to the brand name to switch projects, create one or delete one. There is one project per brand.
- **Background image:** in the projects menu (arrow next to the brand name), choose "Set background image…", or drop an image file anywhere on the page. Once an image is set, the same menu has Image fit (Fill, Fit, Stretch, Tile, Original), Position (a 3×3 anchor grid) and a Darkness slider. Each project keeps its own image and settings in this browser. An uploaded image can't travel in a share link; to share it, use "Use image from a link…" with an online image (for example one stored in this repo's `backgrounds/` folder). Share links then carry the image link and its fit, position and darkness.
- **Share:** the link icon next to the brand name copies a link to the current project. Whoever opens it gets a copy of that board added to their projects. It's a snapshot: later changes on either side don't sync.
- **Undo:** Cmd/Ctrl+Z undoes and Cmd/Ctrl+Shift+Z redoes.

Styled after the Sonic Minds design guide: Albert Sans, the dark grey/white palette, 1 pt white strokes (full or dotted), and bubbles drawn as the guide's gradient-circle-with-white-stroke element (#ffe600 to #ff8c00).

The tool is a single self-contained `index.html` with no build step and no dependencies. Projects are saved in the browser (`localStorage`), so they stay on the device and browser you used.

## Run locally

Open `index.html` in a browser.

## Hosting

This repo is served with GitHub Pages from the `main` branch root.
