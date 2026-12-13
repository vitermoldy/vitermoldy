# vitermoldy: design direction

The GitHub profile README of Viter Moldy Kesuma, in pixel art.

**Direction (from the owner).** A decorated profile in the classic GitHub style (animated banner, typing line,
visitor counter, emoji bullets, tool badges, stats cards, a contribution game, social badges), drawn as pixel art.
The owner sent reference screenshots and asked for it to be built with GPRM (GitHub Profile README Maker,
https://gprm.itsvg.in).

**Design Read.** Reading this as: a GitHub profile README for classmates, lecturers and recruiters, in the pixel
style of the owner's own PixelFolio, dial **ENERGY 3 / RHYTHM 2 / MOTION 3**.

## One palette, one typeface

Everything uses PixelFolio's "Hutan" (forest) palette, so the profile reads as one piece with the owner's work:

| Role | Value |
| --- | --- |
| Ink, plates and card backgrounds | `#121a14` |
| Cold green, badge background | `#0f3d2e` |
| Mid green, borders | `#1f6e44` |
| Warm yellow | `#f0b429` |
| Hot yellow, titles and logos | `#fff36b` |
| Accent, hearts and pins | `#e4572e` |
| Paper | `#eef0e6` |

The type is **Tiny5**, PixelFolio's pixel face (SIL OFL 1.1, `tools/fonts/Tiny5-OFL.txt`). In the drawn pieces the
letters are real pixels taken from Tiny5's glyph outlines, so they stay sharp at any size.

## Where each piece comes from

| Piece | Source |
| --- | --- |
| Banner, the room, the sunset field, section headers, project cards, footer | Drawn by `tools/pixel.py` into `assets/pixel/` |
| Creative skill badges (photography, event organizer, multimedia) and Web Audio API | shields.io with small icons drawn for them (simple-icons has none); Web Audio API is five waveform bars |
| Typing line | readme-typing-svg (demolab), in Tiny5, yellow in dark mode and green in light mode |
| Visitor counter | komarev, as GPRM uses it |
| Tool and social badges | shields.io `for-the-badge`, as GPRM uses it, all in the Hutan colours |
| Stats and top languages | github-readme-stats on GPRM's mirror (`github-readme-stats.shion.dev`), Hutan colours |
| Streak | The classic streak-card layout (495 x 195, Hutan colours) drawn by `tools/streak.py` from the public contribution calendar; `pacman.yml` redraws it every hour and publishes it to the `output` branch. It replaced streak-stats (demolab), whose cache kept showing old totals for hours (17,231 against GitHub's 36,586 on 12 November 2026) |
| Pac-Man graph | `.github/workflows/pacman.yml`, recoloured in the Hutan palette by a `sed` step, published to the `output` branch |
| Profile picture (`avatar.png`, `avatar-sunset.png`) | Drawn by `tools/pixel.py`, uploaded by hand in GitHub settings |

The banner is StudyCabin at night as pixel art (lit glass cabin, chimney smoke, aurora, stars, a doe by the pond,
fireflies). The project cards show
the owner's real screenshots, reduced to pixels; Viygo has no screenshot here, so its card is a drawn pixel map.
Lanskara (LandingPage-sitev1) and CloudStead share the last row: Lanskara from its hero at 1440
(`tools/src/lanskara-hero.jpg`), CloudStead from its finished island at sunset without the interface
(`tools/src/cloudstead-island.jpg`, the `?pratinjau=1400` view at 1600 x 1000). The two newest share the top
row, so the table stays a whole grid (2 x 11 since 14 December 2026, see the end). From 26 November 2026 the top row was WitchRPG v2 on the left, Ilyra and her
staff on the shore of Danau Hitam before the Hydra with all five necks up, the interface hidden
(`tools/src/witchrpg-v2-hydra.png`, 1600 x 1000, cropped from the top so the heads stay whole, 64 colours), with a
second link to its Easy version (WitchRPG-v2-Easy-, where every Umbra Rite succeeds), and WitchRPG (v1) on the
right, the first-person Rift opening in the magenta sky between the city towers (`tools/src/witchrpg-rift.png`,
1600 x 1000, cropped to the tear; 128 colours, because 64 merge the tear into the dusk, and the hands are lost at
94 x 50). WitchRPG-v2 and its Easy version later became private (404 for visitors on 14 December 2026), so that
card lost its links and ends with the private note, like every private project here.
The second row is SongPlaylist-ForLearning on the left,
its deck with the sign-in screen closed: the top card's cover and the cut-out corner holding the song title and its
play button (`tools/src/songplaylist-deck.jpg`, 1600 x 1000, cropped to the card), and CoffeeStatus on the right,
a latte being made with the espresso stream falling into the tall glass beside the drink menu
(`tools/src/coffeestatus-latte.jpg`, 1600 x 1000, cropped to the menu and the glass; the milk stage was too pale on
cream at 94 x 50, and the card keeps 64 colours). The SongPlaylist picture is the song playing at the time, so the
cover in it is a YouTube video frame, reduced to 94 x 50. Both repositories are public, and both texts credit
Aakash Mehra, whose components (Project Deck, coffee-pour-menu) the two apps are built on.
The third row is FoodRolling on the left, its first
restaurant (Kaiten Hinoki) busy with six chefs and sixteen seats, the game interface and the coin numbers hidden
(`tools/src/foodrolling-kaiten.jpg`, 1600 x 1000, cropped to the belt), and viterPortofolio on the right, the voxel
portrait and its sun from the page's own link picture (`tools/src/viterportofolio-share.png`, 1200 x 630, cropped
inside the stage frame). The FoodRolling card keeps 64 colours, because 40 turn the customers' blue and teal shirts
brown. Both repositories are public, so both cards link to them; viterPortofolio's GitHub Pages address answered
404 on 20 November 2026, so its card links the repository only; add the site link once Pages is on.
The fourth row is eVit (repository Editing-Platform) on
the left, its editor after "Hapus background" with the CloudStead render's sky masked away and the layer mask in
the panel (`tools/src/evit-editor.jpg`, cropped above the status bar), and Convertion (repository Convertion-Web)
on the right, three rows of its home page's tool grid (`tools/src/convertion-grid.jpg`), both shot at 1600 x 1000.
The Convertion card keeps 128 colours instead of the usual 40, because 40 turn its orange and green icons purple
(`card(..., colours=128)`). The fifth row is Mixer Simulation on the left, the
Analog 16 console while its demo song plays, all 16 strips from GAIN down to AUX 2 so the red, green and yellow
rows of knobs read as a mixer at 94 x 50 (`tools/src/mixer-analog.jpg`), and Network Simulation on the right,
its 3D lab bench with the interface and device labels hidden and the camera two steps closer
(`tools/src/netsim-bench.jpg`), both shot at 1600 x 1000. The owner's rule for private repositories (15 November
2026): name them as in development, in English. Editing-Platform, Convertion-Web and Mixer-Simulation are
private, so their cards follow the Nyxborne pattern below (no link, a closing note that the repository is private
for now); when one goes public, wrap its picture in a link and end the text with a Repo link like the others. The
fifth row holds Nyxborne on the left,
and Agentic Factory (idle-Agent-factory) on the right, the Studio Video machine with the game interface hidden (`tools/src/agentic-factory.jpg`, 1600 x 852),
cropped to its five stations. The Nyxborne card shows v2 (repository Nyxborn-v2), which is pixel art itself, so
its picture is not reduced at all: one frame of the arena canvas at art resolution (`tools/src/nyxborne-v2-arena.png`,
352 x 211), the hunter in the eclipse mantle inside his shadow legion as the Crimson Breach demons close in, cropped
to exactly 94 x 50 so each card cell is one pixel of the game. While Nyxborn and Nyxborn-v2 are private (the owner's decision,
the game is still in development) the card has no links: the picture is not wrapped in a link, the text ends with
a plain note that the repository is private, and the About list's "currently building" line names Nyxborne v2
without a link, so nothing leads to a page visitors cannot open. When both repositories go public, wrap the
picture in a link to Nyxborn-v2 and link both versions in the text, like StudyCabin. DBMS Simulation is left out
while its repository is private.

