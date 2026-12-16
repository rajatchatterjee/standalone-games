# Tidy Corners: adding a season

A scheduled task runs this guide twice a month. Its job is to make sure that the
next season has its rooms ready **before** it starts, and that the season dates in
the game are correct. The game itself switches the festive look on and off by date.

## The season calendar

| id | Season | Window (look switched on) | Status |
|---|---|---|---|
| `sankranti` | Makar Sankranti (kites) | 7 to 20 January | built |
| `holi` | Holi | about 10 days before Holi to 3 days after (moves each year) | to build |
| `summer` | Summer holidays (mangoes, beach, ice lollies) | 15 April to 31 May | to build |
| `monsoon` | Monsoon (rain, chai, paper boats) | 25 June to 10 August | to build |
| `ganesh` | Ganesh Chaturthi | about 7 days before to the visarjan day (moves) | to build |
| `pujo` | Durga Puja (Pujo) | Mahalaya to Bijoya Dashami (moves) | to build |
| `diwali` | Diwali | about 10 days before Lakshmi puja to Bhai Dooj + 2 (moves) | built |
| `xmas` | Christmas | 1 to 27 December | built |
| `newyear` | New Year | 28 December to 6 January | built |

When two windows overlap, the season listed first in the `SEASONS` array in the game wins,
so keep the array in calendar order and make windows not overlap.

## What each run does

1. Find today's date. Look at the next 45 days.
2. **Dates.** For every season in the `SEASONS` array that moves each year (`dates:{...}`),
   make sure this year and next year have windows. Look up the real festival dates with
   web search (prefer drikpanchang.com or a government holiday list) and set the window
   as the table above says. Fixed seasons use `from`/`to` and need nothing.
3. **Build.** If a season in the table starts within the next 45 days and the game has
   no rooms for it yet, build it now (next section). Build at most one season per run.
4. If there is nothing to build and no dates to fix, change nothing and say so.

## How to build a season

Follow the Christmas block in `tidy-corners.html` (search for `CHRISTMAS SEASON`). It is
the model for everything below. Put the whole season in one block of its own, inserted
just before the `play logging (GoatCounter)` block, headed
`/* ===== <NAME> SEASON ===== */`.

1. **Calendar entry.** Add `{id,name,from,to}` or `{id,name,dates:{...}}` to `SEASONS`
   (top of the script), in calendar order.
2. **Switch.** Under `const XMAS=...` add `const <ID>={look:ACTIVE==='<id>',levels:true};`
   and a line `if(<ID>.look)document.documentElement.classList.add('<id>');`.
3. **Look.** CSS for `:root.<id>` (light and both dark variants, like `:root.xmas`),
   a story banner class, a wall garland function used in `room()` (like `pineSwag`),
   the home-page strip in `renderHome` (`toranStrip`), and a small accessory for Kachori
   added by wrapping `kachori()` (only while `<ID>.look`). She is a fluffy white cat with a
   pink bow and blue eyes; keep her recognisable.
4. **Items.** 12 to 16 new `IT` entries drawn in SVG with origin at bottom-centre, sized
   like the existing ones. Add a seasonal pillow variant and trash variant (use the next
   free number range: Christmas uses 30+, New Year 40+ and Sankranti 50+, so use 60+, then 70+ ...) and a `letterK`
   variant (her monogram goes in every level). Add flat items to `NOSH`, big floor items
   to `BIGZ` and the rug list in `makeItems`, lights to `GLOW`, new pattern or gradient ids
   to `DEFIDS`.
5. **Two rooms, four levels each.** Two `scene<Name>(t)` functions, `t` = 1 to 4, built
   like `sceneHearth` and `sceneEve`: level 1 about 8 to 12 things, level 4 about 24 to 30.
   Each room has a bin, a spill surface, Kachori somewhere visible that loose items will
   not cover, and wings for wide screens (`WINGS`). One tappable toy per room (class
   `xtoy`, handled in `playToy`), with a sound and a short toast.
6. **Collections and levels.** Push two `COLS` entries with `season:'<id>'`, and eight
   `LEVELS` with ids `<2-3 letter prefix><room letter><n>` (e.g. `hlr1`), seeds that are
   not used yet, `guided:i<2`, `tier:TIERS[i]`, `wins:KWIN`.
7. **Stories.** An intro and outro for each level in `TALES` (Kachori causes the mess,
   then something warm or funny at the end, two sentences each), a season story string,
   and `STORIES.<id>=btn=>...` for the banner. Plain, warm English; facts about the
   festival must be right.
8. **Win effect and hint.** Add a branch for the prefix in `win()` (a short animation
   like `snowfall`) and in `startHint()` (a tip about the tappable toy).
9. Update `README.md` (level count and the seasons list), the level count in the
   `<meta name="description">` and `manifest.webmanifest`, and bump the cache name in
   `sw.js` (`tidy-corners-vN`).

Do not change existing levels, ids, seeds or the `tidy-corners-v1` save key: people's
stars are stored against them.

## Checking before you push

Use Playwright (Python) against the local file:

- Open `tidy-corners.html?season=<id>` and `?season=none`: no page errors; the season tab
  comes first with its banner; with `none` its rooms show under Festivals.
- For each of the 8 new levels, call `startLevel(i)` then `place()` every item into a
  matching slot (see the loop in the Christmas test below). Every level must end with
  `G.won === true`.
- Screenshot `staticSVG(level,true)` for levels 1 and 4 of each room and look at them:
  nothing floating in mid-air, nothing overlapping badly, Kachori visible, items on the
  furniture they belong to.
- Screenshot the home page at 390x844 and 1280x860.

```js
for(const it of G.items){const s=G.sc.slots.find(s=>s.kind===it.kind&&(s.bin||!s.filled)&&(!s.after||G.sc.slots.some(o=>o.kind===s.after&&o.filled)));place(it,s)}
```

## Publishing

1. Commit as `Rajat Chatterjee <rajat.fdb@gmail.com>`, fetch and rebase on `origin/main`,
   push to `main`. GitHub Pages serves https://rajatchatterjee.github.io/standalone-games/tidy-corners.html.
2. Also update the Claude artifact https://claude.ai/artifact/Dwz3zBG4GCJw7WTp6NyqKi
   (it is public): publish `tidy-corners.html` as its `index.html` after removing the
   three `<link>` lines for the manifest and icons.
3. Send Rajat a short message: which season was built, the room and level names, when
   its look switches on, and anything that went wrong.
