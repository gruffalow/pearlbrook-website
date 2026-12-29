# Pearl Brook Productions website

The studio's public pages: plain HTML and one style sheet, with no scripts, cookies, trackers or outside fonts.
GitHub Pages shows the `website` branch at www.pearlbrookproductions.com. Whatever is pushed there is public.

- `index.html`: the studio's house at dusk, then one full-width scene for each game.
- `rawrds/`, `shimmerfall/`, `the-great-pattern/`, `sick-bunny/`: a page for each game, in that game's own colours.
- `support/` and `privacy/`: keep these addresses. The games and the app stores link to them.
- `style.css`: the studio's colours first (pearl `#f1ebe0`, deep teal `#0e2a31`), then each game's.
- `pictures/`: `house.svg` is the studio's logo, drawn from the numbers in the splash package.
  Game pictures are the games' own, except these, made for the site on 29 December 2026:
  - painted with ElevenLabs: `house-dusk`, `rawrds-library`, `shimmer-valley` and `pattern-rings`;
  - drawn from the game's own light and shapes: `shimmer-prism`.

  Each game's page says which of its pictures were made for the page. `bunny-gate` and `bunny-logo` are the game's own
  title painting and logo. The `friend-*` dinosaurs are cut out of the game's own pictures.
  Shimmerfall's board, close-up, meadow and falls were taken in the game on 29 December 2026, and its book on 30 November.
  A `-tall` picture is the phone version of the one with the same name: change both together. `card-*` pictures are the
  small links at the foot of each game's page.
- `CNAME` and `.nojekyll`: GitHub Pages needs both.

The top bar and the footer are repeated in every page, so change them in all seven.
A scene is a `<section class="scene">`: a painting (`.bg`), a few words (`.tell`) and a button. A new game needs one on the
home page and one at the top of its own page.

Never put cartoon gore on the Sick Bunny page: parents use this site too.
