# The Teaching Shelf

Long-form briefings that teach a board game to someone who has **never played it**.

A rulebook tells you what the rules are. These pages tell you what the game *is*: why
each rule exists, what it feels like at the table, and which instincts will lose you
your first game.

**Live site:** https://shaansen.github.io/board-game-teach/

## What's here

| Path | What it is |
| --- | --- |
| `index.html` | The shelf: the landing page, with a search box that filters the briefings |
| `games/architects-of-the-west-kingdom.html` | Architects of the West Kingdom, 12-step teacher's guide |
| `games/arkham-horror-lcg.html` | Arkham Horror: The Card Game, 13-step teacher's guide |
| `games/spirit-island.html` | Spirit Island, 12 pieces, complete |
| `games/troyes.html` | Troyes, 14 chapters, complete |
| `games/aeons-end.html` | Aeon's End, 12-step teacher's guide |
| `games/obsession.html` | Obsession, 22 points, complete |
| `games/paperback.html` | Paperback, 10 points, complete |
| `games/fate-of-the-fellowship.html` | The Lord of the Rings: Fate of the Fellowship, 13-step teacher's guide |
| `games/harvest.html` | Harvest, 14 points, complete |
| `games/hollywood-1947.html` | Hollywood 1947, 13-step teacher's guide |
| `games/three-sisters.html` | Three Sisters, 14 points, complete |
| `games/glass-road.html` | Glass Road, 14 points, complete |
| `games/great-western-trail.html` | Great Western Trail, 14 points, complete |
| `games/through-the-ages.html` | Through the Ages, 20 points, complete |
| `games/seasons.html` | Seasons, 12 points, complete |
| `games/taverns-of-tiefenthal.html` | The Taverns of Tiefenthal, 14 points, complete, with the exact rules folded in |
| `games/patchwork.html` | Patchwork, 12 points, complete |
| `games/parks.html` | PARKS (first edition), 14 points, complete |
| `games/power-grid.html` | Power Grid, 13-step teacher's guide |
| `games/ra.html` | Ra, 14 points, complete |
| `games/root.html` | Root, 16 points, complete |
| `games/sleeping-gods-distant-skies.html` | Sleeping Gods: Distant Skies, 14 points, complete |
| `games/camel-up.html` | Camel Up (second edition), 13-step teacher's guide |
| `games/castles-of-burgundy.html` | The Castles of Burgundy, 13-step teacher's guide |
| `games/death-on-the-cards.html` | Agatha Christie's Death on the Cards, 13-step teacher's guide |
| `games/wyrmspan.html` | Wyrmspan, 14 points, complete |
| `games/lost-ruins-of-arnak.html` | Lost Ruins of Arnak, 13-step teacher's guide |
| `games/the-manhattan-project.html` | The Manhattan Project, 14 points, complete |
| `games/terra-mystica.html` | Terra Mystica, 14 points, complete |
| `games/gaia-project.html` | Gaia Project, 13-step teacher's guide |
| `games/_template.html` | Starting point for a new briefing |
| `assets/dossier.css` | Shared layout system, for pages that want one |
| `assets/library.css` | Styles for the shelf |
| `.github/workflows/deploy.yml` | Publishes the repo to GitHub Pages on every push to `main` |

No build step, no dependencies, no framework. Plain HTML and CSS: open any file in a
browser and it works.

## Adding a game

1. `cp games/_template.html games/your-game.html`, or, if the game wants a look of
   its own, write a self-contained page with its own `<style>` block (that's what
   `spirit-island.html` and `troyes.html` do). Both are fine; see *Two ways to style
   a page* below.
2. Write it (see the house style below).
3. Add a card to the shelf in `index.html`. First an emblem `<symbol>` in the icon
   set at the top, then a box:

   ```html
   <a class="game" href="games/your-game.html"
      data-keywords="mechanisms designer mood, lowercase, space separated"
      style="--accent:#7A241E">
     <span class="emblem"><svg><use href="#e-yourgame"/></svg></span>
     <h3>Your Game</h3>
     <p class="hook">The hook, in one sentence.</p>
   </a>
   ```

   Keep the shelf **alphabetical by title**, ignoring a leading *The*, so
   *The Castles of Burgundy* files under C.

   The search box on the shelf matches the title, the hook and `data-keywords`,
   so put the words a reader would search for (mechanisms, designer, weight,
   player count) in that attribute rather than on the card. Every term typed has
   to match, so `dice deck` narrows rather than widens.

4. Push to `main`. The workflow deploys it.

To preview locally: `python3 -m http.server` then open http://localhost:8000.