The room is original pixel art in the spirit of the owner's reference (a pixel gamer room), with no characters from
existing games: the owner from behind at the desk, code on the main screen, a video edit on the second, a photo grid
on the laptop, a camera on a tripod, a softbox, an event staff pass, a StudyCabin poster and PixelFolio's face on
the shelf. Its neon sign changes every 2.5 seconds between VITERMOLDY, FRONTEND / FULL STACK, PHOTOGRAPHY, EVENT
ORGANIZER and MULTIMEDIA, each in its own colour.

In About, the same person from the room (green hoodie, headphones round the neck) stands in a flower field at
sunset, seen from behind, photographing it, while the wind lifts the hair, the hood and the camera strap and petals
and birds cross the sky. It floats to the right of the list, and a transparent strip 100% wide after the list (`assets/pixel/clear.svg`) keeps the next section below the picture,
because GitHub removes the `clear` attribute from `<br>`.

The profile picture is the same person again, now facing the viewer: head and shoulders, the green hoodie with
the hood round the neck and the headphones resting on it, in front of a big moon over the forest at night
(`avatar.png`) or the sun at sunset (`avatar-sunset.png`). The disc sits behind the head so the dark hair stands
out. GitHub takes no SVG for an avatar, so it is a PNG, 64 x 64 pixels saved at 512 x 512, with everything that
matters inside the circle GitHub crops it to.

