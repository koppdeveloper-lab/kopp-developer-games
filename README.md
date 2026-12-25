# Games

Stand-alone HTML games and web apps, published with GitHub Pages.

Live site: https://koppdeveloper-lab.github.io/kopp-developer-games/

## Adding a game

1. Create a folder named after the game, e.g. `my-game/`.
2. Put the game's single `index.html` (plus any assets) inside it.
3. Add a link to `index.html` in the list in the root `index.html`:

   ```html
   <li>
     <a href="./my-game/">My Game</a>
     <p>One-line description.</p>
   </li>
   ```

4. Commit and push. GitHub Pages updates within a minute or two.
