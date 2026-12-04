# Trip Bingo

A static 4×4 bingo card. No build step and no outside requests.

Open the page with a `seed` query parameter, for example `index.html?seed=curry` or `index.html?seed=durian`. The same seed always deals the same squares. With no seed, the page explains how to add one.

Tap a square to mark it. Marks are saved in this browser for that seed and come back after a reload. A full row, column, or diagonal is a bingo. **Reset card** clears the marks after a confirmation.

## GitHub Pages

In the repository settings, open Pages and choose **Deploy from a branch**: branch `main`, folder `/` (root).