Checked on 10 November 2026: the public github-readme-stats, activity-graph and trophy servers were down, so none of
them is used.

## Rules the owner chose to keep

antislop and taste-skill reject some of what this style is made of. The owner asked for this style with references,
so these are kept on purpose (antislop R-37):

- emoji in the About list, rows of tool badges, stats cards and a visitor counter;
- animations that loop (banner, face, typing line, Pac-Man) with no pause control (antislop R-39). The drawn pieces
  stop moving under `prefers-reduced-motion`;
- pictures without a `height` attribute: with one, GitHub's stylesheet stretches them on a phone (antislop R-40).

Still held: every number comes from GitHub itself, every tool listed is used in a repository the profile shows
(a public one, or a private one whose card says it is in development: Web Audio API and PyTorch come from Mixer
Simulation; Python also runs this profile's own `tools/`), every link was
checked, every picture has alt text, and no text was invented about the owner beyond the About list, which the owner should
confirm.

## Cards added on 14 December 2026

Four cards went on top, two rows of two (the owner chose highlights; the other new templates are linked in a
line under the table instead of getting a card each):

- **MyNovel** (left) and **KumpulanTemplate** (right). MyNovel shows its own first ink illustration, the pit in
  the town square ringed by houses (`tools/src/mynovel-abyss.jpg`, 1216 x 832, from the repo's
  `public/art/bab01-a.webp`). KumpulanTemplate shows the hub at 1600 x 1000 with the Hero folder open
  (`tools/src/kumpulantemplate-hero.jpg`). Both repositories are private: cards without links, ending with the
  private note.
- **Rubik 3x3** (left, private, the Belajar tab cropped to the cube, `tools/src/rubik3x3-learn.jpg`) and
  **Rubik Playing** (right, public, the 2x2 glass cube in its Fire colour, `tools/src/rubik-glass.jpg`). They
  share a row the way the two WitchRPG versions do, which also keeps the table whole.

All four are drawn at 64 colours. The About line now names MyNovel as the current build. The line of public
templates under the table is joined with commas, not dots.

## Rebuild

```bash
python tools/pixel.py   # redraws everything in assets/pixel/
```
