# Beth's Games (was Made of Mahjong)

A single-file web game (`index.html`) for Beth, hosted on GitHub Pages from the `gh-pages` branch.

## Shipping a change

1. Bump `APP_VERSION` near the top of the script in `index.html`. The live game compares it against the
   server copy and shows Beth a "new update is ready" banner with a Refresh button. If you forget,
   she won't be prompted.
2. Commit, then push to both branches: `git push origin main && git push origin main:gh-pages`.

## Things to keep true

- Every board must stay winnable. Beginner levels and classic (no-tray) mode deal with `solveAssign`
  ("playing backwards" so each pair is free at the same time). Beth's levels and the Daily Challenge use
  `dealTray`: harder deals that need the tray, guaranteed winnable with at most `MAX_OPEN` (2) tiles waiting.
  Shuffle falls back to laying tiles out flat if stacking leaves no way out.
- Difficulty: each level has a fixed tier from `tierFor` (EZ PZ, CHILL, TRICKY, HARD, UNBEATABLE). Levels come in
  streaks of 3 to 7 that start at EZ PZ or CHILL and climb fast to HARD or (about 2 in 3) UNBEATABLE. Each tier in `TIERS` sets its boards,
  deal settings (`maxOpen`, `pOpen`, `pEasy`, `tries`), star multiplier, and entry-screen line.
- Special Challenges (`isChallengeLevel`, the Daily Challenge, `CHALLENGE` boards): steamers block the tiles under
  them (`ub`) until the tiles on their lid (`ob`) are gone, enforced inside `isFree`; about a third of tiles are
  hidden and can be peeked `PEEK_MAX` (2) at a time. Steamer tiles on a steamer's own layer must not overlap it.
- Gravity levels (`isGravityLevel`, `GRAVITY` boards): one layer in columns; `settle` drops tiles after every removal,
  and dealing (`dealTray` with `grav`), Shuffle (`gravityAssign`), and Hint (`solveFrom`) all simulate the falls.
- Each level has a look from `lookFor` (edge color, table shade, decoration seed, mirrored or not).
- Hot tile (`setupHot`, `hotAfterMove`): a pair near the top glows; a move countdown starts once it's reachable.
- Hint, Undo, and Shuffle are scarce (`useBoost`, `giveBoost`, `boostBadges`): an inventory in `stats.boosts` shown as counts on
  the buttons, earned from chests, all 3 daily goals, Daily Challenge wins, and milestones; at zero a second tap buys one
  (`boostPrice` doubles per purchase that day). Tests that call `reshuffle`/`hint`/`undo` in a loop must top up `stats.boosts`.
  UNBEATABLE (tier 4) hides about a third of tiles on every non-gravity level.
  Losing (`trayFull`, `showLoss`): on tier 2+ there's no buying mid-level, and a full tray with no Undos is a loss (sad Waddles,
  then a pep talk, Try again re-deals the level); counted in `stats.losses` / `stats.lossByTier`. Bomb tiles (`setupBomb`, `bombAfterMove`, `bombExplode`): on ~1/3 of tier 2+ tray levels
  (not gravity or daily) a pair gets a move fuse; `solveFrom(n, true)` returns a full winning line and the bomb is a pair that line
  clears by move 5-14, fuse = that move + `BOMB_SLACK`, so it's always defusable. `G.bomb` is in undo snapshots. Losses (and bombs)
  go to `stats.lossLog` and the Google Form too. Closet items can carry a `say` line and
  `proper:true` (keeps names like "Owen's Boots" capitalized via `itemLabel`). The `feet` slot draws a left shoe; `pengSVG` mirrors it
  for the right foot and hides the bare feet. Bump `APP_VERSION` with every change.
- Waddles' Orders (`setupOrder`, `orderAfterMatch`, `orderTick`, ticket `#obar` where `#lbar` would be): on ~1/3 of tray levels
  tiers 0-3 (never UNBEATABLE, Daily, lightning, bomb, or mercy levels; a level gets lightning, else bomb, else order, else hot tile)
  he asks for 3 kinds of tile; a pair of each within `G.order.left` matches pays `orderStars()` (200 x tier mult) at the win plus
  `ORDER_WANDER` (3) wanderlust. Missing it costs nothing. Built from a real `solveFrom(…, true)` line (`orderFirsts`) plus
  `ORDER_SLACK` ([3,2,2,2]), so it's always fillable. The ticket stays up all level (filled / "Next time!") and its `orderKey`
  cache includes the kinds and his outfit and resets on each deal. The first order ever gets a notice card (`stats.orderHi`); Shuffle calls `rearmOrder` (never shortens). `G.order` is in undo snapshots; stars are paid
  in `win`, so Undo can't pay twice. Logged in the fun kind as "+ Order" / "+ Order filled".
