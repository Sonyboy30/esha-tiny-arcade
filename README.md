# Esha’s Tiny Arcade

Ten tiny browser games in one arcade. To try it locally, open `index.html` in your browser.

## Add a game

1. Add a standalone HTML game to the root of the repository. Use a name like `new-game.html`.
2. Add a link back to the arcade inside the game: `<a href="index.html">All games</a>`.
3. Add an entry to the list in `games.js` with the game’s title, relative URL, icon, accent color, and a short description.
4. Commit the game file and the catalog update together to `main`. GitHub Pages will publish the change automatically.

If you’re editing in the GitHub web interface, use **Add file → Upload files** for the game and the pencil icon on `games.js` to update the catalog. You can put both changes on one branch and merge it into `main`.

The homepage and its **Surprise me** button both use the same catalog. Nothing needs to be built or installed.
