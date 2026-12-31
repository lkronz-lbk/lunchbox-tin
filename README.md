# Lunch Sorted

Plan a week of packed school lunches in a minute. A static site: a marketing
page, and an installable offline web app. No bundler, no framework, no server.

- **Landing page** — `public/index.html`
- **The app** — `public/app/index.html` (one self-contained file: markup, styles, logic)
- **PWA** — `public/app/manifest.webmanifest`, `public/app/sw.js`, icons in `public/icons/`
- **Deploy** — Netlify, publish directory `public`; the one build command, `node scripts/migrate.mjs`,
  checks the keys and the database address, then applies any new migration

## Running it locally

```
cd public && python3 -m http.server 8099
# then open http://127.0.0.1:8099/
```

A plain `file://` open works for the app too, but the service worker and manifest
need to be served over http, so use the server when testing install or offline.

## What the app does

A name and three questions on first run — cold or microwave, what to keep out, how picky — seed a
food list from a 200-item library and produce a planned week immediately. All four sit on one
screen with the app's own header above them, so a parent answers the lot without scrolling: the
questions are sized to fit inside what the header and the phone's safe areas leave, and `body.first-run`
in `public/app/index.html` is what hands them that room. The sign-in screens are the same shape.
Before any of it, a fixed `.splash` covers the boot with the lunchbox mark filling in a compartment
at a time. It takes the taps it covers — the app beneath is live and invisible, and a stray one
used to reach *Join their household* — and it lifts on the first `render()`, on a hold no longer
than the fill itself, with a last-resort timer in the small service-worker script block so a
throwing app script cannot leave it up forever. From there:

- **Week** — draws a main, side, fruit and sweet per pack day and *assigns* them to days
  by a deterministic pairing score (texture contrast, protein coverage, heavy/light
  balance, tangy against savory); the compartment sheet says which food goes well with the
  main, and the tin carries no trait words. A food chosen by hand from that sheet is locked, as a
  write-in and the kid's pick are, and the toast says so ("Monday: Pasta salad cup, locked"); the
  choice is remembered (`day.chosen[cat]`, travelling with the food when the kid's pick trades it),
  so a day unlock leaves it locked as it does a write-in and the kid's pick, and says so. The tin is compact: 58px cells, an 11px label, the
  food's name, and in the label row a 13px mark with a spoken name where there is something to
  say — a snowflake for keep cold, a lidded box for a sealed container, a pencil for a write-in,
  a lock, the swap arrows that say the box can be changed, a ! for a rule overruled; on Week the
  compartment is a button whose own label repeats them ("Main: Turkey wrap, keep cold, locked.
  Change it"), on Pack, on a gone day and for a caretaker it is not a button. Lock a compartment (the lock on its sheet, open or
  closed, with a spoken name and no word) and it survives the next plan or shuffle; shuffling that
  one compartment on purpose unlocks it. The lock on a day's header locks every compartment with a
  food in it at once, so the Sunday loop is lock the days that worked, then Plan the week; a day
  is shown locked when all of them are. Week's header is one line — the title, the arrow to next
  week, Plan the week — and each day's header carries its lock and its Shuffle, two 44px icons.
  **No lunch** (`day.off`, one flag per day, stamped like any change to the day so it syncs and
  merges by the day's own stamp): "No lunch today" (tomorrow, or the day's name — `relWord`)
  beside the box title on Pack and at the end of each day's chip row on Week takes the day off —
  no box to pack, nothing on the list, never asked about (the archive keeps the flag), never
  picked, no reminder — leaving its foods in place, and the line that replaces the tin ("No lunch
  today. Nothing to pack, nothing on the list.", on `--ground` so it reads as a state, not a card)
  carries **Put it back**; the toast ("No lunch today — nothing to pack, nothing to buy", and with
  two lunchboxes "No lunch today for Emma — …", since the other box is still there to pack and
  to buy for) offers Undo. A box already marked Packed comes off with the day (its checks are
  un-ticked, and Undo puts them back under fresh stamps, as Packed's own Undo does, so a sync
  inside the toast cannot take them off again). A day that has gone gets no button, cannot be taken off and, if it was off,
  stays off with no gone line or sheet; a caretaker sees the state and no button. Coming up and a
  folded second box say "no lunch" for such a day; Week's count is of lunches, not days; a re-plan
  keeps the flag and leaves the day's foods as they are (no draw, no rule count), and Shuffle for
  both lunchboxes leaves the box that is off alone. A rule switched on while a day is off still
  takes a food that breaks it out of that day, and a compartment switched on adds an empty one;
  a day off takes no draw, so **Put it back** fills whatever is empty, as the plan would
  (`refillDay`). A week whose remaining days are all off is done on Shop (`weekDone`); Pack shows
  the No lunch line. Two phones: the newer stamp wins the
  day whole, so a No lunch on one phone gives way to a later edit of that day on the other
  (Plan the week there re-stamps every day ahead), and a No lunch discards the other phone's
  older swap of that day; and a No lunch the other phone first hears of after the day has gone
  is not applied there (the local copy keeps a gone day), so that phone still asks about the box
  and the two copies of that day never agree.
  A day that has gone (its header says "· home") is one line on Week, the main and a count with
  how the box went beside it in three words (`reviewShort`: all eaten, 2 came home, 3 of 4 eaten,
  nothing counted, not answered), and opens the gone day's sheet showing the box as it was packed — every
  compartment it had, even one switched off since — with the came-home answers on it for a parent with the
  plan, for a box Pack could ask about (see Pack, below); for a caretaker, a household without the plan,
  a lunchbox with the question off or a box never packed it is a read-only list. The day lock refuses a gone day and a day with
  nothing in it, and an unlock leaves a write-in and the kid's pick locked, saying so; Shuffle on a
  locked day says "Monday is locked" rather than blaming the food list.
  The words on screen: **Plan the week** plans the whole week (again), **Shuffle** changes one day
  or one compartment, a food that came home twice is **on hold**, a held compartment is **locked**;
  "draw", "resting" and "kept" are the code's words and never a parent's.
  **Write something in** on the compartment sheet takes a name and nothing else — tonight's
  leftovers going into tomorrow's box. It is one compartment on one day: kept, so a shuffle
  leaves it alone; not on the food list (`food.once`, which `foodsOf` filters out), so it is
  never drawn, never offered to another lunchbox and never on the Foods tab; and never on the
  shopping list, because it is already in the house. The compartment carries a pencil and the
  day a *Written in* chip. Only the name is checked against the rules, and the sheet says so
  rather than letting the silence read as a pass. A write-in whose name trips a rule goes in
  flagged and excused (`day.over`), the way a food a parent taps "use it anyway" does — the parent
  typed it deliberately, and a lock alone would not survive `enforceRules`. A rule turned on
  afterwards carries no such excuse, so the sweep takes it like any other food. For the same
  reason the day stops claiming anything it cannot know: `dayFlags` drops *No protein* on a day
  holding a write-in rather than warning about a box it cannot read. It never trades: the kid's pick leaves it where the parent put it,
  because Monday's leftovers would not keep till Thursday. Change it and Clear it are in the same
  sheet; clearing draws the compartment again. Part of the Household plan, like the parent's own
  foods. A write-in no week, archived day or answered question points at is tombstoned
  (`pruneWriteIns`) at the next Plan the week — an answered review keeps one alive for as long as
  that eat row lives, which is the point of keeping it. Whatever replaces one (a shuffle, another
  food off the list) tombstones it and hands it to the Undo, because a write-in is on no list and
  losing it silently loses it for good. `normKid` caps live foods before dead ones, so the
  tombstones can never push the parent's newest real foods off the end.
- **More than one lunchbox** — Plan the week draws them together: the fullest food list leads,
  and every other box starts from the same foods, swapping only where that box's school rules or
  its own food list say otherwise. Shuffling one box, or swapping one compartment, changes that
  box alone. Turn it off under Account → Lunchboxes (**Match the boxes**), or the gear. Week and Foods carry the
  lunchboxes as folder tabs, one tap each. Pack stacks them when there are two: the first box open,
  the second one line — "Leo's box · Today · not packed · 4 parts", "· pick waiting" when the
  kid's pick sits inside — that opens in place on a tap and folds back to "Leo's box · Today ·
  ✓ packed 7:02 am · Liz" once it is packed (the name only when it is not this phone's), so the
  screen shrinks as the morning goes (`FOLD_SECOND` is the one condition that reverses the fold;
  the first box shown is always open, so a first lunchbox with no plan does not fold the only
  box there is); the boxes' questions sit above the boxes, under them for a night-before
  household once the box is home, one card open at a time with the other folded to a line;
  Coming up is the first box's
  week, one line a day (two foods and a count), named when there are two, and carries every
  stacked box's kid's pick on the day it lands, since the second box has no Coming up of its own;
  tapping a day there goes to Week on the first box. From three lunchboxes Pack keeps the folder
  tabs, one box at a time, each tab showing whether that box is packed or still owes an answer,
  and one line names who is left to pack. With matching on, Plan the week
  on Week is the household draw; with more than one box, Plan the week on Week and a day's Shuffle first ask
  whose boxes (a day's starts with the box on screen), leave the rest untouched, and offer Undo; the
  "Plan the week" banner draws everything with no sheet. A food added from the
  idea bank or by hand goes into every lunchbox unless you say otherwise; a box whose rules keep
  it out is skipped and named when another box takes it, and gets it flagged when it is the only
  box. The "Add it to" choice sticks for the rest of the session. The idea bank is not redrawn by
  a tap, so a parent keeps their place down a long list; tapping a row again takes back exactly
  what that tap added, from exactly the boxes it added to, with Undo. A row already checked when
  the sheet opened may be a food written by hand that only shares a name with the bank, so it
  takes two taps: the first arms that row alone ("Tap again to take it off", where its aisle
  was), names the lists, and says so when the food is one of the parent's own; the second takes
  it off every target box, with Undo. The arming dies with the warning that explains it — six
  seconds, a scroll away from the row, or any other tap. **Add all**, on each compartment
  heading, adds everything that section offers and the list does not already have, counts what
  that is, and takes one Undo for the batch; it stops short of the per-lunchbox food cap rather
  than letting a later merge trim the newest away.

  Taking a food off the list never changes a week already drawn. The boxes that hold it keep it,
  marked "off the list", so a lunch the parent was about to pack does not become an empty
  compartment they cannot account for; it is off every draw from that moment, and the next
  shuffle or plan replaces it. Only the views that show what a box holds read `boxFood`; every
  draw, pairing and rules sweep reads `foodById` and never sees it. Both ways out — the trash can on
  Foods and the second tap in the bank — go through `dropFoods`, which writes to no day at all,
  so a day that has gone is untouched by construction. A food in the parent's own words is kept
  after it comes off, under **Taken off** on the Foods tab with its photo and shopping line, and
  **Put back** revives that same record; the ninety-day tombstone sweep leaves alone the most
  recent of those that fit `ARCHIVE_MAX` (60) and `ARCHIVE_BYTES` (120KB, photos counted),
  because the bank's foods can be re-tapped and a parent's own words cannot — and because a
  shelf of photographed foods must never be what pushes a household past what the server takes.
  A food is the parent's own when the bank has no such name, or the bank has it but they have
  put a photo, a recipe, another compartment, another aisle or their own shopping line on it.

  A lunchbox filled with "Fill the
  list for me" is planned on its own until the next Plan the week matches it in; the toast after
  Plan the week says how many compartments had to differ.
- **Plan ahead** — one more week (`kid.next`), reached by the Next button beside the week's date, drawn and
  shuffled like this one, listed on Shop under *Next week*, and rolled into `kid.week` the moment this
  week has gone and its Monday is the one a fresh plan would start on (a week planned two Mondays
  out on a weekend waits its turn; `rollover`, run at boot, on every pull and on every render). Pack and the kid's pick read only this week; the question about what came home
  reads this week and the archive (`kid.past`). Merged and normalised like the first week.
- **Shop** — every planned box rolled into one aisle-grouped list across all lunchboxes. A dish
  goes on the list as what you buy for it (`buy` on the food: turkey and cheese pinwheels are
  deli turkey, cheese slices and tortillas; `ING_AISLE` puts each part in its aisle), one line
  per thing, "3 boxes" beside it when it is for more than one, and the dish it goes into under
  it only when that dish is more than one thing — grapes are a line with nothing under them; a
  dish with a recipe is marked "· recipe". Bank foods carry their lists, a food seeded before
  lists existed takes the bank's, and "Add your own" asks for one. A line is two controls: the
  check on the left (54×56, `have`) and the line itself, which opens a sheet (`lineSheet`) —
  "In 3 boxes this week. Changing a box changes the list.", a row per box into that
  compartment's sheet, "Open the recipe" when the dish has one, and "Already at home" at the
  foot (the recipe button under it, named for its recipe, and opening for a dish off the list but
  still in a box); a caretaker gets the rows without the ways in and no check to be refused on.
  "3 boxes" counts a kid on a day once, however many parts of that box want the thing. **Copy** puts the list on the clipboard
  and **Send** opens the phone's share sheet (Notes, Reminders, a text) where there is one, the
  browser's on the web and the Share plugin in the iPhone app; both carry the same text
  (`listText`, one line a thing by the same rule as the screen: "- Tortillas (3 boxes) — Turkey
  wraps"; the text names no recipe, since nothing in a text can open one). Once every box of the
  week has gone and the coming plan lands on next Monday (`weekDone`, Friday after three through
  Sunday), Shop shows next week's list in its place, or offers **Plan next week** (`plan-next`,
  with Undo); a plan that is simply old on a Tuesday gets the same "Plan the week" the other
  tabs offer. Plan next week settles the week per lunchbox inside one aligned draw (`planAll`):
  the week after for a box whose plan still has days in it, the coming week for a box whose plan
  has gone by, so two boxes with different last pack days never end up a week apart. A check is a pantry row, not a row on a list, and the pantry
  is keyed by the food's name: a food on this week's list and next week's is one check, so
  checking it off under *Next week* crosses it off above as well, and takes it off both blocks of
  the copied list. That is the intent — a jar of peanut butter bought once is bought once —
  and it is what lets a check survive the week it was made in.
- **Recipes** — the sixth tab, and the household's, not a lunchbox's: one list however
  many kids are packed for, so it carries no lunchbox tabs. What the household has kept
  sits above the two the app ships with, each row opening straight into cooking. The search
  matches a name or an ingredient ("oats" for what is in the cupboard) and appears only once
  there are `RECIPE_FIND_AT` recipes to search — a box over a list you can see all of is
  furniture. Once shown it stays for the visit (`UI.recipeFound`), so a search running, a
  recipe removed or the other parent's sync cannot pull it out from under a thumb; leaving
  the tab clears both, and it arrives again with the list that needs it. The section
  heading says where a row came from, so the rows themselves carry no badge, and there is no
  empty panel under the Import button announcing that nothing has been imported. The
  two are free to cook from, food list or no food list; keeping one of your own is
  the Household plan. Those two — a Mediterranean quinoa salad and a bean and avocado wrap —
  come from the USDA's Recipes for Healthy Kids competition, written and tasted by school
  teams of cooks, chefs, parents and students, and published by the US government, so they
  are public domain. `RECIPE` holds only recipes someone else has tested: the steps are
  reworded for a parent and the wait moved to the front where it decides the evening (`wait`
  on the record, shown in `cookHead`), the amounts are not ours to change, and `src`/`url`
  say where each came from. The one substitution is the salad's chicken broth for vegetable,
  so the bank's only salad suits a vegetarian. Both arrive as their own bank foods —
  `Mediterranean quinoa salad` and `Bean & avocado wrap` — rather than onto dishes
  households already have, so no stored food's allergens or `buy` line changes under
  anyone. We write none of our own — a recipe nobody has cooked is worse
  than no recipe, because a parent trusts it. Every other dish in the bank keeps its `buy`
  line and is planned and shopped for exactly as before; a parent who wants a recipe for one
  imports the one they already trust. A recipe is a record on the account (`S.recipes[]`: `n`, minutes,
  what it makes, ingredient lines, steps, where it came from, plus the usual
  `id`/`createdAt`/`updatedAt`/`deletedAt`), and a food points at one with `recipeId`
  rather than carrying a copy — so the same dish in three lunchboxes is three pointers
  to one record, and changing it changes it everywhere. It merges by `unionById` like
  members and lunchboxes, and `pruneRecipes()` drops tombstones at ninety days. A
  document written by v17, with the recipe still on the food, is lifted on the way
  through `normalizeAccount`: one library record per food name, however many boxes held
  it. A food resolves to a recipe by `recipeId`, then the library by name, then the
  bank's by name — the same fallback `buy` uses. A recipe of the household's named after
  a bank dish replaces the bank's row on the tab; removing yours brings it back. Keeping
  one points every same-named food at it, in every lunchbox, with an Undo. The cap is 300
  records (`RECIPES_MAX`), and the byte ceiling bites first: a removed recipe keeps only
  its name and its tombstone, so it stops riding every sync. The lift's id is worked out
  from the name (`liftedId`), not minted at random, so two phones normalising the same v17
  document agree on it and the merge collapses them instead of keeping both.
- **Cooking one** — **Cook it step by step** is the first thing under the head, above the
  ingredients rather than below them and the steps both — a parent who opened a recipe came
  to cook it, and the reading is what they do on the way. Because it is the obvious button
  coming back, stepping out to **The whole recipe** remembers where it was left (`cook.last`)
  and the button then says **Back to step 4**, with **Start it again** underneath. It is one
  step on the screen at a time with a progress bar, the amounts of whatever that step names underneath it (`stepIng` *claims*
  an ingredient's own name, then its last word, at a word boundary, rather than merely
  matching: words a step spends on one ingredient are gone, so the white pepper cannot
  read itself into a step that says red pepper. A head that is a kind of something
  (`HEAD_KIND`) answers to the word in front of it, so "fold in the feta" finds the feta
  cheese; and a word the step said as one ingredient's whole name puts every line of that
  thing back in play, so an ingredient divided over two lines shows both), each with a
  box to check off as it goes in. **What you need**, on a step, is what that step needs, open
  rather than folded — a list a parent has to ask for is a list they cook without, and the
  whole recipe is already one tap away above. An ingredient is one thing however many rows
  show it: `stepIng` carries the indices it drew from (`data-ti`, space-separated where two
  lines read alike), a row is done only when all of them are in, and a check re-reads every
  row for it from its own indices rather than rebuilding, so the sheet neither scrolls nor
  reads the step out again mid-check. The way on follows the amounts and sticks to the floor
  of the sheet on a step too tall for the screen, so it is never what falls off it. None of it is written to the document, because a
  half-made recipe is not something the other phone needs. **US** or **Metric** converts what can honestly be converted, both
  ways: a cup of a thing whose density we know is weighed, a pourable thing is given in
  milliliters, an oven set in Fahrenheit carries its Celsius, anything under about 15 g
  stays a spoonful, a cup of cherry tomatoes stays a cup, and a recipe written in grams
  reads back in cups. The + and − change how much it makes — lunches for the app's own
  mains, whatever the recipe counted in for anything else — and scale every amount,
  rounded to the eighths a measuring cup is marked in. Amounts are stored as the text a
  recipe writes (`parseIng` reads the number and the unit off the front), so a line the
  app cannot read is shown exactly as written rather than mangled. The US-or-metric
  choice is kept on the phone (`lunchsorted-units`), not in the household document.
  The recipe also reaches a parent where they need it: a **Recipe** tag on the Foods
  list, a button on the compartment sheet on Week, and named under the box on Pack.
- **Importing a recipe** — `Recipes → Import a recipe`, gated because it writes to the
  household; the idea bank and its two recipes stay free. Two ways in. The address of a recipe page goes to
  `POST /api/recipe`, which reads the schema.org JSON-LD the page already publishes for
  search engines, the microdata under that, and failing both the article itself — an
  "Ingredients" heading and the list under it, which is how a great many recipes are
  published, a shop's blog post among them — and returns the parts and nothing else —
  not the page, not its headers — so the function is no use as a proxy. It asks for a
  session, which is what keeps the privacy page's promise that signed out nothing you
  type leaves the phone, and gives the throttle an account to count rather than an
  address anyone can rotate. It opens only https, only a named host on the public web,
  reads every resolved address as bytes and refuses the private, loopback, link-local
  and multicast ones in every notation they can be written in, re-checks at each
  redirect, caps the body it reads and the time it takes, bounds the parser so a page
  cannot make reading it expensive, and answers every failure in the same words so it is
  not a map of someone else's network. A video has no recipe to read, so the second way
  is pasting the words under it: the same parser runs on the phone with no network,
  reading a title, `Serves 4`, `Prep 10 minutes`, ingredient lines and numbered steps out
  of a caption. What comes back is named and kept on the Recipes tab; putting it on a
  lunchbox's food list is offered afterwards rather than done, and only then are the
  compartment, aisle, shopping line and allergens guessed and shown for the parent to
  correct, because the school rules go by them.
- **Pack** — the next school day's box with ice-pack, sealed-container and no-protein
  flags, and one **Packed** check per box that fills every compartment at once (the packed
  rows stay per compartment underneath, so sync and the other phone are unchanged), and puts
  the cursor back on itself, or on the line a second box folds into, without scrolling under a
  thumb (Sheets and the cursor, below). The compartments there are not buttons: only Week
  changes a box, and only Week shows the swap
  arrows. **Kid's pick** lives here, behind the lunchbox's "They pick their box
  each day" switch (Household plan), for the next box not yet in the bag. Two ways, chosen
  under "How they pick" and both trading within the week already shopped for, so nothing
  is drawn and the shopping list never changes: **Each part** (the default) asks for each
  compartment in turn (main, side, fruit, sweet, and snack or drink if the box has them), this day's food against the same part of a later
  box, and choosing the other trades those two parts between the days; each choice is
  saved as it is made, so stopping early keeps it. **Whole box** shows this day's box
  against the next one, and choosing the other trades the whole days. A box with anything
  already in the bag is never offered or traded. What the kid chose locks against a shuffle
  and is marked `picker: 'kid'` with the adult who handed the phone over; the part or box
  the kid passed on loses its mark. A manual swap or shuffle clears the mark. Both ways are
  in for the beta testers to compare; one may go. **Either way, one box or the whole week**:
  Pack's button is the next box, for the night before, and Week's *Let them pick the week* hands
  the phone over once and walks the days — the next box, then the next, until no day has anything
  left to be held up against, which is how the last box ends up being simply what is left. Bars
  along the top count every box the run can still reach, filled as it goes; the dots still count
  the parts within one. On **Each part** a written-in compartment is skipped and the rest of the
  box is still offered; on **Whole box** that whole day is, because the box trades as one — so the
  button is offered only when `loadPickDay` says there is really a question to ask, rather than
  opening on a toast. A trade only
  ever reaches forward, so a box already settled is never traded back into, and each choice is
  saved as it is made, so stopping halfway keeps it. Week shows only that button; the per-day one
  is Pack's. In the iPhone app a "Remind us the night
  before" switch with a time (on by default at 6pm beside the kid's say, household settings)
  schedules a local notification only on evenings before one of that lunchbox's pack days
  that still has a box to pick. A food can carry a **photo** of the real thing, for the
  kid who cannot read yet: the thumbnail on the Foods tab opens the camera or the roll, the
  phone shrinks the picture to a 192-pixel square JPEG under 16 KB (`food.img`, a data URL,
  re-checked on every import and merge), and the kid's-pick screens and the Foods list show
  it in place of the emoji; tapping it again offers "Take another" or "Remove the photo".
  Every food has an emoji icon derived from its name, so
  custom foods get a picture too. Five bank foods were renamed in v25 (Goldfish crackers,
  Babybel cheese round, Jello cup, the two Sunbutter dishes); a household seeded before then
  keeps the old names, and `BANK_ALIAS` answers to them, so the idea bank shows them ticked,
  the shopping list knows what they are made of, none is treated as one of the parent's own,
  un-ticking the idea takes the old-named food off, and a seed never adds the new name beside
  the old. A household that packs the night before (Account →
  Lunchboxes → **When do you pack?**) sees tomorrow's box from 3pm.
- **Did they eat it?** — once the box is home on a pack day, or the morning after, the Pack view
  asks about that box: "All eaten" first, one tap at the top of the card, then ate it / some /
  came home / didn't get to it per compartment; "Skip: nothing counted" at the foot records
  nothing and stops asking. "Didn't get to it" is stored (`r: 'none'`) but teaches nothing: it is
  not a came-home, so two in a row put nothing on hold, and the summary says "didn't get to the
  pasta"; it is skipped over, not counted against, so came home, didn't get to it, came home is
  still twice in a row. On Week's gone line a box nobody got to reads "didn't get to it". Outcomes are stored against the food, so they survive re-plans. Each lunchbox says when
  its box comes home (Account → Lunchboxes → **When does the box come home?**, 3pm by default, half
  hours to 6:30pm; `settings.homeAt`): the question, the red dot on the Pack tab and the reminder
  follow that time, and never come before three, because the day itself still goes at 3pm
  (`dayGone`) — that rule is unchanged; a time from another build that is not one of the half
  hours is read as 3pm. Both settings sit under **What came home** on the lunchbox page. **Ask what came home** on the same page (`settings.review`,
  on by default) turns the question, the dot and the reminder off for that lunchbox. The newest
  box home is the only one Pack asks about (`reviewDay`): once today's box is home, yesterday's
  question steps aside rather than queueing behind it, so a quiet few days never become a run of
  cards (five across two lunchboxes, once). The boxes behind it from the last week (`earlierDays`)
  are one line, **Earlier boxes**: under the question with how many still want an answer while one does,
  else a bare line under Coming up, out of the morning's way; it
  opens a sheet listing them newest first, by lunchbox (from three lunchboxes, the tab's lunchbox
  alone), and each opens the gone day's own sheet, which carries the card's answers (`answerRows`:
  All eaten, the four a food, Skip) and **‹ Earlier boxes** as the way back. The same sheet opens
  from a gone day's line on Week, so a missed box is answered or changed from either, and only a box
  Pack could ask about takes an answer there. The line and the answers are the parent's with the
  plan: a caretaker and a household without the plan see no line and a read-only sheet. The box as
  packed is never changed. The dot on the Pack tab, the ring on a lunchbox tab and the reminder are
  the newest box's alone (`reviewOwed`, `kidState`): an earlier box owed is counted on the line, not
  nagged about. With two boxes
  home one card is open at a time; the other waits as one line ("Leo · Today's box came home. How
  did it go?") that opens on a tap. "Answer later" folds the card to that line ("Waiting for your
  answer.") and holds it, on this phone (`lunchsorted-later`, one held day per lunchbox), until it is answered,
  skipped or a week old; tapping the Pack tab again while an answer is owed brings every card back;
  "Erase everything" and Sign out clear the hold with the rest. The box answered today keeps its
  summary line and its Change; one answered on the sheet shows its answers pressed there; a household without the plan
  gets the card's "Not now" and no line waiting for an answer. The iPhone
  app can remind (Account → Lunchboxes → **Remind us when the box is home**, off until switched
  on): one a day per home time, so two boxes home at different times get one each, a week of
  them (ids 2000–2013). From 3pm
  today's box has gone: no re-draw, swap, kid's pick, shopping line or merge touches it. The draw
  leans toward foods that get eaten, and anything that came home twice running is put on hold for
  three weeks (`resting` in the code; **on hold** on every screen). Outgoing weeks are archived
  (`kid.past`) so Monday can still ask about Friday.
- **Safety** — anything pasted in or read from storage is rebuilt from a whitelist before it
  becomes state, so a bad import can never brick the app; a save the app can't read is kept
  under a dated backup key rather than overwritten; "Clear the plans" and, signed out, "Erase everything"
  are two-tap, deleting a food offers Undo, and the shopping checks survive a plan clear.
- **Sheets and the cursor** — every sheet is a dialog, so the cursor (keyboard and
  screen-reader focus) goes to the sheet's title as it opens and, as it closes, back to the
  control whose tap opened it, found again by what it carries once the screen behind has been
  redrawn (`openSheet`, `sheetGone`). A handler that places the cursor itself wins, and a sheet
  opened from inside another goes back to what opened the first. A sheet redrawn by a tap
  inside it puts the cursor back on what was tapped, or on the title if the redraw took that
  away, disabled it or left something waiting for a second tap. A tap counts only while its
  own handler runs, so a sheet that opens later (the emailed link, the return from signing in,
  a refused invite) goes back to whatever had the cursor when it opened; when nothing did, or
  the opener went with what the sheet changed, the cursor lands on the first heading in the
  view: the page's title on every tab but Pack, which has none, and there whatever card or box
  comes first (the morning question, when it is waiting above the box). The cursor is never
  handed to a button waiting for its second tap, nor to Delete once DELETE has been typed, and
  nothing behind the kid's-pick screen takes it; a sheet that arrives while the child has the
  phone gets it when the phone is handed back. A held Enter acts once, wherever it is pressed
  (a sign-in code is tried once, not once a repeat); only a text box (new lines) and the
  servings stepper (one more each repeat) take its repeats. The focus a sheet, a tick, Packed
  or a page's Done hands back goes through `focusQuietly`: for a parent on a thumb it neither
  scrolls nor wears a ring; for a parent using the keyboard since the last touch (Tab, or a key
  that moves or presses outside a text field) it is ringed and scrolled into view. A heading
  that takes the cursor wears no ring either way. Tab can still leave an open sheet, and
  Escape does not close one (Owed, below).
- **A parent may override a rule** for one compartment: pick a flagged food from the
  compartment sheet and it goes in, rule named, with Undo. The compartment carries a `!`, the day
  an *Against the rules* chip, and the rules sweep leaves it alone. The override is recorded
  against that exact food in that compartment (`day.over`), so a re-draw, another choice, the food
  deleted or the compartment switched off ends it; when the kid's pick trades a part or a box, it
  travels with its food.
- **Rules re-check the plan.** Changing any rule sweeps the week on screen: a food that now
  breaks a rule leaves its compartment — locked, kid-picked or not — and the compartment is
  drawn again, with a toast saying how many changed. Switching a compartment off clears it
  from the live week and the shopping list; past weeks keep it for history.
- **Anchoring.** A new plan goes into this week while at least two pack days (today included)
  are still ahead and only covers the days still to come; otherwise it goes into next week. An
  existing plan is re-drawn in place until its last day has gone by, and a shuffle never touches
  a day that has already gone: what was packed stays exactly as it was, for the review and the
  pack checks. Once every day of the plan has gone by (the weekend), Week shows the coming week
  in its place — empty, "No plan for this week yet", Plan the week — and the arrow the week
  after it, so Sunday is planning night and "Next ›" never means two Mondays out; a week that
  was planned two Mondays out waits its turn (`rollover` moves `kid.next` into `kid.week` only
  once its Monday is the one a fresh plan would start on, and archives the stale week
  meanwhile). On such a weekend Week draws no arrow until the coming week is planned, and Plan
  next week refuses a plan that has gone by ("Plan this week first"), so "next week" is one
  Monday on every tab; Pack's banner says what Shop says — "This week's boxes are done. Plan
  next week" — on Saturday and Sunday, and "from an earlier week" from Monday. Week's empty card
  is the one plan button under its title, not three. Shop's Plan next week settles the week per
  lunchbox. Changing the pack days follows
  into the weeks already planned, for the days still ahead: a day switched on is drawn into each
  planned week where it lands (`packDayChange`, each compartment as a single re-draw against
  that box), a day switched off leaves it, a day that has gone or is already in the bag stays as
  it was, and the toast names the week it means ("Wednesday added to next week", "Wednesday taken
  off next week — this week's box stays as packed", "Wednesday is on from next week"; the box's
  name first when there are two; nothing said of a plan that has gone by) with Undo, which puts
  the day and its locks, picks and write-ins back. A day the pack days no longer hold
  is dropped from a plan on every load and merge unless it has gone (`normKid`, and `packDays` in
  the merge for the days ahead), so a day switched off on one phone never comes back from the
  other phone's older copy; and an in-place re-plan keeps a gone day whose weekday is no longer
  a pack day, as packed. On the weekend every tab says the same thing of the old plan: "No plan
  for this week yet" (Pack still shows its last box under "Already packed", for the question). The shopping list likewise skips days already gone. The after-school review only asks about a
  day the plan already existed on, or that had something checked into the bag.
- **Lunchbox settings** — the gear beside the lunchbox name on Week, Pack, Shop and Foods:
  lunchboxes, name, pack days, per-lunchbox school rules (cold-only, no ice pack, short
  eating time, no chocolate or candy), allergen exclusions (including seeds & sesame), a
  free-text avoid list that matches whole words as typed, with an s, es or ies on the end ("ham"
  keeps ham out and lets graham crackers in; "pea" peas, not peaches; "cherry" cherries; "nuts"
  does not reach "peanut", so a parent who typed part of a word writes each one out — the v25
  note says so; `onAvoidList`), the kid's say. Optional **snack** and **drink** compartments per
  lunchbox: switching one on seeds a few foods and fills the current week, so the tin never
  grows an empty cell.
- **Account** — the sixth tab is a short list of rows, each opening its own page over the
  tab with a Done button that comes back to the row it left. **Account** (or **This phone**
  signed out): who this phone is signed in as, sign out, leave the household, backup and
  copy-out/paste-in transfer between phones, clear the plans, delete the account, and
  — only on a phone that has never signed in — erase everything. Sign out and Leave ask first,
  like every other control that clears the phone: the first tap arms the button and says what
  goes, the second does it, and Stay stands it down; a phone holding no household (a link opened
in another browser) has nothing to ask about and signs out on one.
  **Household**: the people, your name, and the two invites. **Subscription** (only where
  Stripe is configured, and never for a caretaker): the plan, what it costs while there is
  something to pay, the date it
  renews or ends, and how to stop it. **Lunchboxes**: the lunchbox settings, the same page
  the gear opens. **Contact support**: the help sheet, the same one the ? opens. Signed out
  the sign-in card stays on the tab itself, because that is the one thing that tab is for
  and a `?join=` link lands there; the Sign in buttons inside the Household and Subscription
  pages open that card (`go-signin`) rather than a page with no form on it. Why the sign-in was
  asked for is kept on the phone (`lunchsorted-after`: the plan sheet's reason — a lunchbox, an
  invite, a food, a recipe, a write-in, the pantry, the question, the kid's pick, the plan) and
  the parent lands back there whether they arrive by the emailed link or type the code
  (`resumeAfter`; the question and the kid's pick land on Pack, where they live, whichever page
  asked; a household still without the plan lands on that page with the plan sheet over it, and
  "keep" lands on the Subscription page with the sheet over it until the plan is paid). The open page is `UI.pane`, which never reaches the
  account document, so a tap is never read as a change; `paneOK()` is the single test for
  whether a pane may be on screen and the render asks it too, because a pane is opened by a
  link from an email and by the return from Stripe as well as by a tap.

## Data model

Built for more than one user from the start, though it runs today with no accounts:

```
account            one household — a server only ever has to filter by account id
├── members[]      the adults who use it; per-person actions record `by: memberId`
├── kids[]         lunchbox profiles, each with its OWN rules, foods, week, pack state
├── recipes[]      household-wide: the recipe library; a food points at one by id
├── align          household-wide: {on, updatedAt} — draw every lunchbox from the same foods
└── pantry{}       household-wide, keyed by normalized food name
```

The account carries `tz`, the IANA zone of the phone that made it (a joining phone never
moves it), so the server's emails say dates in the household's own day; a household from
before the zone was kept learns it from its next change, and one that never says is read
as the East Coast.

Every entity (account, member, lunchbox, food, week) carries `id`/`createdAt`/`updatedAt`;
event rows (packed checks, pantry checks, eat answers, kid picks) carry `at`/`by`. Deletion is a
`deletedAt` tombstone (kept for ninety days; `prune()` also drops packed checks from before the
current week and eat answers older than a year, so the document stays bounded),
so a future sync can merge and propagate removals. **All persistence goes through the
`Store` object** — two async methods over `localStorage`. Replacing those two bodies with
`fetch('/api/account')` is the entire backend seam. Schema migrations are keyed by the
version they upgrade *from* (`MIGRATIONS[1]` carries the original single-profile save
forward).

## Before this goes live

- [x] Contact address on the privacy page: hello@lunchsorted.app.
- [x] Domain: lunchsorted.app (the og:image and canonical URLs point at it).
- [x] Import the repo into Netlify, attach the domain; `dev` as a branch deploy, previews on.
- [x] Neon project with `production` and `staging` branches; `NETLIFY_DATABASE_URL` and
      `STAGING_DATABASE_URL` scoped to their contexts.
- [x] Resend: `mail.lunchsorted.app` verified, `RESEND_API_KEY` and `MAIL_FROM` set. (Production's
      key also needs the Builds scope before `main` takes the Resend key check: see Owed.)
- [x] Stripe: product and two prices (yearly, marked `founding = yes`, and monthly) in test and live mode; the old forever price is best left out of the variables (Billing, below); a webhook endpoint per mode,
      keys, secrets and price ids scoped per context (Billing, below).
- [ ] Confirm HTTPS covers `www.lunchsorted.app` as well as the apex.
- [x] On the staging URL, `curl -sI https://<staging>/api/billing` must show one
      `cache-control: public, max-age=…` line; if Netlify's `/api/*` header rule reaches
      function responses instead, every app open becomes a function call (remove that rule).
      It shows the function's own, on staging and in production (2026-09-30).
- [x] The waitlist form is gone (2026-10-23, with the launch): the home page and the full beta
      page send a parent to the App Store instead. The feedback form's notifications reach
      forms@lunchsorted.app (seen 2026-09-19 to 21).
- [x] The four marketing screenshots and the new Recipes one are reshot against v20:
      six tabs in the Pack/Week/Foods/Shop/Recipes/Account order, the "Making it?" row,
      and `public/img/screen-recipes.png|webp` as a fifth figure on the site (`.shots` is
      five columns now). `scripts/shots.mjs` stages what it needs — only two dishes carry
      a recipe and neither is a starter, so it adds the Mediterranean quinoa salad and
      swaps it into Monday's main compartment, and it seeds one recipe of the household's
      own for the Recipes shot, or the tab photographs as an Import button over two rows.
      Where fonts.gstatic.com is unreachable, `LS_FONT_CACHE=<dir>` serves the brand faces
      from a cache (`fonts.css`, the woff2 files and a `map.txt` of "<url> <file>" lines)
      rather than letting the shot come out in the fallback face.
- [x] Reshot on 2026-09-30 (Phase A's screens, pinned to Monday September 14, and 01-week with
      the kid's say on, so it shows Let Emma pick the week); upload at the next editable version.
      `node scripts/store-shots.mjs` serves `public/` itself and runs `scripts/store-compose.py`
      (which needs Pillow); `node scripts/og.mjs` draws `public/img/og.png`. There are eight
      shots now — recipes and cook at 05/06, rules and foods moved to 07/08 — and
      `store/listing.md` lists all eight. A version already In Review cannot have its
      screenshots swapped without pulling the submission back, so upload at the next
      editable moment.
- [ ] Run `npm run csp` after any change to `public/app/index.html` (the test suite refuses
      a stale hash), and bump `VERSION` in `public/app/sw.js` when icons, the manifest or the
      fonts change. The shell itself refreshes one launch behind a deploy without a bump.

## Environments

| Context | Branch | Where it lands |
| --- | --- | --- |
| Production | `main` | the live site |
| Staging | `dev` | `dev--<site>.netlify.app` |
| Preview | any pull request | a throwaway URL per PR |

Work on `dev`, look at the staging URL on a real phone, then open a PR into `main`.
Netlify marks staging and preview deploys `noindex`, so they never compete with the
live marketing page in search results.

`netlify.toml` carries a per-context environment block that sets `SITE_ENV` for the build;
Netlify does not pass toml variables to functions, so `SITE_ENV` is also set in the Netlify
UI per context (`production`, `staging`, `preview`), and the code falls back to Netlify's
`CONTEXT` variable if it is missing. The keys themselves live in the Netlify UI, scoped by
deploy context. That is the seam that
matters: production reads its own database and its live Stripe key, and neither can reach
a branch deploy or a pull request preview. The build refuses a Stripe key scoped to the
wrong context, and a Stripe or Resend key or a database address pasted with anything more
than itself, as long as the variable has the Builds scope: a build cannot check a variable it
cannot see, and it names the keys it could. A production build (Netlify's own `CONTEXT`, which a
local run does not have, whatever `SITE_ENV` says) also refuses to go out without a Resend key it
can see, absent or not scoped to Builds, as it cannot tell which: a deploy without one could
send no sign-in link.

**Netlify setup, once:** Site configuration → Build & deploy → Branches and deploy
contexts → add `dev` as a branch deploy, and leave Deploy Previews on.

## Tests

```
npm install
npx playwright install chromium
npm test
```

Every browser the suite opens has its clock pinned to the most recent Tuesday, so the week it
plans is the same week whatever day it runs on (a Thursday used to leave the kid's pick with
nothing to offer). `SMOKE_TODAY=2026-09-14 npm test` pins another day.

`tests/smoke.mjs` starts its own static server and drives a real browser: first-run
onboarding, the week draw and the compact tin, packing, where the cursor is left around a
sheet and after Packed, the kid's pick, what came home
and holds, the school rules re-checking a live plan, compartments switching on and off,
anchoring, the shopping list, recipes (the two the app ships, an ingredient claimed by the step
that means it, cook mode, the measures and the scaling,
reading a page's markup, the page reader refusing anything but the public web, a pasted caption,
and a hostile recipe rendered as words), a second lunchbox with its own rules, export/import (including
refusing junk, hostile ids and a save it cannot read), the v1 → v2 migration, pruning, the
generated CSP, the service worker, an offline launch, the landing page, accounts and sync
(below), and billing: the key guard, webhook signatures, a checkout, every webhook event the
code handles including a redelivery after a failure and one arriving out of order, the
gates, the plan line, cancellation, forever, a refund, who may manage billing, a deleted
account stopping its subscription, the onboarding email step, the welcome email, the daily
reminder job and its stop link, the pricing section on the landing page, and the iPhone
app's paths: `/back.html` (left over from when the app opened Stripe) under its own policy,
and a phone that identifies as the app leading with the code and never being told to add
itself to the Home Screen. The browser never downloads fonts, so a run takes about two minutes. No test framework — one file, one dependency. CI runs it on every push to `main` or `dev` and on every pull request.

Checks that must pass before launch but shouldn't block day-to-day work print as
`WARN` rather than failing — the placeholder privacy address is currently one.

## The name

The product is **Lunch Sorted**. It was briefly Five Boxes and, before that, Lunchbox Tin,
which the repository and directory are still named after; rename the GitHub repo whenever
convenient — Netlify follows the rename. Stored data under either earlier key is read and
carried forward automatically, exports from either name still import, and the tin stays as
the visual identity.

## Roadmap

1. **Now** — hosted, installable, free. Measure whether strangers return in week two.
2. **Built, not yet switched on** — accounts and sync (below). Needs a database and a
   mail sender in the Netlify environment.
3. **Built, behind the same switch** — Stripe Checkout on the web (below). Needs the four
   `STRIPE_*` variables per context and a webhook endpoint registered in Stripe.
4. **Built** — the Capacitor iOS shell (`ios/`, `ios/README.md`) for the US storefront: it
   loads the web app and sells the plan through the App Store (in-app purchase; Stripe is the web's alone),
   builds on CI without a Mac, with the night-before kid's-pick reminder (6pm by default), and
   `testflight.yml` archives, signs and uploads it from an App Store Connect key. Live on the App Store since
   2026-10-21 (1.0, build 8; 1.1 is on `dev`). Still on the list: the share sheet and a Home Screen widget.

- **Help** — the ? at the top of every tab opens a sheet: the short answers, "Ask a
  question" (the feedback email with the build and phone filled in — and, in the iPhone app, the
  App Store's own reason for the last purchase it refused, which is never shown on screen) and
  "More answers", which
  is `public/help.html`, the longer FAQ on the site (linked from the site footer). Opened from
  **Contact support** on the Account tab the two mail buttons come first, above the answers;
  from the ? the answers come first. The sheet and the page say the same things in the same
  words, and the page carries no price.
- **For search engines and assistants** — the home page carries Organization and WebApplication
  JSON-LD (its plan prices rewritten from Stripe by `price.js`, like the prices on the page); `help.html` carries a
  FAQPage whose answers are the page's own paragraphs word for word, with no price, and the smoke
  suite fails if the two drift apart: edit the page, then `node scripts/faq.mjs` rewrites the block
  from the page (`--check` only reports). `public/llms.txt`
  is the one-page summary for assistants; `public/404.html` is the page for any path not there.
  `public/ideas/` holds the search-landing pages (an index, `ideas.css`, one page per week), linked from
  the footers, the home page's school-rules card and `llms.txt`. Each week's page carries an Article
  block with its own h1 and description, which the smoke suite compares; a change to the page's words
  moves its `dateModified` and its `sitemap.xml` date in the same commit. `netlify.toml` sends the extensionless
  addresses Pretty URLs once served (`/help`, `/feedback`, `/privacy`, `/terms`, the two ideas pages) to
  the `.html` pages with a forced 301, because Netlify would otherwise serve `/help` itself without redirecting.

### Migrations are frozen once applied

Netlify checks every applied migration file against what it ran, byte for byte, and a
deploy that changes one fails ("has been modified after being applied"): comments included.
A change to the schema, or to a comment, is a new numbered file.

### Beta testers

Feedback lands in one place: `public/feedback.html` is a Netlify form (email, what they were
doing, what happened, would they keep it) that posts to `/thanks.html`; submissions are under
Forms in the Netlify dashboard, which can email each one. The help sheet's "Send feedback"
and the site footer point at it. `cron-tester.js` sends every beta household three short
emails in its first week (days 1, 3, 6 after it switched on; `notices` kinds `tester_1/3/6`),
each in Liz's voice with one feature, the steps, a screenshot (`public/img/mail-day*.png`, made by
`scripts/mail-shots.mjs`; rerun it when those screens change) and the form; the last one lists
`PLANNED` (mail.js) and asks what they would add. The form asks the same: an ideas box and the
planned list as check boxes. "No more of these" is honored.


`/beta` (netlify/functions/beta.js; `/tester` is the short link with a source tag for GA4) is the page to hand out: it shows the spots left and one
button into the app with the code from `BETA_CODE` (Netlify env, per context). The app keeps the
code on the phone until a parent is signed in, then `POST /api/billing/beta` switches the
household to forever for good, refused once `BETA_CAP` (default 25; 0 closes it) households
carry `source = 'code'`. The claim asks Stripe about a subscription still on the row, since the
row can be behind: a first charge that failed when the three weeks ended leaves the row reading
ended while Stripe goes on retrying the card, and a retry that went through afterwards would
bill the forever every year. One Stripe says is paid for, or a renewal it is retrying, is
refused as a paying household is; one that has ended, or that Stripe has no record of (taken on
trust), is left; anything else is cancelled first. If Stripe cannot be reached, cannot be
asked from that context (no key, or one the build refuses), does not say what state the
subscription is in, or will not cancel it, the claim waits (503) and the app offers another
go. The forever is written only while the row still carries the subscription the claim read,
so a checkout that lands meanwhile wins, and one the claim overtakes is cancelled and refunded
(Billing, the webhook). A household that already holds the plan, forever or through the App
Store, is told so as before; a Stripe subscription still on its row (one a sandbox purchase left,
or that Stripe would not cancel, or did not answer about in time, when the purchase came) is
cancelled first, Stripe asked about it as the App Store purchase asks (Billing, the App Store),
the answer waiting on Stripe as it does for the claim's own cancel, and the log says CANCEL BY HAND
if Stripe will not. One Stripe says is paid for, or will not say, is left running instead, the
log saying CHECK BY HAND: the App Store plan beside it may be a sandbox one, which cost nothing
(its own next event may still cancel it, as the webhook does beside any plan the App Store holds).
Whoever claims is not made the payer, whose card the portal shows. A household that checks out
with a 100%-off Stripe code (TESTER) is written the same way and kept so through later Stripe
events, a refund of an earlier charge among them; `/admin` lists them under
"Beta testers", a row a person rather than a row a household, beside the "Standard users"
roster of everyone else.

### Releasing an app change

Bump `APP_BUILD` in `public/app/index.html` and `VERSION` in `public/app/sw.js` together, and
write that build's `WHATS_NEW` line beside them: one sentence a parent sees once, on the first
open after the update (a phone new to the app is never shown it). The sentence sits in a banner
whose one button, Show me, opens the walk-through of `WHATS_NEW.steps`; coming out of that by
Got it at its foot or Done at its head retires the note for that build. A tap on the backdrop
only puts the sheet away, so a mis-tap during the slide-in does not spend a note that is only
ever shown once. Nothing else spends it either: a message that arrives while the note is up (the
beta switching on, an invite that has lapsed) takes the banner, its OK clears that message alone,
and the note comes straight back. On Account, where the beta link lands and the sign-in is, the
beta's own banners (Sign in and the beta switches on, Switching the beta on, Could not switch the
beta on with Try again) hold the note back the same way while a code waits; on every other tab
the note keeps its place, so a tester who never signs in still hears it. While a beta code waits,
the sign-in card under that banner offers no plan to keep or get, and a price sheet still up when
the claim lands paid is put away: there is nothing left to sell. Whether an open owes the note is settled once, at boot, so an OK
never brings it to a phone that has started over since (Erase everything, sign-out, deleting the
account, a save that could not be shown), nor back once it has been read. Starting over also takes
the note off the banner, and a household set up afterwards is marked as having seen it, as a phone
new to the app is at boot. `npm run csp`
refuses a build whose note names an older build, so the note cannot be forgotten; set the
text to `''` for a release with nothing to say.

A release that only fixes something or moves a screen carries the last note forward rather than
spending the banner on itself: re-tag `WHATS_NEW.build` to the new build and list in
`seenAs:['<build>', …]` every shipped build the note was already shown as. `whatsNew()` returns
early when the phone's `seen` is in that list, so a phone that already read the walk-through is
left alone — the banner is retired by *reading* it, not by an OK, so a repeat would sit over the
box every morning until a parent re-read Monday's news — while a phone that skipped those builds
still hears it. `seenAs` is the field that is easy to leave behind, and a stale one silently
silences every later note for the phones stuck on those builds, so `npm run csp` refuses one that
is not one list of single-quoted builds, is empty, has an empty entry, names `APP_BUILD`, sits
beside `text:''`, or whose newest build is not the one just before `APP_BUILD`: a note carried
again adds the build it last went out on, and a list left beside a new note is caught. Drop the
field the next time a note is actually written.

`seenAs` is a list because a note can be carried more than one hop: v27 carried the note written
for v25, which v25 and v26 both showed, so it named both, and v28 carries it again with v27 added. With one build named, every phone that
read the note on the other would be shown it again.

That hazard is only real once the intervening build has actually shipped. **An unshipped tag is
free to amend**: while `dev` sits above the tag production is serving, more work on it is more
work on the same unreleased build, and it does not bump. A *shipped* build is the opposite —
bump it, always, or the cache-first service worker keeps serving the old shell. A phone left
open when a new build's worker takes control (skipWaiting + claim) reloads itself the first
moment nothing is in hand — no sheet open, nothing being typed, the kid's screen closed, no
Account page open, nothing armed for a second tap, no code being waited for, no Undo on screen
(`body.inhand`, set by every render), no toast up, and no touch, key or scroll for fifteen
seconds; the reload keeps the tab, the page and the scroll position (`sessionStorage`
`lunchsorted-reload`) and says "Updated" — so the window in which one build runs against
another's shell is minutes, not a day
(the `controllerchange` listener in the third script block; the very first worker is not a new
build, an Undo still on screen counts as in hand, and a save still in its 120ms wait is written
on `pagehide` before the page goes). Do not read the
first rule as license to skip the second. Nothing enforces either: `npm run csp` compares
`APP_BUILD`, `VERSION` and `WHATS_NEW.build` to each other, and cannot tell that the app changed
and the tag did not.

### When the day-one work moves to main

It moved on 2026-09-30. Pull request #16 (the six milestones, the error reports, **The funnel**
and **Broken screens** on `/admin`, `HANDBOOK.md`) had waited on `dev` since 2026-09-22, and went
to `main` as v25 in one deploy with Phase A of the UX plan, the trial extension and pull request
#36 (the iPad payment sheet), after App Review rejected 1.0 (6). It changed what the app collects,
so App Store Connect has to follow in the same sitting:

- [x] **App Privacy in App Store Connect** (Liz; entered, and the label reads as below, checked 2026-10-23). Diagnostics → Crash Data: Yes, not linked, not
      tracking, App Functionality. Usage Data → Product Interaction: Yes, linked, not tracking,
      Analytics. The answers and the notes behind them are in `store/listing.md` under App
      Privacy; the label then reads "Data Linked to You: Contact Info, User Content,
      Identifiers, Purchases, Usage Data" and "Data Not Linked to You: Diagnostics". `main`
      carries this work since 2026-09-30 (v25): enter both before 1.0 (7) is submitted, or at
      once if it already has been.
- [ ] **The description** (Liz), at the next version that can be edited: paste the whole block
      from `store/listing.md` (Description). "Nothing leaves your phone until you choose to sign
      in" became "your lunches never leave your phone until you choose to sign in", and three
      other lines have changed since it was first entered. The privacy page already says it.
- [ ] **The screenshots and the review notes** (Liz), in the same sitting: the eight in
      `store/screenshots/` and `store/iap-review.png` on both subscriptions, all reshot on
      2026-09-30, and the Notes block from `store/listing.md` pasted again, because the notes
      entered for 1.0 (6) describe v24's controls ("shuffle the week", "the gear").
- [x] **The build.** `main` went from v24 (no note) to v25 on 2026-09-30: Phase A with its own
      note, and PR #36, which had tagged v25 on its branch with no note and was never served on
      its own. No phone had read a v25 note, so v25 carries no `seenAs`. The next build that
      changes the app is v26: the sheet focus fixes, which carry v25's note forward with
      `seenAs:'lunchsorted-v25'`. That was the one hop a single-build `seenAs` allowed, and the
      plan was for the build after v26 to write a note of its own or say nothing, and drop `seenAs`. v27 carries it once more even so:
      Subscription, its caption on the Account tab and the delete warning stop calling the
      beta's free forever a purchase, and the beta link stops telling a household that bought
      forever that it is free, a fix, and a phone that skipped v25 and v26 still has to hear
      about the avoid list. `seenAs` became a list for it and names both v25 and v26, so a
      phone that read the note on either, or was set up on either, is not shown it again.
      v28 (Restore and Apple's notifications, #53, and the App Store purchase cancelling a
      Stripe subscription, #56) is a fix too: it carries the same note, and `seenAs` gains v27.
- [x] **Migrations `0009_milestones_errors` and `0010_trial_extra_days`** applied themselves on
      the `main` deploy (the build command runs `scripts/migrate.mjs`): 0009 backfills
      `signed_up` exactly and `paid` approximately, and was applied on the staging branch as
      `0006_milestones_errors`; under its new number it ran there once more and changed nothing,
      since every statement in it is `IF NOT EXISTS` or `ON CONFLICT DO NOTHING`.
- [x] **Migration `0011_code_tries`** applied itself on v27's `main` deploy (2026-10-01 02:07
      UTC): it added `magic_links.code_tries` (metadata only, no rewrite) and deleted the
      throttle rows whose keys still held an email address.
- [ ] **Migration `0012_apple_events_applying`** applies itself on v28's `main` deploy, the only
      one that deploy runs: a nullable `apple_events.applying_since`, where NULL reads as applied,
      so v27's functions keep working while the build runs.
- [ ] **After the deploy**: `curl -s -o /dev/null -w '%{http_code}' -X POST -H 'Origin: https://example.com' https://lunchsorted.app/api/errors`
      answers 403 (a post from another site is refused, and writes nothing; before the function
      existed the same request answered 404, as a GET still does), the privacy page's "Last
      updated" names the day of the deploy, and `/admin` shows The funnel and Broken screens
      (Liz's to look at: it needs her sign-in). The Ops routine checks the site and the error
      table from the next weekday morning.

Two calls Liz made on 2026-09-22, so nobody reopens them: error reports go out signed out too
(CLAUDE.md names the exception), and the six milestones are declared Usage Data, Analytics.

### Owed (said we would, not done yet)

Promised or needed since the App Store work (PR #19, September 2026). Each line says whose it
is: **Liz** for a dashboard, a form or a decision, **code** for a change here. Strike a line
out by deleting it in the commit that does it.

**Stripe, Netlify and the stores**
- **Liz: Netlify's `dev-server` context** (Preview Server & Agent Runners) still points
  `STRIPE_PRICE_YEAR`/`_MONTH` at the old test prices, now archived, so a checkout there fails,
  and **Branch deploys** (staging) still has the old yearly one ($29 a year on staging's
  `/api/billing`, with no founding mark). Set them to the new test prices, as Deploy Previews
  and local `dev` have them; the new yearly, $19.99, carries the mark.
- **Liz: Apple's Small Business Program** answer comes by email. The 15% rate starts from
  approval, not before.
- **Liz: the database addresses, each the connection string alone.** Since the address check
  (`databaseUrl()` in `netlify/lib/db.js`), `NETLIFY_DATABASE_URL` in production and
  `STAGING_DATABASE_URL` everywhere else must be `postgresql://…` as Neon's Connect dialog gives
  it, never its `DATABASE_URL=` line or its `psql` command, and without quotes; anything more
  refuses the deploy (`deploy refused: STAGING_DATABASE_URL must be …`), and the last good one
  stays live. Nobody has read any of the values, so each context's next deploy is the first time
  the check meets its value: the check's deploy preview, then dev's, then main's. Past the check
  a deploy can still fail, as `migrate failed:` in the database's words or ours: an address the
  driver cannot read, no answer, or a refusal such as a wrong password. Staging is a Neon branch
  of production, and a branch starts with its parent's passwords, so staging's may still be
  production's. Resetting it on the staging branch alone (Neon Console, the staging branch,
  Roles, Reset password) makes a staging address worth nothing against production. Then paste
  the new string alone into every context's `STAGING_DATABASE_URL` (Branch deploys and Deploy
  Previews at least) and retry dev's last deploy: until a value is replaced, each build that reads
  it fails as `migrate failed:` with the database's reason, a wrong password, and a deploy already
  live with the old string cannot reach the database until it is rebuilt. This item comes out once
  main's first deploy with the check has gone through (`migrate:` lines in its build log).
- **Liz: `STRIPE_SECRET_KEY`, one value per context, each the secret key alone.** Production
  takes the live secret key, with the Builds scope as well as Functions: the standard
  `sk_live_…` (a restricted `rk_live_…` passes the build but fails at the first call it has no
  permission for), never the publishable `pk_live_…`. Every other context takes the test secret
  key (`sk_test_…` or `rk_test_…`). Anything else refuses the deploy, and the last good one stays
  live with the key it was built with. So if the live key is rolled, the old one stays valid
  until a production deploy has succeeded with the new value, or live billing stops. Clearing
  the variable is no way out: with no key the deploy goes out with billing off, every gate
  lifted and nothing for sale on the web or in the iPhone app. This item comes out only after a
  production deploy that uses the new value has gone through, which its build log shows with
  `migrate:` lines where a refusal says `deploy refused:`.
- **Liz: `RESEND_API_KEY`, the key alone in every context, before `main` takes the Resend key
  check.** Each value is `re_` then letters, digits and underscores, with nothing pasted around
  it, and the variable needs the Builds scope as well as Functions. In Production that is now
  enforced: a production build that cannot see the key, whether it is absent or scoped to
  Functions alone (the build cannot tell which, though only an absent key stops the mail),
  refuses the deploy (`deploy refused: RESEND_API_KEY is absent from this production build, or
  not scoped to Builds`), and the live one stays up. Only main's own deploy runs that check, as
  no preview or dev deploy is a production build, so confirm it in the Netlify UI first: the
  variable has a value in the Production context, and Builds is among its scopes. Elsewhere the
  build never sees an unscoped key and the check does nothing. A build that goes through names
  the keys it could see (`migrate: keys the build can see, each the key alone: …`), so a key
  missing from that line has no Builds scope. With the scope, anything more refuses the deploy,
  even a space or a line break after the key, which sends mail today; the last good deploy stays
  live with the key it was built with, and keeps sending. Nobody could read the keys, so for
  their shape each context's next deploy is the first time the pattern meets its key: this
  check's deploy preview, then dev's, then main's. Resend never shows a key twice, so a refused
  key means a new one with the old one's permission, and the old one deleted only after a deploy
  with the new value has gone through (`migrate:` lines in its build log, where a refusal says
  `deploy refused:`); if a new key is refused too, the pattern in `resendKey()` is what to fix.
  Production's key belongs to Production alone: a deploy preview runs any branch's code.
- **After App Review answers:** done 2026-10-23. The app went live on 2026-10-21
  (https://apps.apple.com/us/app/lunch-sorted/id6810858256); `public/llms.txt`, the home page, the
  help page and the ideas pages carry the store link instead of the waitlist.
- **Liz, after App Review approves:** clear `REVIEW_EMAIL` and `REVIEW_CODE`
  (`store/listing.md`, After approval).
- **Every price rise, both stores together:** a new Stripe price with no `founding` metadata,
  pointed at by `STRIPE_PRICE_YEAR`/`_MONTH`; in App Store Connect, schedule the change with
  **keep the current price for existing subscribers**, always, because the terms promise it;
  then `node scripts/iap-shot.mjs <yearly> <monthly>` for a new review screenshot, and the
  prices typed in `public/index.html` (the pricing card and the JSON-LD above `</head>`), which
  show only when `price.js` cannot reach Stripe. The plan
  so far: $19.99 for the first 100 paying households, $29.99 for the next 400, then $39.99
  from 500. Nothing counts to 100 by itself; watch `/admin`.

**Decisions waiting**
- **Liz: the beta link** still gives the first `BETA_CAP` households the plan free forever.
  Keep it as the testers' thanks, or close it (`BETA_CAP=0`) now that forever is off sale.
- **Liz: Manage billing on a forever nobody paid for.** The UX review wanted it gone from the
  beta's Subscription page. It stayed while a beta claim could leave a subscription charging; a
  claim now cancels the one on the row, and a checkout paid onto a forever is cancelled and
  refunded. What it still reaches there: the invoices of anything bought before; the open
  invoice a failed first charge leaves, which Stripe stops collecting when the subscription is
  cancelled but does not void; and a subscription the webhook could not cancel, CANCEL BY HAND
  in the log: a checkout paid onto the forever, once Stripe stops delivering its event (about
  three days on), or one an earlier checkout replaced, which is tried once. While a forever is
  held, each is cancelled on its own next event, as is one a claim left before claims cancelled
  them. Taking it away
  is an app change with a build of its own: the portal button in
  `panePlan()` (`!foreverGiven()`), the comment beside it, and the smoke check "and
  Subscription quotes it no price".
- **Liz: the new terms and privacy wording** (September 2026) went live with v25 on
  2026-09-30, unannounced: whether the beta households should be told. The terms' own date
  moved to that day too, for one renamed feature ("the question about what came home") and a
  Help link, because the page says its date moves when it changes; nothing material did.

**Code**
- **The numbers page after a price rise.** `api-admin.js` counts monthly against yearly by the
  current price id, so a founding monthly household reads as yearly once `STRIPE_PRICE_MONTH`
  moves on, and a plan bought inside the three weeks (Stripe `trialing`) counts as paying
  before anything is charged. Classify by the price's interval, and show "subscribed, first
  charge DATE" apart.
- **Two App Store cases to try in the sandbox.** A refund of an older renewal, or the old
  transaction left behind by an upgrade within the group, carries a `revocationDate`, and
  `stateOf()` ends the whole plan for it, even when the current period is paid. And `iapLink`
  finishes a transaction the server answered 400, so a genuine purchase the server failed to
  verify is not offered again at the next launch (Restore still finds it).
- **The iPhone's first charge inside the three weeks.** The web charges when they end; the App
  Store charges the day of buying. The closest Apple allows is a promotional offer, signed by
  the server, for the free period that fits, rounded down to Apple's lengths (3 days, 1 week,
  2 weeks). It needs an In-App Purchase key from App Store Connect, a signing endpoint, the
  plugin passing the offer to `purchase`, a new build and review.
- **Take the web checkout out of the shell** with the native change after 1.0 (7) (PR #36, the
  iPad fix, was one and touched nothing else): `@capacitor/app-launcher`,
  `public/back.html` and its CSP block, the `appStateChange` listener, the `client: 'ios'`
  return-URL branches in `api-billing.js` (the portal's back.html return and the log tag), and
  the back.html checks in `tests/smoke.mjs`. Keep the 403 that refuses a checkout asked for by
  the iPhone app, and its check: an older build may still ask.
- **Tests for what the sheet says about charging later.** Nothing checks the web sheet's
  "Nothing is charged until DATE" or the pane's "First charged" and "Cancel before DATE";
  the server's `chargeLater` is checked, the copy is not.
- **Escape, and a sheet that keeps the cursor inside it.** A sheet takes the cursor but does not
  hold it: Tab walks out of an open sheet into the page behind, Escape does nothing, and the page
  behind the kid's-pick screen can be reached the same way. Escape should do what Done does, and
  `inert` go on the page while a sheet or the kid's screen is up: B10 in the UX plan, with the
  First week and planning deploy.
- **Known edges, watched, not fixed:** a purchase made on a phone whose state is stale, after
  the household has started paying on the web, is refused and the parent told to ask Apple
  for a refund; a subscription restarted from iPhone Settings while the web is billing; a
  billing retry that Apple succeeds after its grace period; a second parent tapping Manage in
  the App Store on an Apple Account that did not pay.

**Blue Hour Ventures LLC** (Maryland, single-member; approved and EIN issued October 2026).
Lunch Sorted is made by the LLC under its own name: no trade name (Liz, 2026-10-22), and
"Lila Bloom Enterprises" is retired. The LLC's own site, bluehourventuresllc.com, lives in its
own private repository, `lkronz-lbk/bluehourventuresllc`.
- **Done in code:** the terms' operator line, the footer of the site and the ideas pages, the
  home page's JSON-LD, `public/llms.txt`, the email sign-off, the copyright line in
  `store/listing.md` (pasted into App Store Connect at the next version).
- **Liz:** a business bank account in the LLC's name; the D-U-N-S number through Apple's free
  lookup, then ask Apple Developer Support to convert the individual membership to an
  organization (no update in review meanwhile), accept the agreements again and update the bank
  and tax forms (a single-member LLC is disregarded for tax by default: W-9 in her name with the
  LLC's on line 2). Stripe: business type Company, the LLC's name and EIN, the new bank. Assign
  the app, code, domain and brand to the LLC in writing. Move service accounts (domain, Netlify,
  Neon, email) as they renew.

**Other storefronts, when wanted:** Canada, Australia and New Zealand first (English; check the
privacy page against their laws). The EU and UK after the LLC exists: the EU trader
declaration publishes the seller's name, address, phone and email, and the privacy page would
need GDPR's terms. The in-app purchases need nothing more.

### Backlog (ideas to revisit, not scheduled)

**Held while `main` was frozen for App Review.** These findings from the v24 reviews were
left unfixed because each one changes what a screen looks like, and the review was running
against the build as it stood. `main` moved on 2026-09-30 (v25), so they are free to take — the
one on the sign-in screen once 1.0 (7) is answered, since that is where the reviewer lands.

- **`06-cook.png` does not fill its canvas.** `CROP_BOT = {'cook': 840}` in
  `scripts/store-compose.py` ends the phone frame ~500px above the bottom edge where every other
  shot bleeds off it, so the sixth image in the gallery is a stubby phone. At most ~229 raw px can
  come off and still bleed; what is below is the dimmed Recipes screen, which 05 already shows and
  which reads fine. While reshooting: 05 and 06 are both *Bean & avocado wrap*, so two adjacent
  store images show one recipe; the cook capture lands on "Stir **that** into the beans", a
  dangling back-reference as the only sentence in the picture; and 05's caption leads with "Two
  kid-tested ones come free" over an image showing one.

- **The code field is focused for the wrong parent.** `if(!UI.obEmail){ … code.focus(); }` gives
  the keyboard to the Account-tab parent and withholds it from the first-run one — who is the one
  bouncing to Mail and back with a code in their head. And *Wrong address? Try another* blanks
  `Account.linkSent` while `UI.obDraft` was already cleared on send, so the email field comes back
  empty and a one-character typo is retyped in full.

- **"Welcome back" greets a parent who has never been here.** `viewObEmail()` keys
  `back` off `!S.onboardedAt`, which is true for a brand-new phone too, so tapping
  *Already signed up? Sign in* on first run answers "Welcome back. Where should we send the
  sign-in link?" with an escape labelled "Not now — set up from scratch". `Store.hadAccount()`
  already exists and is the right test. Left alone because it is exactly the screen an App
  Review tester lands on, following the instruction in `store/listing.md`.

- **320x568 still scrolls.** The first-run questions fit with no scrolling at 375x812,
  375x667, 390x844 and 430x932, with real safe-area insets, in both themes. On an SE 1st gen
  they overflow by ~140px and the breadth chips take two rows. It degrades properly — the
  column top-aligns, nothing is out of reach — but the claim is not true there, and the iPhone
  shell's deployment target is iOS 15.0, which that phone can run.

- **The boot toasts spend part of their life behind the splash.** `.toast` is z-index 40 and
  `.splash` is 70, and "Signed in", "Thank you — switching on the Household plan…" and "No
  charge was made" all fire during boot. At a 400ms hold a 2s toast loses about a fifth of
  itself rather than most of it, which is why this is not urgent; the fix is to defer those
  four to `dropSplash()` rather than to raise the toast over a cover it is meant to be under.

- **A launch history, not one note.** `WHATS_NEW` holds a single release, and `whatsNew()`
  fires only when `seen !== APP_BUILD` and `seen` is not in `WHATS_NEW.seenAs` (see the note field
  below), so the only thing a phone can ever be shown is the newest build's note. A parent who was last in on v20 and opens on v22 hears about v22 and
  never learns v21 happened at all — at a three-day cadence that is most of the recent work.
  Make it `RELEASES`, newest first, with `WHATS_NEW = RELEASES[0]` so the banner and the
  walkthrough are unchanged; have `whatsNew()` count how many releases are newer than `seen`
  so a parent who missed two is told so; give the What's new sheet an *Earlier updates* foot,
  one row per release by title and date, tapping into that release's steps; and put a
  permanent *What's new* beside "More answers" in `helpSheet()`, since today the note is
  reachable exactly once and then gone. Dates and titles only — the build tag is an ID and
  never belongs on a parent's screen. Cap the list at about six and drop the oldest, or the
  file grows forever. `scripts/csp.mjs:22` and `tests/smoke.mjs:19` both regex
  `var WHATS_NEW = {build:'…', text:'…'}` and must be repointed at `RELEASES[0]`; while there,
  have `npm run csp` also refuse a list out of order or with a duplicate build. Decided
  2026-09-13: seed it with v22, v21 and v20 (v20's six steps are recoverable verbatim from
  `e569604`) and put the way in on the help sheet. One wrinkle to handle when it is built —
  v21's steps were deliberately v20's six with one swapped, because that banner still had to
  onboard anyone who had skipped the recipes launch; in a history that prints the same six
  cards twice, so v21's entry should carry only its real delta and v20's the launch in full.
- **Home-cooked or store-bought.** Setup asks whether sides and sweets are mostly cooked at
  home or bought ready-made. A family that never bakes should not be offered a slice of
  zucchini bread unless there is a store-bought equivalent to recommend in its place; foods
  carry a `homemade` flag and a suggested packaged stand-in.
- **Shopping-list hand-off.** The share sheet covers Notes, Reminders and a text; next an
  Instacart / Walmart cart, so the shop happens where the family already shops.
- **Rated products.** Pull in product ratings (Yuka or similar) so the packaged suggestions
  above lean toward well-rated items, and flag a poorly rated pantry staple with an
  alternative.
- **A quality score, and macros.** Two ideas that need research before design. A per-box
  quality score the draw could aim for, without brand names or a barcode scanner (bloat
  we do not need at launch): whole foods against processed ones, or a healthy spread of
  macros for the child's age range, shown as one mark a parent can switch off. And the
  Yuka-style approach of scoring named products from Open Food Facts, which needs the
  scanner and real brands, so later if at all. Questions to settle first: what a
  defensible score is for a child's lunch (age bands, the school-day share of daily
  intake), whether the 200-food library can carry a whole/processed flag honestly, and
  how not to become "not medical advice" territory.
- **Macros and medical diets.** Per-kid targets (carbs, protein, calories, sodium) and a
  per-day tally, for children with diabetes, allergies beyond avoidance, or a prescribed
  diet. Needs nutrition data per food, portion sizes, and a clear "not medical advice"
  line.

## Accounts and sync

Signed out, the app is the phone-only app it always was, but for two things: since v25 an error
report leaves the phone when the planner's own code breaks, and it carries nothing of the
household (**Broken screens**, below); and a plan bought in the iPhone app is the App Store's
business, so Apple tells our server a purchase happened, matched to no one (Billing, the App
Store). Signed in, the household
document also lives on the server, versioned, and every phone in the household reads and
writes the same one.

- **Sign-in** is an email (`POST /api/auth/request`) carrying a link and a short code. The
  link opens a page with one button, so a mail scanner that follows links cannot spend it;
  the button posts to `/api/auth/verify` with a nonce the page set in a cookie, so a form
  posted from anywhere else is refused. The code (`POST /api/auth/code`) signs in the phone
  where the app is installed when the link would open in another browser. Each works once,
  on its own, for fifteen minutes: a link opened in the wrong browser does not spend the code.
  On a phone with the iPhone app installed the link opens the app itself, because
  `public/.well-known/apple-app-site-association` claims that one route and its token and
  nothing else; a join link, a Stripe return and the planner on a home screen all stay in
  the browser they opened in. If the device is already signed in as someone else, the page says so and names
  both, because carrying on would join that phone's week to the other household.
  A browser the link signs in that has never built a week says so and points back to the
  code, and never pushes its empty household over the phone that did. Sessions are HttpOnly cookies for 180 days; links, codes and
  sessions are stored as hashes. No passwords anywhere.
- **Limits on signing in** (`netlify/functions/api-auth.js`): a sign-in email goes out at most three
  times a quarter hour to one address, twenty times an hour from one connection (a /64 counts as
  one on IPv6) and two thousand times a day in all, and a request from another site is refused. A
  request any of the three already refuses is answered from one plain count, waiting on nothing and
  writing nothing; one that may go through is counted again in one transaction behind one lock, so
  requests arriving together are counted one at a time, and its counts are written only when all
  three still have room. A request waits at most 50 ms on that lock, then is answered as busy, so
  a burst cannot hold the database's connections or outlast a function's ten seconds. Each count
  sits in `rate_events` under a digest of the address, never the address, and a stranger
  inventing addresses cannot fill the database: a day of let-through requests takes about
  12 MB at worst (every address as long as allowed, in three-byte letters), and a request let
  through pays for housekeeping one time in twenty-five, as a throttled call does, so those rows go
  on a deploy with no daily run as well. A code gets eight tries: each code counts its own wrong
  ones on its link row (migration 0011), and after eight even the right code is refused, with the
  same answer as a wrong code or an expired one ("check it, or ask for a new email"), so nobody can
  learn from it whether a link was asked for. A new email brings a new code with eight of its own,
  and the link in the same email still works: a stranger who knows an address can spend the codes
  waiting for it, never the link. The link's own button counts nothing: its token is 32 random
  bytes. The two thousand is the one limit a stranger could spend
  for everyone, with five IPv4 addresses for a day or a hundred IPv6 /64s at once, which one home
  connection given a /56 holds. It stops new sign-in emails, never a parent already signed in, and
  not App Review's address, which is sent no email and keeps a day's count of its own. The mail
  provider's own daily cap binds first where it is lower, and takes the welcome, reminder and beta
  emails with it: on 2026-09-30 the account was on Resend's free plan, a hundred a day, which one
  connection spends in five hours, or five /64s at once. A send the provider refuses is answered
  as the day's limit is ("Sign-in is busy"), and its counts stay, so it cannot be repeated past the
  limits.
- **Households** (`/api/household`): one document per household with a version number.
  `PUT` with the version you last saw; if the server has moved on you get `409` with its
  copy, merge, and try again. The merge rules are the first script block in
  `public/app/index.html` (`window.LSMerge`): newer `updatedAt` wins per record, a newer
  deletion beats an older edit, packed and eat and pantry checks merge by their own `at`
  stamps (an uncheck is a row marked `off`, so it travels too; a review row's stamp is its
  latest answer), a plan merges day by day — each day by its own `updatedAt` where it has one
  (`touchDay`: every writer stamps the day it touched, so two parents changing different days
  both win) and by its week's where it does not; with the two weeks level, a day that carries
  its own stamp beats a copy that does not, because a phone still on v24 strips the day stamps
  and the day's newer fields with them — except that a day already gone keeps the
  plan that existed on it, lists come out in a fixed order so both phones compute the same
  document, and the local copy wins ties. The test suite runs the block on its own. A push
  that fails is retried three times with growing waits, then waits for the next change;
  returning to the app pulls if the last sync is more than thirty seconds old.
- **Members**: owner, parent (adult), helper. An invite (`POST /api/household/invite`) is a
  link that works once, for a week, and only while whoever made it is still a parent in the
  household (someone who is removed, or leaves, takes their links with them, and coming back as
  a caretaker does not revive them); opening it lands at the top of the Account tab with the sign-in
  card and the inviter's name. A phone that already has lunches brings them into the
  household when it joins, and keeps the member it already was. A helper receives only the
  plan, the foods in it with their shopping lines, the recipes those foods use (what to do, never
  where it was found) and the checks (no rules, allergens, history or addresses), cannot
  push (the server refuses, and the app says "Only a parent can change the plan"), and
  their checks stay on their phone. Nothing is drawn for a caretaker only to refuse: every
  control on their screens is one in `HELPER_OK`, and the smoke suite walks their six tabs, the
  two Account pages and the Lunchboxes sheet to say so — Plan the week, Shuffle, the locks, the
  picks, No lunch, Ideas, the photos, Remove, Put back, the backup, Clear the plans, Add a
  lunchbox, the settings, the star and the pantry check are not there, not blocked. A household
  with nothing planned reaches a caretaker as lunchboxes with no foods at all (they are sent
  only the foods in the boxes), so its empty pages say "Nothing planned yet" and offer nothing
  to add; the suite walks that state too, and a food taken off while it is still in a box.
- **Leaving** a household leaves the lunches with it: the phone starts fresh in its own
  empty household. Being removed signs that person's phones out; whatever is on their phone
  stays there. **Delete my account and data** — the only irreversible control, gated on
  typing DELETE rather than a second tap, and the only destructive one offered at all once
  signed in, because a document that belongs to the household cannot be erased from one
  phone — removes the household from the server and from that
  phone, and cannot be undone.
- **Environment**: production reads `NETLIFY_DATABASE_URL` (Netlify DB / Neon); branch
  deploys and previews read `STAGING_DATABASE_URL` and refuse to run without it, so they
  can never touch production data or migrate it. `RESEND_API_KEY` and `MAIL_FROM` send the
  emails; without a key, production refuses: its build (Netlify's `CONTEXT`) refuses the deploy
  when it cannot see the key, absent or scoped to Functions alone, as it cannot tell which, and a
  running function that has none refuses to send. Any
  other deploy without a key writes the whole email, the sign-in link and code included, to its
  function log instead of sending it; a deploy with
  `DEV_LINKS=1` (or the test suite, which captures every email) also returns the link and code
  to the caller. The key must be the key alone, `re_` then letters, digits and underscores: the
  build refuses the deploy over anything more, naming the variable, never the value, as long as
  the variable has the Builds scope as well as Functions (without it the build never sees the
  key). A running function cannot refuse the key without stopping every sign-in link, so it
  drops whitespace around it and refuses only a key that could never work: nothing left, or a
  character still in it that fetch will not put in a header (a line break, any other control
  character but tab, or one beyond Latin-1). Anything else goes to Resend, whose refusal is
  logged in its own words (`Resend 403: …`), cut to 300 letters, with the key, a sign-in email's
  link token and code, and anything else shaped like a key or a link's token blanked. A send
  that gets no answer (the network failed, fetch refused the request, or four seconds passed),
  or an error answer it cannot read, is logged in fixed words, never fetch's own, which can
  quote the authorization header, key and all. `SITE_ENV` is set per context in the Netlify UI (and in `netlify.toml` for the build).
  `REVIEW_EMAIL` and `REVIEW_CODE` (production only, for App Review): that one address signs
  in with that standing code and is sent no email; eight or more letters and digits. It keeps a
  day's count of its own (Limits on signing in, above), and nothing else about it is special.
  `node scripts/migrate.mjs` applies `netlify/database/migrations/*.sql` once each as the
  build command; every statement is idempotent, so a half-applied file is harmless.
  Each database variable (`NETLIFY_DATABASE_URL`, or the older `NETLIFY_DB_URL` when it is
  unset; `STAGING_DATABASE_URL`, or `DEV_DB_URL`) must hold the connection string alone:
  `postgres://` or `postgresql://`, then letters, digits and punctuation, with no space, quote or
  line break. Whitespace around it is dropped, and a value of nothing but whitespace is refused,
  not skipped. Anything more, such as the `DATABASE_URL=` line or the `psql` command Neon's
  Connect dialog offers, refuses the deploy at the build (`deploy refused:`), naming the
  variable, never the value, and a running function refuses it too: the driver's error about it
  quotes it whole, password and all, and every function logs what it throws. For the same
  reason `sql()` passes on only a refusal the database or its proxy answered with (a unique
  violation, a wrong password), in its own words and with its code when it has one, unless they
  hold the password; anything else the driver says (an address it cannot read, no answer, an
  answer that is not a result) is logged in fixed words. At the build, either fails the deploy
  as `migrate failed:`, naming the migration file when one was running.
  Housekeeping (`sweep()` in `netlify/lib/db.js`: expired links, sessions and invites,
  rate-limit rows past a day, error reports past thirty days) rides along with about one
  throttled call or sign-in request let through in twenty-five, and runs once a day in production
  after the trial emails. The
  rate-limit rows go twenty thousand at a time, since a flood leaves a whole day of them due at
  once: the call that rides along takes one batch, and the daily run keeps on until they are gone,
  starting no further batch once twenty seconds have passed.
- **Tests** run the same functions in-process against PGlite, an in-memory Postgres, and
  drive three browser contexts through sign-in by link and by code, a forged sign-in form,
  invite, joining with lunches of one's own, an edit on each phone, an uncheck round trip,
  a helper's refused push, sign-out and delete, plus the merge rules, and the sign-in limits and
  what they write, on their own.

## Billing

The plan is a row on the household (`entitlements`) that only a payment source writes:
Stripe for a plan bought on the web, or a beta tester's code, and the App Store for one bought
in the iPhone app, through Apple's server notifications or a purchase the phone passes on,
signed by Apple (App Store, below). Each platform sells it one way only, and a plan
paid on either side works on every phone and browser in the household. The one exception to
the row: in the iPhone app the plan is bought signed out too (App Review, guideline 5.1.1(v),
1.0 (7), October 2026: a purchase that is not an account's may not wait on a sign-in). Bought
that way it is kept on that phone alone, and joins the household's row when the parent signs in
to a household they set up; one they join takes it only through Restore purchases (App Store, below).
Prices are Stripe's on the web and Apple's in the iPhone app, kept the same by hand. The site
(`public/price.js`), the plan sheet and the trial emails all read Stripe's through
`GET /api/billing`; no price is typed into them, only a fallback in the site's HTML. Each price
is read on its own: one Stripe cannot give drops only its own line, and the function log names
its variable (`billing: prices STRIPE_PRICE_LIFETIME price_…: No such price`); without the yearly
one there are no prices at all, and the site's fallback shows. An archived price still reads,
so it still shows, though Stripe will not sell it. The launch
price is a **founding price**, $19.99 a year or $2.99 a month: the yearly Stripe price carries
the metadata `founding = yes`, which puts "Founding price: yours for as long as you stay
subscribed" on the site, both plan sheets and the emails. Raising it is a new Stripe price
without that mark, pointed at by `STRIPE_PRICE_YEAR`/`STRIPE_PRICE_MONTH`, and an App Store price
change scheduled with *keep the current price for existing subscribers*; the terms promise the
founding buyers keep theirs, so that choice is never optional. Bought on the website inside the free three weeks, a plan is not charged until they end:
checkout sets Stripe's `trial_end` to the household's own trial end (when it is more than 49 hours
away, Stripe's floor being 48), so the first charge and every renewal fall a period from that day,
and a parent who cancels before then pays nothing. The session carries `charge_later`, so the
webhook reads its $0 total as a sale, not a beta code, unless the coupon on it takes the whole
price off, which is the beta testers' code. The household's state carries `chargeLater`, the
date by the same rule, so the sheet and the Subscription pane ("First charged", "Cancel before
DATE and nothing is charged") never promise what Stripe will not do. A first charge that fails
ends the plan at once: nothing was ever paid, so Stripe's retries are not a grace period. The App Store cannot bill from a date of
ours: in the iPhone app the plan starts, and is charged, the day it is bought, and the sheet says
so. Forever is no longer sold:
checkout refuses it (410) and there is no App Store product for it on sale. The server still
understands a forever row (the beta's, or one bought before) and Apple's `.forever`, so bringing
it back needs no migration.
Free, for good, is one lunchbox, the week's plan, the shopping list, the pack list, and the
built-in idea bank to build the food list from. The **Household** plan (yearly or
monthly) is the part that remembers and shares: a food written in the parent's own words,
kid's pick, what came home and its holds, a pantry that carries over, every lunchbox, the
other parent's phone and a caretaker's pack list. **Every household gets all of it for its
first 21 days**, no card, counted from the account document's `createdAt` (the same clock on
every phone and on the server; a household's `trial_extra_days`, set by hand in the database
and never by the app, lengthens it, and the app is sent the number), and then drops to free with the premium pieces locked in
place, not hidden: the kid's-pick button, the review card, the pantry check and "Add your
own" on Foods stay on screen and open the plan sheet, which says why you arrived. The plan is a
green ★ (`starBtn`, `planLock`): beside a plan feature during the three weeks, a 44px hit area
around a 19px glyph with a spoken name; inside the locked control once they are over, where the
control itself is the way to the plan. Every screen that shows one carries one guide line —
"★ marks what the Household plan keeps on after your three weeks" — until OK, kept on the phone
(`lunchsorted-star-seen`). No chip spells the plan out, and no lock glyph stands in for it; three days
before the end a banner says how long is left, and once after it says the three weeks are up and
what was added stays, each dismissable once. A household whose paid plan has ended — cancelled, refunded, lapsed, or a first charge
that failed — is never told its three weeks are up: the banner, the Subscription row and the
plan page say the plan has ended, with the date where the row carries one that has passed
(`planEnded()`, from the entitlement row's `canceled` status, or an App Store row more than three
days past its end; `planEndedOn()`), each ending dismissable once; the trial-ended email is not
sent to such a household either. A renewal that failed while
Stripe or Apple retry it gets its own banner with the one button that fixes it (Manage billing,
or Manage in the App Store), dismissable once per failure. With no `STRIPE_*` variables in a
deploy nothing is gated or tagged and the app is exactly the free one.
Nothing is ever taken away: a household whose plan or trial ends keeps every lunchbox,
member, check, outcome and food it has, and cannot add more. A food already on the list is
drawn, shopped for and packed exactly as before; only the writing of a new one is gated, and
the idea bank stays free so a free list is never stuck with what it has.

- **Checkout** (`POST /api/billing/checkout {plan}`) opens Stripe's hosted page for the
  signed-in household (owner or adult; a caretaker cannot buy). The session carries the
  household id, comes back to `/app/?paid=1` or `/app/?paid=0`, allows promotion codes,
  and asks Stripe Tax to add tax where it applies (if Tax is not finished in the
  dashboard the session is retried without it and the error logged). A household that
  already has the plan is not sold it again (409), nor is one paying through the App Store,
  which is told where it is managed. One checkout at a time for a household: each opened
  session is marked in `rate_events` (`checkout:<household>:<user>:<session>`, half an hour, the
  session's own life — a `checkout.session.expired` event clears it early); another member
  asking while one is open is refused (409, `open: true`, "The other parent is paying right now —
  the plan switches on when they finish", and the app closes the sheet onto the Subscription
  page, which shows the plan when it lands), so two parents cannot both pay on the last
  day and leave one subscription cancelling the other with no refund; the same member asking
  again has their earlier session expired at Stripe and replaced, so backing out of Stripe and
  trying again works; backing out (`?paid=0`) also closes the caller's own checkout at once
  (`POST /api/billing/close`), so the other parent is not held for the half hour, and a
  completed checkout closes any other session still open for the household before clearing the
  marks, so two taps within the same second cannot both pay. The web only: a checkout asked
  for with `client: 'ios'` is refused (403), and the iPhone app never opens Stripe at all, to buy
  or to manage.
- **Webhook** (`POST /api/billing/webhook`, signature checked against the raw body, five
  minutes of clock drift, and the event's `livemode` must match the deploy context) listens
  for `checkout.session.completed`, `checkout.session.async_payment_succeeded`,
  `customer.subscription.created / updated / deleted` and `charge.refunded`; anything else
  is acknowledged and dropped. An event id is recorded once it has been applied, so Stripe's
  retries are no-ops but a delivery that failed halfway, or whose function was ended halfway, is
  retried for real; applying one twice repeats nothing of the money (two copies at once can log
  a REFUND BY HAND the other copy made good). Every Stripe call a request makes shares one
  eight-second budget, inside Netlify's ten, so a hung Stripe never leaves a request half done:
  the undo and the subscription events below hand their event back, and the other calls log
  their failure and go on. Every write is
  one upsert that only applies when the event is not older than the last one applied, so
  two deliveries racing each other are ordered by Postgres. On checkout the subscription
  is read back from Stripe for its renewal date, so the plan line is complete at once. A
  lifetime purchase is never lowered by a subscription ending, and a yearly or monthly
  checkout paid once the household has forever (one left open in a tab while the beta was
  claimed) is cancelled and refunded, as one paid once the App Store holds the plan is. If
  Stripe refuses either, the event goes back to Stripe, which delivers it again, the log saying
  CANCEL or REFUND BY HAND each time. A second go decides afresh from the row and repeats nothing
  already done: a cancel made answers no such subscription; a refund carries an idempotency key,
  so for its first day Stripe hands back the first answer, a refusal included, and after that a
  refund made answers already refunded. That holds whichever
  reaches the row first: neither a yearly checkout's write nor a subscription's own events
  land on a forever claimed after they read the row, however Stripe's stamp and our clock
  stand, and a lapsed App Store forever holds nothing. One bought inside the three weeks took
  nothing at checkout, but undone more than 48 hours later (webhooks failing that long) its
  first charge may have been taken since, and the log says CHECK BY HAND. A subscription's own
  event beside a plan held another way (a forever, or a plan the App Store holds; the website
  sells over neither) reads the subscription at Stripe, since the event may be an old one. One
  still able to charge, with no end set, is cancelled: one a beta claim left before claims
  cancelled them, a first charge Stripe was still retrying when the household bought on the
  iPhone, or a checkout's own (whose undo refunds it when it runs). The log says CHECK BY HAND
  for its last charge, before the cancel. One winding down (set to end at its period end, with
  nothing left to collect), or still incomplete, is left, and only the household's own is touched:
  its metadata or its row names the household, not just the customer. An App Store plan past its end, inside the three days it is held while
  Apple's word is awaited, is waited out rather than cancelled beside, its deleted event too, the
  log saying CHECK BY HAND at each wait in case Stripe stops retrying first. If Stripe cannot say, or
  will not cancel it, the event goes back to Stripe; buying forever on top of a
  yearly plan stops the yearly plan at its period end; a fresh yearly checkout replaces an
  unpaid one; a forever purchase refunded in full is undone (a yearly refund is paired with
  canceling the subscription in the dashboard), but only one bought through Stripe
  (`source = 'stripe'`): the beta's forever and a 100%-off code's charged nothing, so a charge of
  the same customer refunded later is an earlier one, and they stay. Deleting the account, or
  an owner folding their household into another, cancels its subscription first, whatever the
  row says of it (a first charge Stripe is still retrying reads as ended). Deleting goes ahead if
  Stripe will not cancel it, the log saying CANCEL BY HAND, since the account is the parent's to
  delete; a join waits instead (503, "Could not join just now"): the invite, spent first, is
  given back, and nothing is let go (unless Stripe had cancelled it and only the answer was lost).
  Leaving the old household and joining the new go together, in one transaction. Deleting a parent who paid for a household they do not own
  cancels that household's subscription too: the card is theirs, and with their account gone
  they could not stop it charging.
- **Portal** (`POST /api/billing/portal`) opens Stripe's customer portal for the card,
  invoices and cancellation, and comes back to `/app/?portal=1`; the iPhone app never opens it. It is for the owner and
  whoever paid (`paid_by`); another parent sees the plan but not the card. It stays
  available after a plan ends, for the invoices.
- **The App Store** is the iPhone app's way of paying, and its only one: StoreKit 2 through
  a local plugin (`ios/App/App/StoreKitPlugin.swift`), with `app.lunchsorted.household.annual`,
  and `.month`, at Apple's prices (`.forever` is understood, not on sale). Every purchase made signed in carries the household's
  `apple_account_token`, which Apple returns in every transaction and notification (one made
  signed out carries the phone's own, below).
  **Link** (`POST /api/apple/link {signedTransaction}`, signed in, owner or adult) takes the
  transaction the phone has just bought or restored; **notify** (`POST /api/apple/notify`,
  App Store Server Notifications v2) takes renewals, lapses, grace periods and refunds after.
  A notification counts as seen only once it has been applied. Until then
  `apple_events.applying_since` holds it: a second delivery is turned away, and a hold more than
  ten minutes old, from a delivery that never finished, is taken over. So one that failed
  halfway, even with the database too far gone to let it go, is applied by Apple's next delivery
  (an hour on; the sandbox sends once), and two deliveries at once apply it once.
  Nothing either sends is believed until `netlify/lib/apple.js` has checked it against Apple's
  root, pinned by fingerprint, with node:crypto and no library, check for check with Apple's
  own reference, the receipt-signing mark on the leaf most of all, and nothing is decoded from a
  certificate that is not a short string. Sandbox purchases are taken in production, because App
  Review and TestFlight buy there, but a sandbox forever lasts a day. The row is written by
  `writeApple()` in `lib/entitlement.js` on Apple's own clock; it never overwrites a plan the
  web holds live, as Stripe's writer never overwrites one Apple holds, and never sets `paid_by`,
  which is Stripe's and opens its billing portal. A purchase paid for real, written live over a
  row that still carries a Stripe subscription, cancels it (Liz, 2026-09-30): the row reads ended,
  or the write would have been refused, but a first charge that failed when the three weeks ended
  reads that way while Stripe goes on retrying the card, and a retry that went through would bill
  the household beside Apple, which nothing in the iPhone app could stop. A sandbox purchase cost
  nothing and soon lapses, so it leaves the subscription alone (the subscription's own next event
  may still cancel it, as the webhook does beside any plan the App Store holds). Stripe is asked first: one that has
  ended needs nothing more, and one Stripe calls active had a retry go through that the row never
  heard of, so the log says CHECK BY HAND before it is cancelled, as it does for one Stripe would not
  say anything about. The row is read again once Stripe has answered, and one that no longer
  carries the subscription beside a plan held another way is left as it is. The subscription
  leaves the row once Stripe says it can no longer charge. Cancelling stops Stripe collecting the
  invoice the failed charge left open, but does not void it. The parent who has just paid waits on
  Stripe three seconds at most; a cancel not finished by then goes on behind the answer, Netlify
  holding the function for it (`waitUntil`) inside the request's eight seconds for Stripe, the
  budget the webhook's calls share too. One Stripe will not cancel, or has not answered about by
  then, is left on the row, the log saying CANCEL BY HAND, and the purchase goes through all the
  same; the next word from Apple tries again, as do the beta link and the subscription's own next
  event (the webhook, above).
  **Signed out** the iPhone app sells the plan all the same. The purchase carries a token the
  phone made for itself (`lunchsorted-iap-phone`), which no household holds; the phone keeps
  Apple's signed transaction (`lunchsorted-iap-kept`, the one running latest: a renewal
  replaces what it renews, a refund removes it), finishes it at once, and treats the plan as on
  until three days past its end, as the server would. Nothing goes to the server. Renewals
  StoreKit hands over later are kept the same way; Restore purchases signed out keeps what the
  App Store returns. Signing in is offered beside the prices and on the Subscription page,
  never asked for. At each sign-in to a household the parent owns, a kept purchase still running is passed to
  **link** once per household, which checks it as any other and, the phone's token being
  nobody's, writes it to the household's row. Until the answer comes the phone's plan stands in
  for the household's, so a parent who has paid is not shown a price sheet on the way in; an
  answer that never came is asked again at a sync ten minutes on. A household that already has
  the plan is asked too: one running on another App Store purchase keeps it (`outcome: 'other
  purchase'`; link never puts a purchase carrying a token that is not the household's over another
  live one Apple is collecting, since nothing Apple says of the phone's would reach the household
  afterwards, and the plan would end with whichever the parent cancelled as the one not needed; a
  plan whose renewal is failing, and a forever handed over onto a subscription, are replaced as before), and one on a website
  plan answers 409; either is told the phone's is not needed, once, and the phone keeps its own.
  Joining someone else's household never takes it along (security review, 2026-10-09: an invite
  would otherwise bind a parent's purchase to the inviter's household): nothing is handed over
  while an invite waits, since the household a sign-in makes for the parent goes when they join;
  a renewal or an Ask to Buy StoreKit hands over while the phone is signed in to a household the
  parent does not own, carrying any token but that household's (this phone's, another of the
  parent's devices', a deleted household's), is kept on the phone and finished, never linked, and
  link itself refuses such a purchase from anyone but the owner unless Restore purchases asked
  (`restore: true`; 409 `restoreOnly` otherwise), so a page of an older build cannot do it either — except a
  purchase whose original transaction the row already holds, which Restore made the household's plan: its renewals
  land from any parent's phone, asked or not; a `restoreOnly`
  answer (a Buy the App Store answers with the plan the Apple Account already pays for) keeps the purchase on the phone
  before it is finished, and says only that Restore purchases adds it. The sign-in or the join says, once for each
  household, in the notice banner (which stays until OK, so the toast after it cannot bury it), that the plan stays
  with them and Restore purchases adds it (or, the household already paid, that it is not needed); a kept purchase
  carrying the household's own token (bought signed in, then signed out, restored or on a new iPhone) is that
  household's plan, so nothing is said of it. Restore
  purchases does take it along, when asked. Sign-out leaves the
  kept purchase on the phone, being the Apple Account's; Delete and Erase everything (whose first tap says so) remove it
  and the phone's token, so a purchase freed by a deleted household cannot pass to whoever signs
  in next on that phone, and Restore brings it back. A renewal StoreKit hands over while signed
  in refreshes the kept copy of the same purchase. A parent who cancels auto-renew before ever
  signing in is not heard by the server (Apple's notice matches no household), so the
  household's Subscription page says Renews until the next notice. Apple's notices about a
  purchase made signed out reach `/api/apple/notify` and are kept as any other (`apple_events`,
  id and type, thirty days; `apple_revoked` for a refund) with no household. The web is unchanged: Stripe needs a household, so it
  needs a sign-in.
  A purchase is bound to one household at a time;
  one carrying another household's token is refused, one whose household has been deleted may be
  restored elsewhere, and one carrying none (Family Sharing, an offer code) is not taken. Forever
  is never lowered by a subscription running on beside it, since Apple cannot cancel one for us,
  and a lapse or refund of some other purchase cannot end the one being paid for now; both hold
  in the upsert itself, so a Restore linking several purchases at once cannot race past them.
  Every transaction Apple refunds is kept in `apple_revoked`, apart from any household, and can
  never be linked again. An App Store plan more than three days past its end is over on the
  server and in the app whether or not Apple's notification came, so a missed one neither leaves
  it on nor stops the website selling the plan. Signed in, the phone finishes a transaction only once the
  server has decided on it (200, 400 or 409); one that arrives before the account has loaded
  waits until it has (signed out, below, it is finished once kept). Offline, Restore says so and
  does not ask the App Store. Unless the plan came on, a Restore answered 401, its sign-in
  lapsed, stops being signed in, its lunches kept on the phone, keeps its purchases on the phone
  as signed out (the plan on, the sheet closed), and is asked to sign in again only if none is
  running; a purchase whose link is answered 401 is kept on the phone the same way; otherwise one with any purchase the server did not
  decide on (anything else but 200, 400 or 409: no answer, a failure, too many tries) says the
  purchases could not be checked and to try again, never that the plans have ended or that a
  purchase cannot be used. A Restore's answer that lands after the parent has left the plan sheet
  leaves alone whatever is open now.
- **In the app**, the Account tab carries a **Subscription** row whose caption is the same
  one-line state (Not on, On for N more days, On until tomorrow or tonight, Renews DATE, First
  charged DATE, Ends DATE, Ended with or without its date, Payment failed, Yearly for a paid
  plan with no date yet, Forever, Free forever, Switching on…).
  The page behind it names the plan, what it costs — matched from the price
  id the entitlement carries, so a monthly household is not quoted the yearly price — the
  date it renews or ends, and a card saying how to stop it, which differs for a parent who
  cannot open the portal. Forever is priced, and "Paid once", only where Stripe or the App
  Store took the money (`source`), since a code's row can carry forever's price id too: the
  beta's, from the link or a 100%-off code, reads "Household, free forever" and no other row,
  its caption is Free forever, the delete warning calls it your free forever plan, not the forever
  purchase, and opening the beta link again never puts up the beta's banner over a forever
  already held. Only forever reads free: a yearly or monthly plan on a 100%-off code keeps its
  price and its renewal date (Liz, 2026-09-30), dated Renews even inside the three weeks, since
  "First charged" and "Cancel before DATE" are a sale's alone. Manage billing stays on the web, for the
  owner or whoever paid, wherever the
  row has a Stripe customer, the beta's included (the iPhone app never opens Stripe at all). It
  was kept for a subscription Stripe was still retrying when the beta was claimed; the claim
  cancels that one now, and what else the button reaches, and whether a forever nobody paid for
  keeps it, are under Decisions waiting. Straight
  after checkout it says only that the plan is switching on, because the webhook has not
  landed and every other row would
  still read Free. It also offers "Get the Household plan" ("Keep the Household plan" during the trial), and
  "Manage billing", or "Manage in the App Store" for a plan Apple bills (the main button when a
  payment has failed). A second lunchbox or an invite on a free household opens the plan
  sheet with its prices (on the web read from Stripe, cached an hour, or a minute while one of
  them will not read; in the iPhone app read
  from the App Store, beside Restore purchases; never typed into the app);
  signed out on the web it offers sign-in first (in the iPhone app it sells the plan and offers
  the sign-in beside it), and remembers what you were doing so the sheet, or
  the lunchbox, comes back after the sign-in or the payment. The server refuses an invite
  from a free household (402) whatever the app shows, honouring the same 21 days from the
  document's `createdAt`; the lunchbox, kid's-pick, review and pantry gates are the app's
  alone (a parent who edits their own document's birthday extends their own trial, and
  nothing more).
  Coming back from Checkout the app pulls up to eight times over about twenty seconds until
  the webhook has landed; a caretaker sees none of this.
- **Environment**, per deploy context, test keys everywhere but production:
  `STRIPE_SECRET_KEY` (production refuses a test key, every other context refuses a live
  one, and every context refuses anything more than the key, such as a line break pasted with
  it: `sk_` or `rk_`, `live_` or `test_`, then letters and digits only. A refusal fails the
  deploy, the last good one staying live, and names the variable, never the value. Scope the
  key to Builds as well as Functions, since the build cannot refuse what it cannot see: a
  function handed a bad key takes billing as off, so every gate lifts and nothing can be bought,
  on the web or in the iPhone app, and it makes no Stripe call, so a deleted household's
  subscription goes on charging, and a beta claim over a subscription waits, as does a join by
  an owner whose household has one; sync carries on),
  `STRIPE_WEBHOOK_SECRET` (one endpoint per context: the staging URL and the
  production URL each give their own), `STRIPE_PRICE_YEAR` (the yearly price
  id; test mode and live mode have different ones), `STRIPE_PRICE_MONTH`, which adds the monthly
  button when set, and `STRIPE_PRICE_LIFETIME`, best left unset now that forever is off sale: all
  it does is quote that price on the Subscription pane of a household that bought forever through
  Stripe, matched by id (a free forever is never priced), and production has none; a refund goes
  by the plan and where it was bought, not the price. `STRIPE_TAX=0` turns
  automatic tax off. Stripe is called over plain `fetch`; there is no SDK, and the calls a
  request makes give up together after eight seconds. A request that gets no answer, or an
  answer that cannot be read, is logged in fixed words, never
  fetch's own, which can quote the authorization header, key and all.
- **Email.** Sign-in asks for the address at the end of onboarding, once the week is built
  (skippable; offline or already signed in, the step does not appear). A first sign-in gets
  one welcome email. A scheduled function (`cron-trial.js`, 14:00 UTC daily, runs only on the
  published deploy, and runs the housekeeping sweep after) emails the owner and adults of a household whose three weeks end in about
  three days, and again the day after they end: one email per household per kind, claimed in
  `notices` before sending so a retried run never sends twice; paid households never; anyone
  who tapped the stop link never (`users.mail_ok`, via a per-user token at
  `/api/auth/mail-stop?t=`). Sign-in links still come when asked for. Every email carries
  reply-to hello@lunchsorted.app. The reminder's button opens the app at `/app/?upgrade=1`,
  which opens the plan sheet on arrival. The suite captures every email through
  `globalThis.__LS_MAIL`; nothing reaches Resend from a test, since the few checks that send
  past the capture hand the request to `globalThis.__LS_RESEND_FETCH` instead.
- **Milestones**: one row a household a moment, written once each by the functions
  (migration 0009_milestones_errors, `milestone()` in `netlify/lib/db.js`): `signed_up` when the household row is
  made, `first_plan` on the first push whose document holds a planned week, `week_two` when a
  parent's phone (never a caretaker's) reaches the server between seven and fourteen days after
  the row was made (the measure this file asks for; the window runs from sign-in, not from the
  document's own birthday that the trial uses), `second_phone` when someone joins on an invite,
  `checkout` when a checkout session is created for it, the moment before the browser opens
  Stripe's page, `paid` when the entitlement row is first written paid by Stripe or the App Store (a tester on a
  100%-off code keeps `source = 'code'` and is never `paid`; nor is a plan bought inside the three
  weeks until its first charge goes through, nor a purchase in Apple's sandbox; both writers are in
  `netlify/lib/entitlement.js`, and the caller says whether money was taken). `checkout` is the
  web's alone: an App Store buyer reaches `paid` without it, so on `/admin` "went to pay" counts
  web checkouts only. The kinds a household already has
  come back with the membership query, so `first_plan` and `week_two` are checked in memory and
  written once; the other three are one idempotent insert at moments that are rare anyway. A
  household's rows go with it, so a cohort shrinks when a household is deleted or folded into
  another by a join. The privacy page names all six; `/admin` shows them as **The funnel**, the
  last thirty days' sign-ups beside all time; and nothing else the app does is recorded.
- **Broken screens**: when the planner's own code throws, or a promise is refused with nobody
  catching it, the app posts what the error said, where in the file, the stack, the build and
  the kind to `/api/errors` (`netlify/functions/api-errors.js`): one report per distinct error,
  five a load, signed in or not, never anything from the household, and never for a network
  that is simply down. Every link in the stack loses its query before it leaves the phone,
  because a page opened from an invite or the beta link carries its code in the address the
  browser stamps on each frame, and the server cuts it again. The server refuses a post from
  another site, adds the browser's user-agent string and the time, blanks anything shaped like
  an email address (a Safari or Firefox stack frame, written name@address, is not one and is
  kept), cuts every field before and after it reads it (the user-agent arrives outside the 8 KB
  the body is held to), makes a NUL or half an emoji (left by a cut, or sent alone) U+FFFD, since
  Postgres would refuse the whole report for either, and writes the row in one
  statement that also enforces twenty an hour from one address (a /64 counts as one on IPv6), two
  hundred an hour in all and ten thousand rows in the table, give or take the few that arrive at the
  same moment, keeping the stack only on the first copy of a distinct error each hour. The hour's
  two hundred are first come, first kept, so a flood from ten addresses can spend them, and a count
  on `/admin` is a floor. The ten thousand keeps a flood from filling the database (512 MB on the
  Neon plan, and a full one refuses sign-ins, syncs and payments): that many rows measured 35 MB in
  plain text and 99 MB at the worst, every field the body carries in three-byte letters, which its
  8 KB allows. Past it a report is answered as usual and nothing is written, not even the
  throttle's mark, for any build, a real breakage's too, until rows go: the sweep drops rows past
  thirty days (it rides about one throttled call or sign-in request let through in twenty-five,
  and runs daily in production after the trial emails), and deleting a flood's rows by hand makes room at once. `/admin` lists
  under **Broken screens** the week's twenty commonest, then the ten newest of the rest, and how
  many there were when that is not all; says how full the table is; and says when it is full and
  from when room comes back. The stacks are in `app_errors`.
- **The numbers**, at `/admin`, for the emails in `ADMIN_EMAILS` (comma-separated) and nobody
  else: households, on trial, lapsed, paying by plan, sign-ins, reminder emails sent, invites.
  Counts from the database; a stranger is asked to sign in, a signed-in parent who is not
  listed gets not-found. Below the counts are two rosters, "Standard users" and "Beta
  testers", a row a person: email, household, role (owner, parent, caretaker), plan, status,
  joined (or the day a beta code was used), last seen, days seen, what the household has on
  it besides the owner, and who those people are with the day each was last active. Every
  column sorts, role, plan, status and the household column filter, there is a search box,
  and thirty rows show at a time; a fold under each table lists whatever is filtered as
  comma-separated lines for a spreadsheet. The rows are rendered into the page and the one
  inline script only reorders them, allowed by its own sha256 and nothing else. `days_seen`
  and `last_day` on `users` (migration 0005) are what "days seen" counts: the same hourly
  touch that moves `last_seen_at` adds one when the New York day turns over, so signed-out
  use never reaches it, and the days from before the counter are read back from the session
  rows as a floor.
- **Stripe setup, once per mode:** one product, a yearly and a monthly price (the yearly one
  marked `founding = yes` while it is the founding price); Developers → Webhooks → add
  `https://<site>/api/billing/webhook` with the six event types above and paste the
  signing secret; Settings → Billing → Customer portal → save the default configuration
  (live mode has none until it is saved once); Settings → Billing → Subscriptions and
  emails → send the renewal reminder and failed-payment emails (the terms promise both) and
  the reminder before a free trial ends (a plan bought inside the three weeks is first charged
  when they end, and the app's own trial emails stop once it is bought),
  and after the retries "cancel the subscription" rather than leave it unpaid; Stripe Tax
  on, with the origin address. Never add a Payment Link for the product: a link accepts a
  `client_reference_id` from anyone, and the webhook would honor it.