- Lightning rounds (`isLightningLevel`, `lightningTick`): a time limit on some EZ PZ/CHILL levels; beating it pays
  bonus stars, running out just ends the bonus.
- Penguin closet, labeled "Waddles" everywhere she sees it (footer and home buttons; code still says closet): `ITEMS`, `pengSVG`, `stats.penguin`. An `#cAdv` Adventure button
  sits bottom-right on his stage (his pet is on the left) and shares the ready dot with `advDots`. An original penguin she adopts for `ADOPT_PRICE` (30,000) stars, then dresses with stars. Item art is drawn
  in the penguin's 200x240 box (head top ~y60, eyes y104, neck y132, right flipper ~x160).
- Retention features (one block before `openTrophies`): daily goals (`GOAL_POOL`, `ensureGoals`), treasure chest
  (gems per win), Waddles' mood and postcards (`checkPostcard`), the December advent calendar (`ADVENT`, holiday
  `ITEMS`), the journey map (`openJourney`, milestones every 25 levels), and notes from Lukas (`DATED_NOTES` by
  MM-DD, `SURPRISE_NOTES` on about 1 in 4 days). All of it runs through `winExtras` on a win and `returnChecks` on open.
  `now()` is the game clock; tests can set `window.__now` to pretend it's another date.
- Vita-style extras (one block before `openTrophies`): music (`musicStart`/`musicStop`, `settings.music`, generative WebAudio, starts on
  her first tap), the Picture Album (`stats.albumPieces` counts pieces; `albumPic` gives her tattoos (and Lukas's Greek ship, which is HIS tattoo) first, then Waddles portraits),
  tile styles (`TILE_THEMES`, owned in `stats.tileThemes`, chosen in `settings.tileTheme`, applied as `--tf*`/`--tb*` CSS vars),
  pinch zoom (`zoom`, `resetZoom` from `measure`), and monthly cups (`stats.dailyDays`, `stats.cups`, `cupWin`). Board taps fire on
  pointer up from the pinch-zoom handlers (not pointerdown on #board) so a pinch never grabs a tile.
- Waddles everywhere (block before `openTrophies`): `pengSVG(wear, extra, o)` takes overrides (`o.eyes`, `o.hold`, `o.hat`,
  `o.head`, `o.flipL`, `o.noBg`); `entryScene(tier, G)` draws him in a beach chair (tiers 0-1) or on a treadmill (2-4) whose incline, pace, and heart
  rate come from `runIntensity` (tier, board size and depth, how stingy the deal is via `dealEase`, special level types)
  on the level-start screen (about 1 in 10 treadmill entries he spills: `SPILL_CHANCE`, `G.spill` rolled once per deal in
  `entryScene`, `.wsTrip.on` / `wsSpill` keyframes, dizzy `WS_DIZZY` stars, a `SPILL_LINES` entry line, `.wscene.down` freezes his
  legs once he lands; skipped with Reduce Motion); the home page (`showHome`/`hideHome`, `homeUp` counts as open in `isOpen`) follows the title card;
  `pengCheer` reacts from the footer whenever `praise` fires. Faces: `pengFace(svg, f, ms)` toggles `f-love|happy|meh|wow|worried|blush`
  (drawn in the `pfx` group of every Waddles); item opinions come from `ITEM_LOVES`/`ITEM_MEH`/`ITEM_BLUSH` (`itemOpinion`), and an item
  with `angry:true` in the hold slot gives him the angry face. Scene penguins carry class `scene` and skip the random idle moves.
  His look matches Lukas's 3D model (a soft matte vinyl toy): shared gradients in `PENG_DEFS` (injected into `#tileDefs` once;
  `wdBody`, `wdCream` for face and belly as one piece, glossy `wdEye`, soft `wdCheek`/`wdCheekHot`/`wdCheekMad`). Gradients only, no SVG filters.
  Moves include waddle, twirl (never mirrors, so item text stays readable), and boop (closet tap). New flipper moves need a
  `.peng.holding.m-*` guard so a held item stays steady.
- "Was this level fun?" (`funReset` in `win`, `openFunTrack`): answers live in `stats.fun` (merged by timestamp in `mergeStats`),
  each with level, tier, board, kind, seconds, helps, and `APP_VERSION`, so difficulty changes can be compared by version.
  `funSync` also posts each answer (one text line from `funLine`) to Lukas's Google Form (`FUN_FORM`, `FUN_ENTRY`), sending anything
  newer than `stats.funSentTs` so offline answers catch up. Don't point tests at the real form: intercept docs.google.com.
  Each row starts with who played (`settings.player`, Beth by default; the 🎮 Playing button in Options switches a device to
  Lukas), saved as `p` on fun and loss entries.
  `openPing` also sends a live "📱 Opened the game" / "Came back to the game" line (player, level, wins, Home Screen app or
  Safari, date, version) on load and after 10+ minutes away, at most once per 10 minutes. It's never queued.
  Live letters (`letterFetch`, `letterCheck`, `openLetters`): Lukas types letters in the "Letters for Beth (Mahjong)" Google Sheet
  (`LETTERS_SHEET`, view-only by link; A = optional show-on date, B = letter, C = his how-to, never read). The game reads A:B via
  gviz JSON on load and on return (at most every 5 min, cached in `mfb.letterCache`), and delivers one letter a day, oldest first,
  dated ones not before their day. A letter counts as read only when she taps through it (`stats.letters`, merged by id;
  `stats.letterDay`), then a "💌 Read your letter" row goes to the form. Ids hash the text, so editing a read letter resends it.
  Today shows "💌 Letters from Lukas" to re-read them. Tests must stub the gviz URL too (it's on docs.google.com).
- Hint uses `solveFrom` (a look-ahead search) on tray boards, so it always points toward a win. Hinted tiles (`hintIds`) stay lit
  (bright gold ring and glow) until she taps that tile; `render` keeps the class, and a new deal, Undo, or Shuffle clears them.
- Design pass (Dec 2026): the win card goes praise, Lukas's note (`.note`, handwritten `.letter` fonts, slight tilt), a one-line Vita
  benchmark (`.beat`), stats, then "Was this level fun?" (so it shows without scrolling), then reward chips from `winChipsHTML`
  (actionable first; 2+ trophies collapse into a "🏆 N new trophies" pill that opens on tap; album/chest/wanderlust share one line).
  Countdowns (bomb, hot tile) say "moves" (each tile sent to the tray); the order ticket says "matches left". Tier 2+ entry cards
  always show the no-buying / full-tray line (`#eLock`, or `.eLockIn` inside another box; `.entryCard.dense` keeps crowded cards on
  screen). `bombHello` explains the bomb number once (`stats.bombHi`). Restart is "Start over" (`.btn.soft`) with a tap-again confirm;
  "Try again" is only after a loss. Toasts that don't fit the tray gap get a soft dark pill (`.boxed`). Header/footer sit above
  `#scenery`, and FX rocks land on top of the footer. A `prefers-reduced-motion` block calms decorations. Vibration hides when
  `navigator.vibrate` is missing. The title card and theme-color follow her scene; Your Journey uses the parchment Adventure look.
- Dec 2026 additions:
  Fair bombs: the fuse badge is big (px-sized) and drawn in a layer above all tiles (`#board .bombBadge.onTop`, keyed `'bb'+id`
  in `tileEls`); at 3 moves or fewer the tiles tick (`urgentB`, `bombTick`) with a red opacity halo and a one-time toast
  (`G.bombWarned`, outside undo). Her first `BOMB_GENTLE` (3) bomb levels add `BOMB_GENTLE_SLACK` (4) via `bombSlack` / `G.bomb.gentle`,
  counted in `stats.bombLevels` / `stats.bombLast`. Win log: `funReset` pushes every win to `stats.winLog` (ts one ms before the fun
  answer so both send); `funSync` sends fun + losses + wins in ts order ("✅ Won") and re-runs if called mid-send (`funAgain`).
  Win count: 158 wins at level 1,634 is right (levels continue from Vita's 1,476 = `START_LEVEL`); a one-time `stats.winsFix`
  check only raises `stats.wins` if the save shows uncounted wins, and `mergeStats` keeps the max. Christmas present (`xmasHome`,
  `xmasOpen`, `xmasCard`, Dec 25-31): tree and gift on the home page, `XMAS_STARS` (10,000), the exclusive `xmasscarf` (price 0,
  never in the shop unless owned), `XMAS_NOTE` / `XMAS_NOTE_SOLO`; `stats.xmasGift[year]` is 1 opened, 2 note read
  (`xmasNoteBack` re-shows an owed note). Weekly postcard (`checkWeekly`, `weekRecap`, `stats.weekCard` = that Sunday): first open
  on or after Sunday recaps last week from `stats.games` / `winLog` / `dailyDays`, only real numbers, skipped in an empty week,
  waits while he's away or not adopted.
- Pop-up notes (`toast`) are shadowed white text with no box, placed in the gap between the tray and the board on the game screen.
  After a new size, `render` runs `fitBoard`, which shrinks the tiles if the board doesn't really fit the stage (8px clear above and below).
- No two tiles in the same layer may overlap (|dx|<2 and |dy|<2 at the same z). The free-tile rule assumes it,
  and an overlapping tile looks tappable but is covered. Check every new layout for this.
- On iPhone, the Home Screen app and Safari have separate storage. Options has Copy/Paste my progress
  (`exportCode`, `importCode`, which merges with `mergeStats`). Keep new saved fields mergeable there.
- Saving: `saveStats()` batches into one write at the end of the task; code that reads localStorage right after
  (export, import, the update button) uses `saveStats(true)`. `statsHold` blocks writes while a pasted progress code reloads.
- A lost level stays lost: `isLost`/`lostKind` bring the loss screen back after a reload, the loss card ignores backdrop taps,
  and a full tray never takes a 5th tile. The full-tray Undo rewinds past dead ends (`trayDead`) for one Undo.
  Shuffle on a bomb level re-arms the bomb on a pair from the new winning line (`rearmBomb`), so it stays defusable.
- Rank uses `rankStars()` (balance plus what Waddles, the closet and tile styles cost), so spending never lowers it.
  Advent doors are per year (`advYear`). A Daily finished just after midnight counts for the day it was dealt.
- Audio goes through `ac()`, which suspends the AudioContext after 15 quiet seconds (music off) or when hidden.
- Economy (Dec 2026): `PRICE_SCALE` (2.5) multiplies closet and tile-style prices once at load; Royal Crown is 60,000,
  adopting stays 30,000, and chest/postcard gift pools use `2500*PRICE_SCALE`. The Prize Wheel pays 300-2,000 (jackpot 10,000);
  a defused bomb pays `250*mult`.
- Pets: the `pet` slot (Pets tab) draws beside Waddles' left foot, outside `pbody` (class `ppet`). Mochi the Seal Pup is 150,000.
- UNBEATABLE mercy: `stats.tryAgain` counts straight losses on one level; from the 3rd try Waddles helps (`G.mercy`):
  HARD-sized deal, no face-down tiles, no bomb, same stars. Logged as "(Waddles helped)" in the fun/loss kind.
- Gravity levels can't really be lost, so `tierFor` caps them at CHILL (`baseTier` is the streak tier) and they're never lightning.
- The win card's Next button is pinned (`.winGo`, sticky) so it's never below the fold on a phone. In the closet, `.cHead`
  (close button, name, stars, Waddles' stage, and the Buy button in `#cAction`) is sticky, so Waddles stays in view while the merch grid scrolls.
- Performance (keep it smooth on her iPhone): `render()` keeps tile elements between draws (`tileEls`, keyed by id) and only
  touches what changed; a new G or tile size rebuilds. Glows (hint/hot/bomb) are `::after` box-shadows whose opacity pulses,
  never animated `filter`. Lower-layer faces are shaded with a black `.face::after` overlay (`--dfa`), not `filter:brightness`, and the flying tile (`.flyclone`) has `will-change:transform`, so a tray move never repaints the board. Tray tiles glide to new slots (a FLIP animation in `render`); while a matching tile flies in, `trayHold` keeps the tray still so
  a tile between the pair slides over only after the pair pops (a new tap or `cancelFlights` ends the hold). The
  flying tile drops its shading and glow before it lands, and a landed tile settles with a small scale bounce. Moving decorations (snow `.flake`, scenery `.fallH`, twinkles `.twH`) are HTML elements animated with
  transform/opacity, not animated SVG children (Safari runs those on the main thread). The footer Waddles is `calm` (blinks,
  moves now and then); after 20s without a tap `body.idle` pauses decoration loops. The FX canvas is capped at 2x density. Tile faces use no SVG filters (they blur on iPhone): the rose (`roseWC`, her right-forearm
  watercolor rose tattoo, lying on its side, stem on the left) is layered translucent washes and pigment edges, with
  soaked-in bleeds from fade-to-clear radial gradients in `TILE_DEFS` (`wcPink`, `wcTeal`...), brush-drag streaks, and drips.
- Waddles' Adventures (block after `openJourney`): wins add energy to `stats.adv` (`ADV_GAIN` 1/1/2/2/3 by tier, +5 Daily, +1 on a loss: about 50 wins to fill);
  at 100% she sends him (`advStart`, at most `ADV_PER_DAY` = 2 a day) to the next of `ADV_STOPS` on the parchment map
  (`openAdventure`/`renderAdv`/`advMapSVG`). Trips take `ADV_TRIP_MS` (2h); each win cuts 12 min, capped at half the trip.
  `advCheck` only queues the story (`advStoryNotice`); the trip is applied when she taps it (`advArrive`), so a reload never loses
  a story or pays twice. Arrival pays stars, gives the stop's Place item once, then grow/trophy/"all packed" cards. Growth stages
  (`advStages`, scale .72 to 1) are drawn by pengSVG as a feet-anchored scale wrapper (`o.grow` overrides), so items stay aligned.
  `advHello` explains it once (`stats.adv.hi`). `mergeStats` keeps the further-traveled `adv`. Postcards wait while he's away.
  Its look is a cozy storybook, "Home and Back Again": an old hand-inked map (`advMapSVG`, `advDoodle`, `ADV_HOME_ICON` with a
  round green door), red footprints on the road walked, chapter cards ("Chapter VI: In Which...", `roman`, `.advPage` drop cap),
  "wanderlust" instead of energy, and the IM Fell English web font (loaded without blocking; Georgia offline). Keep it original:
  no Tolkien names, places, or quotes. The road (route 2, Dec 2026): Home Igloo, Prescott, Phoenix, Flagstaff, Lexington VA,
  Arlington TX (UTA), Dublin, Wales (no whales), London, Ellis County, Paris, Hamburg, Berlin, Milan Airport (`skip:true`: he never
  leaves the airport; crossed out with a SKIPPED stamp), Home Again. `advState` moves anyone who'd only reached the old first stop
  back to Home. Stops can use `ADV_PROPS` for a story-only prop and `again` for their own repeat-visit line.
  Re-reading: tapping a stop he's reached (`advVisited`: this lap, or every stop after a full lap) opens its first-visit chapter
  (`advReread`, Chapter = stop index) as a read-only card, with no stars or items; the map comes back at the same scroll (`advKeepScroll`).
- Dec 12 2026 (feel and fixes):
  Undo history is saved (`mfb.hist` / `mfb.dailyHist`, tagged by `G.deal`, `HIST_KEEP` 25, written when `histDirty`); every resume goes
  through `enterGame` (and `resetPlay` clears hint, selection, busy, flights). If a full-tray Undo runs out of history while `trayDead()`,
  the Undo is refunded and `fullCard(true)` offers Shuffle or Start over. Snapshots also hold hidden/peek, `G.peeks`, and on challenge
  boards the steamers and ub/ob. Bombs: matching a bomb tile with a non-bomb copy calls `bombRetarget` (badge hops to a clear pair from a
  fresh solver line, fuse never shorter, `rearmBomb(known)` fallback); the defuse bonus (`bombStars`) and `hotWon` are paid in `win()`.
  A press that hasn't moved 10px always plays, however long it's held. Merges: `funSentTs` takes the min (rows the other side sent get
  `sent:1`), advent doors come from the newer `adventYear`, pasting keeps this device's `settings.player`. The update check on return runs
  at most every 5 min (`updAt`).
  Feel: `#tray.tight` (3 waiting, none with a known free mate) breathes red on the last slot and Waddles looks worried once (`tightWas`);
  tapping a tray tile rings its board partners (gold free, faint covered; `rings`); a blocked tap rings its blockers (`blockers`,
  `ringTiles`; steamer lid first, "Clear the lid first"); `.pressed` uses the CSS `scale` property (`pressTile`/`unpress`). Entry cards
  close on a tap anywhere after 400ms (1400ms on tier 2+), and tiers 0-1 show Let's go at .8s. Panels in `NAV_PANELS` keep a `navStack`,
  so closing a child goes back to its parent; `closeAll(true)` is for "go play" actions.
  Two-way letters: `stats.sayLog` rows (`say`: read/react/reply) from `sayQueue`, formatted by `sayLine`, sent by `funSync` in ts order and
  marked `sent:1` one by one (they never move `funSentTs`). `letterRead` queues the read receipt (replaces the old live ping). Reaction chips
  (`REACTS` 💛 😂 🥹 😊) on Lukas's win note and on letters (`letter.r`/`rt`), "Write back" (`wbOpen`/`wbSend`, 280 chars, saved in
  `letter.w`, shown in Letters from Lukas). mergeStats merges `sayLog` by ts and letters per id (newer reaction, all replies).
- Milestone love letters (block after the live letters code): longer letters she earns, from the "Milestones" tab of the letters sheet
  (gviz `&sheet=Milestones`, A = milestone, B = letter with line breaks as paragraphs, C = his notes). Old versions only read the first tab,
  so they can't deliver these early. `msFetch` (5 min throttle, cache `mfb.msCache`, fails quietly), `msParse` (win/level/unbeatable/
  daily/cup/adventure home/days/anniversary, forgiving about plurals, commas, "200th", number words; junk is never delivered), `msValue`,
  `msEarned`, `msTitle`, `msShort`. `msCheck` runs from `winExtras` (queued behind the win card), `returnChecks`, adventure arrival, and
  after a fetch; one a day (`stats.msDay`, separate from `letterDay`), oldest row first, and it waits while she's mid-level (`msMidLevel`).
  Notices can carry their own `show(next)` view; `msOpen` is the big view (#msv: Waddles brings a sealed envelope, tap to open, the paper
  unfolds, transform/opacity only, Reduce Motion fades), waits for the title card (`msWait` prevents a double open), and counts as read on
  Close. Reactions/Write back reuse `sayReact`/`wbOpen`/`wbSend`; rows name the milestone ("💌 Read your milestone letter (200 wins)").
  New stats: `unbeatWins` (tier-4 wins, backfilled from winLog), `playDays` (unioned with the logs on every load), `firstDay` (merges to the
  earlier). Letters from Lukas lists them with 🏁 (`msItemHTML`). Letter text lives only in the sheet, never in the repo.
- Dec 13 2026 (next five):
  Fun answers: after a No, `.funWhy` chips (Too hard / Too long / Felt unfair / Boring) save `r.why` and `r.at` on the `stats.fun` entry;
  the chip handler rolls `funSentTs` back so the row re-sends as "👎 No (Too hard)" (a second row by design). mergeStats merges `fun` by
  `ts|l`, newer `at||ts` wins. The question fades in at ~0.55s, before Next (1.1s). `funKind` adds " + Bomb defused" / " + Bomb" /
  " + Beat the clock". Write back drafts live in local-only `mfb.wbDrafts` (`wbDraftSet`, `wbTail`, `wbFlush`), restored open in
  `letterCard` and `msOpen`, cleared on send. Bombs on Special Challenge (steamer) boards get `BOMB_STEAM_SLACK` (2) in `bombSlack`
  (from her data: every loss she's had was a bomb, mostly on Steamer Garden).
  Feel: freed tiles shine (`shineArm` set right before the one draw of a move; `render` compares `lastFree`; `shineIds`, `shineTiles`;
  never on Undo/Shuffle/Hint/new deal; skipped with Reduce Motion). Shade locked tiles uses the `.face::after` overlay (no filter).
  `wadReact(kind)` ('save', 'last6' once per deal via `G.w6`, 'undo'), one throttle `WAD_GAP` 8s. iPhone haptics: `IOS_HAPTIC`,
  `hapTick(n)` clicks a hidden label around `<input type=checkbox switch>`; only call it synchronously inside a tap (never timers).
  Smoothness: `render()` does all layout reads first, then writes; the tray rebuilds only when its HTML changes (`tray._th`; anything
  that moves tray tiles by hand must clear it, like `bombExplode`); pending is a class; the FLIP glide uses pre-read slot rects;
  `trayVer`; `fitTitle`'s key ignores digits; `VW`/`VH` cache the window size; slot glow and tray jolt are Web Animations
  (`LANDED_KF`, `JOLT_KF`), never forced reflow. `toTray` measures first and draws once. `start()` runs after `showTitle()` on the next
  frame (300ms fallback), so code that runs early must handle `G` being null. Audio waits for a first touch (`gestured`, `audioUnlocked`).
- Beth's Games + TriPeaks (Dec 22 2026): the home page (`#home`) is a game picker: `#hmGo` Mahjong, `#hmTp` TriPeaks, filled by `hubFill`/`hubArt`; `settings.lastGame` puts the last game on top (`.fav`). Mahjong's header has a home button (`#mjHome`, first in `.hleft`); TriPeaks has `#tpHome`. TriPeaks lives in `#tp` (full-screen layer, z 12000; `tpShow`/`tpHide`, `body.tpOn`, `tpUp`) with a Flagstaff log cabin look (night sky, San Francisco Peaks over the three card peaks, pines, `tpWoodsSVG` cabin, log porch; Zilla Slab ranks, buffalo-plaid backs). Rules: 28-card layout (3/6/9/10), 24-card deck, +-1 rank with K-A wrap. Scoring: min(100, 5 x streak) per card, +100 per peak, +200 clear, +25 per deck card left, x feel mult (Easy Trail 1, Ridge Walk 1.25, Summit 1.6). `tpDeal(n)` is seeded by deal number and built around a clean path (`tpCleanDeal`: a removal order the covers allow plus a +-1 rank walk from the pile card, so all 28 clear without a draw; the other 23 cards are the deck); random no-draw play finds it about 3% of the time (`tpCleanPlayout`). Winning with no draws is a Clean sweep: `TP_SWEEP` (500 x mult), `stats.tp.sweeps`, the Trailblazer trophy, ", clean sweep" in the form row; the first draw shows a gentle note (`cleanHi`, 3 times) and `cleanTold` announces it once. Undo is free; Hint follows the clean path while it is open (`tpCleanFrom`), else the solver line; out of cards offers Back up / Play again / New deal (one Stuck row). Saves: `mfb.tp` (deal in progress, per device), `stats.tp` (deal, played, best, fastest, summit, peaks, stuck, hi), `stats.tpWins`, `stats.tpMiss`; all merged in `mergeStats`. `T.paid` is saved before stars are paid, so Undo can't pay twice. A win goes through `funReset(ctx)` and `winExtras({game:'tp'})` (goals, chest, album, postcards, wanderlust, trophies, letters, milestones) and the shared `#win` card via `winSkin('tp')`; `nextNote(n,'tp')` mixes in `TP_NOTES` and skips mahjong-only lines (`MJ_ONLY`). Rows carry `g:'tp'` and `funLine` writes "TriPeaks deal N". `msValue('wins')` counts every game's wins (retired ones too); `stats.wins` itself stays Mahjong only. TriPeaks sources were built from scratchpad tp/*.js (now inlined).
- Bloom Grid and Storm Sweeper were removed in Dec 2026 (Beth didn't take to them): no code, layers, hub cards, fonts, notes or
  trophies are left. Kept on purpose: `stats.gpWins`, `stats.lfWins`, `stats.gp`, `stats.lf` still merge in `mergeStats` (so a pasted
  code never drops them) and still count in `msValue('wins')`; old `g:'gp'`/`g:'lf'` rows still format in `funLine`, the Fun tracker
  and the CSV as plain "Bloom Grid"/"Storm Sweeper" labels; earned gp/lf trophies stay in `stats.trophies` (just not listed). On load
  the `mfb.gp.*`, `mfb.gpCur`, `mfb.lf`, `mfb.lfLv` keys are removed and a `settings.lastGame` of 'gp'/'lf' falls back to 'mj'.
- Klondike (Dec 24 2026): the third game, standard Klondike solitaire on a Sonoran desert night ("Solitaire under the desert stars").
  Layer `#kl` (`klShow`/`klHide`, `klUp`, `body.klOn`; header `#klHome`, `#klDealT`, `#klFeelT`, `#klMenuB`; ledge tools `#klUndo`,
  `#klHint`, `#klModeB` (flips Draw 1/3), `#klPengB`), overlays `#klMenu` (`.klPick` Draw 1 / Draw 3 picker, New deal, Play again,
  How to play, Options, Beth's Games), `#klHow`, `#klStuck`. Hub card `#hmKl` (with a NEW tag until she plays). Rules: 7 columns,
  build down alternating colors, only a King (or King-led run) in an empty column, foundations by suit (cards can come back down),
  Draw 1 (default) or Draw 3, unlimited passes; each mode keeps its own deal (`klDeals`, `klMode`). Position P = {cols, dn (face-down
  counts), fd (counts), T (talon: waste then stock in draw order), p (cards drawn)}; card c: rank c%13, suit c/13 (S H D C).
  Every deal is winnable: `klSolve` (DFS, safe auto-foundation moves, move ordering, transposition keys, node cap and `until` time cap)
  must prove a deal before it is used. `KL_PRE` precomputes deals 1-3000 per mode (one char each: reroll a and feel, base 62); past that
  `klMake` searches at runtime (max ~260ms at 4x CPU throttle; the next deal is prefetched). Feel comes from solver effort (`KL_EASE`):
  Sunset Stroll x1, Canyon Trail x1.25, Starlit Climb x1.6 (`KL_FEEL`, wanderlust 1/2/3); deals 1-3 are always Sunset Strolls. Check
  generator or solver changes with scratchpad kl/t_gen.js (proves and replays deals) and kl/t_perf.js (4x throttle).
  Play: tap sends a card to its foundation when safe, else the best column; drag uses pointer events (`touch-action:none`, a press
  under 10px is a tap); tapping the deck draws, tapping the empty deck turns the waste over; once everything is face up and the stock is
  empty, `klAutoFinish` flies the rest home. Undo is free and unlimited (counted). Hint follows a solver line (`klLineFrom`, cached by
  position in `klSol`, time capped); with no way through, `klStuckCard` says so gently and offers Back up to a winning spot (`klRewind`),
  Undo, Play again, New deal (one Stuck row per deal). No timers on screen. Cards are persistent elements (`klEls`) moved with
  transforms; face-down cards fan tighter than face-up, long columns squeeze to stay above the ledge; the Draw 3 fan stays clear of
  the foundations. Stars: `KL_BASE` (1,000 Draw 1 / 1,500 Draw 3) + `KL_NOHINT` (200) + `KL_FEWUNDO` (150, 3 undos or fewer), x feel.
  `K.paid` is saved before paying. Saves: `mfb.kl` ({m, d:{1,3}} deals in progress, per device), `stats.klWins`, `stats.kl` (hi, played,
  clean, climbs, stuck, deal/w/best/fewest per mode), merged in `mergeStats` (counts max, best time and fewest moves min). Shared path:
  `funReset(klFunCtx())`, `winExtras({game:'kl'})`, `winSkin('kl')` ("Moves", "Was this deal fun?", `#klWinArt`), `nextNote(n,'kl')` with
  `KL_NOTES`; rows read "Klondike deal 12 (Draw 1)". Trophies kl1, kl25, kl3, klStar; weekly recap line; title card and openPing name it.
  Look: indigo-to-violet sky, opacity twinkles, moon, Milky Way, string lights, mesa ridge and saguaros, a coyote that yips now and then,
  shooting stars and brighter stars at the win (`#kl.starry`); cards on a Navajo-inspired (generic geometric, no sacred symbols)
  terracotta/turquoise/sand blanket, desert backs, sun/moon/star court panels, Rye heading font (non-blocking). Footer Waddles gets a
  straw hat and lantern when his own hat/hold slot is free (`klPengRefresh`). Sources: scratchpad kl/*.js, kl.css, kl.html, built by kl/patch.py.
- Home page: built for 4 games (`#home.four`, `.n3`/`.n4` from the visible card count in `hubFill`). With 3 the favorite spans the top
  row; a fourth `.hmGame` button drops into the 2x2 grid with no other change.
- Word Nook (Dec 2026): the word game (letter wheel, swipe to spell into a little crossword; never call it Wordscapes) in a cozy
  library window seat. `#wd` layer z 12000 (`wdShow`/`wdHide`, `wdUp`, `body.wdOn`, `wdHome`), hub card `#hmWd` (appended at runtime;
  4 cards = `#home.four.n4`). Levels: 450 precomputed in `WD_LV` ("letters:word{x}{y}{a|d},...", 15 chapters x 30 in `WD_CH`, each
  with time of day, rain and lamp colors), dictionary `WD_DICT_ENC` (front-coded, 3,722 common words; bonus words are every dict word
  spelled from the wheel that isn't in the grid). After 450, `wdIdx` re-reads the second half. Built offline by scratchpad wd/gen/build.js
  (SCOWL via wordlist-english + SUBTLEX-US frequencies, blocklist in gen/block.js); check any change with wd/gen/validate.js
  (letter counts, connected, no illegal adjacencies, every run is a placed word, unique). Play: pointer capture, `touch-action:none`,
  ribbon segments are transform-only (`wdSegTo`), release submits (`wdSubmit`/`wdFind`/`wdBonus`). Gentle economy: 3 free hints to start,
  Letter = 1 hint or 100 stars, Word = 2 hints or 300 stars (tap-again confirm), bonus jar every `WD_JAR` (5) = +1 hint, +5 stars per
  bonus word, chapter end +500 stars and +2 hints, +25% with no hints. No losing. Saves: `mfb.wd`, `stats.wd`, `stats.wdWins`
  (merged in `mergeStats`); `WD.paid` saved before paying. Shared path: `funReset`, `winExtras({game:'wd'})`, `winSkin('wd')`,
  `nextNote(n,'wd')` with `WD_NOTES`; rows read "Word Nook level 12" with the chapter name. `msValue('wins')` adds wdWins.
  Trophies wd1/wd50/wdShelf/wdJar. Look: window with rain columns (HTML, transform/opacity), shelves, wall sconce, knit blanket,
  mug steam, wooden letter blocks, library-card squares with a stamp, Alegreya font, Waddles in reading glasses with a book
  (`WD_GLASSES`/`WD_BOOK` via pengSVG overrides unless she wears eyes/hold items). The `wd` prefix is shared with Waddles' gradient
  ids (wdBody, wdCream, wdEye...): never add an element with one of those ids. Sources: scratchpad wd/*.js (now inlined).
- The repo is public. Don't commit anything private (the text-message export never goes in here).
- The "beat X% of Vita Mahjong players" numbers are a built-in benchmark, not real data. The real
  comparisons are her personal records in `recordGame`.