## House style

The thing that makes these work is the format, so keep it:

- **Numbered points, one idea each.** Each point is a `.page` section, a sheet of
  paper on a dark table. A reader should be able to stop after any point and still
  have learned something whole.
- **Order by dependency.** Point *n* only uses ideas from points 1…*n*−1. The first
  point is always "what kind of game is this and who are you playing against".
- **Explain the why.** Never "you get three actions" alone, always "you get three
  actions, it's never enough, and that's the game."
- **Teach the concept, not the rulebook.** Use whatever real numbers make an idea
  concrete, and stop there. No edge cases, no rulebook
  citations: the publisher's rulebook does that job better and the reader has one.
- **Second person, plain words.** No jargon before it's defined. Say "monster", not
  "non-player enemy unit".
- **End each point with a `.note`**: the one sentence worth remembering.
- **Finish with a "how not to lose your first game" point.** The instincts a normal
  board game trained into the reader are usually the ones that lose this one.

### Two ways to style a page

**Share the system.** Load `assets/dossier.css` and override a handful of CSS
variables, palette and typefaces only. Structure stays identical, so a reader who
learned one page can read them all. `arkham-horror-lcg.html` works this way.

**Bring your own.** If the game deserves a different shape on the page, write a
self-contained page with its own `<style>` block. `spirit-island.html` is a vertical
spine of numbered entries; `troyes.html` is a parchment chronicle with a cathedral
progress bar; `aeons-end.html` is a run of glowing breaches in the Void, one per teaching step;
`obsession.html` is a single card you deal through from a servants' bell board;
`paperback.html` is a stack of pulp novels on a shelf; `glass-road.html`
hands you two working production wheels to spin; `through-the-ages.html` fills a
bank of population cubes as you read; `seasons.html` turns a season wheel in the
rail; `taverns-of-tiefenthal.html` chalks up a bar tab; `root.html` tints each
point with the faction it belongs to; `castles-of-burgundy.html` fills a honeycomb
estate in the rail, one hex per teaching step;
`architects-of-the-west-kingdom.html` sends a worker out of the crew in the rail for every teaching step;
`camel-up.html` races five camels down the rail, one die per teaching step, stacking as they go;
`death-on-the-cards.html` burns one card off the draw pile per teaching step until the murderer escapes;
`power-grid.html` wires up and lights one city per teaching step, with a minute marker for pacing;
`ra.html` sends the sun across the sky once per epoch as you read;
`patchwork.html` sews one quilt square into the rail per point;
`parks.html` walks a hiker along a trail that turns through the four seasons as you read;
`wyrmspan.html` lights one cave chamber per point and walks an adventurer along them;
`harvest.html` ripens a field of seedlings in the rail;
`hollywood-1947.html` exposes one frame of a filmstrip per teaching step;
`lost-ruins-of-arnak.html` fills the moon a little further with every teaching step;
`the-manhattan-project.html` machines one bomb core per point along a line in the rail;
`terra-mystica.html` cycles power through three bowls in the rail as you read;
`gaia-project.html` lights one step of six research tracks per teaching step;
`great-western-trail.html` walks a steer up a line of trail posts toward Kansas City;
`fate-of-the-fellowship.html` opens the Eye a little wider with every teaching step; `three-sisters.html` pencils an
X into a row of scoresheet boxes with a sprout walking along it; `sleeping-gods-distant-skies.html` flies a
plane across the horizon while a pocket watch hand comes round.

Every page is **one continuous scroll**. Progress indicators that follow the
reader are welcome, but no page should hide a point behind a click.
The only things every page must share are the `← the shelf` backlink at the top, a footer link back, and the house style below.

### The building blocks (shared system)

| Class | Use |
| --- | --- |
| `.page` | One numbered point |
| `.tab` | The point number badge |
| `.deck` | Italic standfirst under the heading |
| `.note` + `.lab` | Pull quote with a small caps label |
| `figure` + inline `<svg>` | Diagrams |
| `.scroll` around `<table>` | Keeps wide tables from breaking phones |

Diagrams are **inline SVG only**: no images, no libraries. Use the shared ink classes
(`f-neutral`, `f-teal`, `f-red`, `f-brass`, `f-violet`, `f-spent`) and text classes
(`tt`, `ts`) so figures look the same everywhere, and always give each `<svg>` a
`<title>` and `<desc>` for screen readers.

## Licence

Text and layout: do what you like with it. Game names, rules and settings belong to
their publishers. These pages are unofficial teaching material and reproduce no
copyrighted card text or art.
