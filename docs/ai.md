# Takesie in one page

This page is for an AI that writes Takesie. Takesie is a coding language of its own, as Python and JavaScript are, and this is all of it. Follow it exactly, and don't bring syntax over from other languages.

Takesie makes apps and sites. Files end in `.takesie`. Every value remembers its past, so `undo` works in any app with no setup.

## Rules that matter most

1. **The first line is always `takesie 1`.** Nothing runs without it. The editor and AI paste do not insert this line for you.
2. **Blocks** start with `:` and are pushed in by two spaces. No brackets, no `end`. One short line can follow the colon.
3. **`name = value`** makes a value, or changes it. There's no `let`, `var` or `const`.
4. **`name + 1` on its own line changes `name`.** So do `score * 2`, `list + item`, `list - item` and `list where ...`. Never write `score += 1`.
5. **Compare with `is` and `is not`**, never `==`, `=` or `!=`. Also `< > <= >=`, `has`, `in`, `and`, `or`, `not`.
6. **Put values in text with `$`:** `"Hi $name, you have $(count * 2)"`. Text and numbers don't add: write `"Score: $score"`.
7. **Counting starts at 1:** `songs.1`, `songs.first`, `songs.last`, `songs.length`, `songs.(i)`.
8. **`if` needs a real yes or no.** Write `if count > 0`, not `if count`.
9. **Screens only show.** Changes go in a `button`, `when`, `every` or command, never straight inside a `screen` or `part`.
10. **No imports, no classes, no `return`, no `print`.** The words are `say`, `give`, `part`, `stop`, `skip`, `nothing`, `yes`, `no`.
11. **Options go at the end with no commas or `=`:** `text "Hi" size 40 color "coral" bold`.

## Everything at once

```takesie
takesie 1
// Notes start with two slashes.
look "bright"                          // "clean", "dark" or "bright"

keep tasks = []                        // keep saves it on the visitor's device
keep made = 0
draft = ""
filter = "All"
live left = (tasks where not it.done).length   // live values update themselves

addTask():                             // a command that does something
  if trim(draft) is "": give           // give leaves the command
  made + 1
  tasks + (id: made, text: draft, done: no)
  draft = ""

fits(task) = filter is "All" or not task.done   // a command that works something out

part TaskRow(@task):                   // your own piece of screen. @ links it to a value outside
  open = no                            // each use keeps its own values
  row:
    toggle task.text, task.done
    button "Less" if open else "More" quiet: open = not open
  if open: field "Edit", task.text

screen "Tasks":
  title "$left to do"
  row:
    field "New task", draft hint "What's next?"
    button "Add": addTask()
  Tabs filter, ["All", "To do"]
  for task in tasks:
    if fits(task):
      TaskRow task key task.id
      button "Remove" quiet: remove task
  else: Empty "Nothing yet."
  row:
    button "Undo" quiet: undo
    button "Help" quiet: go "Help"

screen "Help":
  TopBar "Help"
  text "Add things, tick them off, undo anything."

when left is 0: if tasks.length > 0: say "All done"
```

## Values

Number `5` `2.5` `15%`, text `"hi"`, `yes`/`no`, list `["a", "b"]`, group `(name: "Juno", score: 0)`, empty group `(:)`, `nothing`. Read and change groups with a dot: `player.score + 1`, `player.(key)`. Setting a new name adds it. Reading a missing one is a mistake, so use `get(player, "level", 1)`. Assigning copies. Places can go deep: `board.(i) = "X"`, `polls.2.votes + 1`. A name with spaces goes in quotes: `("Slow Tide": 3)`.

Text works like a list of letters: `word.1`, `word.length`, `slice(word, 1, 3)`, `"slow tide" has "tide"`. `"\n"` in text starts a new line. A line can only break inside `( )` or `[ ]`.

A new name made inside a block lives in that block only. To use it later, give it a value first, at the left edge.

## Lists

```takesie
takesie 1
songs = [(name: "Slow Tide", plays: 120), (name: "Ferry", plays: 40)]
songs + (name: "Low Light", plays: 300)
for song in songs: song.plays + 1        // changes the list itself
for song in songs where song.plays < 50: remove song
say songs sorted by it.plays down making it.name
say (songs where it.plays > 200).length
```

`where`, `making`, `sorted`, `sorted by ... down` make new lists, and `it` is each item.

## Choosing and repeating

```takesie
takesie 1
n = 3
if n > 5: say "big"
else if n is 3: say "three"
else: say "small"
size = "big" if n > 5 else "small"
if size is:                       // one value, a line for each choice
  "small": say "S"
  "big", "huge": say "L"
  else: say "?"
if n is:
  1 to 5: say "low"
  else: say "high"
repeat 2: say size
repeat 2 as round: say round
for i in 1 to 10 by 5: say i
for song, i in ["Slow Tide", "Ferry"]: say "$i. $song"
while n > 0: n - 1
```

`for ... else:` runs the `else` only when there was nothing to go through, so it's the way to show an empty list. (In Python it means something different.) `if x is:` takes values, commas and ranges, never `<` or `case`.

`stop` leaves a loop, `skip` goes to the next round, `finish` ends the program, `wait 2` pauses.

## The past

`score 1 ago`, `history(score)`, `undo score`, `rewind score`. `undo` on its own takes back everything the last tap did.

## Commands

`double(n) = n * 2` gives an answer. `greet(name, hello = "Hi"):` runs a block, and `give x` hands back an answer. Inputs go in order.

## Mistakes, timers and reactions

```takesie
takesie 1
time = 3
every 1: if time > 0: time - 1
when time is 0: say "Go"
when time changes: say "It was $(time 1 ago)"
try: say number("abc")
oops why: say why
```

`fail "words"` makes a mistake of your own. `when` and `every` go at the left edge, or straight inside a screen or part.

## Pieces of screen

`title x`, `heading x`, `text x`, `small x`, `button "Label": ...`, `link "Label", "https://..."` (or a screen's name), `image "https://..." about "words"`, `audio address`, `video address`, `field "Label", name`, `toggle "Label", name`, `slider "Label", name, 0 to 10`, `choice "Label", name, ["A", "B"]`, `meter value, most`, `line`, `space`. Holders: `row:`, `column:`, `card:`, `grid across 3:`.

A `field` keeps the kind of its value: linked to `0` it takes only numbers, linked to `""` it takes text. Fields, toggles and sliders can point into a list: `for note in notes: field "Title", note.title` changes the real note. Use `text` to show words on a screen, not `say`.

Options: `color`, `background`, `size`, `width`, `align "center"`, `bold`, `quiet` (buttons and links), `hint`, `lines 4`, `secret` (fields), `step` (sliders), `menu` (choices), `gap`, `wrap` (rows), `across` (grids), `about`, `round` (images), `key` (your own parts).

`look "dark" accent "hotpink" paper "white" ink "black" font "serif" corners 0`. Fonts: `"plain"`, `"rounded"`, `"serif"`, `"mono"`.

Ready-made parts: `Stepper label, @amount step least most`, `Stat value, label`, `Badge words color`, `Tabs @current, names`, `Fold label:`, `Confirm label: question`, `Rating label, @stars most`, `TopBar name`, `Empty words`, `UndoBar`, `Hero name line photo`, `Cover title by art link`, `Track number, title length link`, `TourDate date, place city tickets`, `Countdown name, "2027-03-14"`, `Quote words from`, `Follow ("Name": "https://...")`. Words after the comma list are options, written like `Track 1, "Slow Tide" length "3:12"`. `@` ones need a value that can change. `Confirm` runs its block after a yes: `Confirm "delete" question "Delete it?": remove note`.

To hold a block in your own part, write `inside` where it goes:

```takesie
takesie 1
part Panel(name):
  card:
    heading name
    inside

taps = 0
screen "Home":
  Panel "Taps":
    button "$taps": taps + 1
```

## Whole websites

Every `screen` is a page with its own address. Use these when someone asks for a site with several pages.

```takesie
takesie 1
site "Paper Boats" about "Songs for rainy days." picture "cover.jpg" icon "icon.png"
font "Marker", "marker.woff2"
look "dark" titles "Marker" width 1000

songs = [(name: "Slow Tide", art: "slow.jpg"), (name: "Ferry", art: "ferry.jpg")]

frame:                                 // on every page
  top stays:
    link "Paper Boats", "Home" quiet bold
    menu:
      link "Songs", "Songs"
      link "Shop", "https://shop.example.com"
  inside                               // the page goes here
  bottom: small "© 2026 Paper Boats"

screen "Home":                         // the first screen is /
  section tall picture "cover.jpg":    // a band across the page
    title "PAPER BOATS" fit
    link "Hear the new one", address("Song", songs.first)
  section background "soft":
    row stack:                         // under each other on a phone
      image "band.jpg" about "The band" shape "square"
      column: text "Two people and a tape machine."

screen "Songs":                        // /songs
  page about "Every song so far"
  title "Songs"
  for song in songs: link song.name, address("Song", song) quiet

screen "Song" for song in songs at "/songs/$(slug(song.name))":   // one page for each
  page title song.name picture song.art
  title song.name
  image song.art about "Cover"
```

`site`, `font`, `frame` and `screen` go at the left edge. `page title about picture` goes straight inside a screen. Leave out `at` and a screen's address comes from its name. Link to a screen by name, to an item with `address("Song", song)`, or to a path like `"/privacy"`. A screen called `"Not found"` shows for wrong addresses.

Pictures, fonts, audio and video can be `https://` addresses or names of the person's own files, like `"cover.jpg"`. Don't make up file names: use the ones they give you, or `image "" about "words"`, which draws a colored square.

More options: `tall` `wide` `picture` (section), `stays` (top), `stack` (row, grid), `shape "square"`, `"wide"` or `"tall"` (image), `fit` (title), `only "phone"` or `only "computer"` (anything), `font` (words). In `look`: `titles`, `width 1000`, `still` for no movement.

## Built-in commands

Numbers: `round(n, places)` `floor` `ceiling` `abs` `sqrt` `min` `max` `sum` `average` `sin` `cos` `pi` `random(1, 6)` `number(text, fallback)`. `7 mod 2` for what's left over, `2 ^ 8` for powers.
Text: `text` `money(n)` `commas(n)` `fixed(n, 2)` `upper` `lower` `trim` `split(t, ",")` `join(list, ", ")` `replace(t, a, b)` `starts` `ends`.
Lists: `length` `pick` `shuffle` `reverse` `unique` `slice(x, from, to)` `insert(list, x, place)` `position(list, x)` `copies(x, n)` (always a list) `keys(group)` `values(group)` `get(x, key, fallback)`. `slug("Slow Tide")` is `slow-tide`.
Time: `date()` (a group with year, month, day, weekday, hour, minute, second, text) `daysUntil("2027-03-14")` `seconds()`. Also `kind(x)` and `ask("Question?")`.

## What it can't do yet

Load data from the internet, send forms, sign people in, share data between visitors, or split a program over several files. There's no `import`, and no install command. If someone asks for one of these, say so and build what's possible.

## Words you can't use as names

`if else while for in when give try oops part screen and or not is mod where making sorted has yes no true false nothing inside live keep say`

## Check your work

Give the person the whole program, not pieces. If they send back a message like "Line 4: ...", it names the line, what's wrong and how to fix it.

More, if you can open links: [every rule, with the grammar](spec.md), [mistakes AIs make](ai-mistakes.md), [requests and good answers](ai-examples.md).


## Checks, forms, tests and dates

Literal mistakes may be noted before you run, but dynamic mistakes still happen at run time. `try` and `oops` still handle errors.

Use `form:` to group fields and a `submit` action. Field options: `required`, `email`, `valid condition`, `message "What to fix"`. A submit is disabled until the group's fields pass. These are local checks, not network forms.

```takesie
takesie 1
address = ""
done = no
screen "Contact":
  form:
    field "Email", address required email
    submit "Save": done = yes
  if done: text "Saved"
test "Contact":
  fill "Email", "hello@example.com"
  press "Save"
  expect done is yes
```

Tests are at the left edge, run them from **Run tests** in the browser. Each starts a fresh copy. `press` and `fill` use exact labels on the current screen, and `expect` checks a yes-or-no expression on top-level values. Tests cannot run commands in checks or wait for timers yet.

`date("2028-02-29")` makes a real calendar date; `today()` gets the current local day. Dates support whole-day addition, subtraction, comparison, sorting, undo and keep. Two dates subtracted give days. `date()` still gives the date-and-time group. Read `.year`, `.month`, `.day`, `.weekday`, `.text`. See [checks, forms, tests and dates](checks-tests-dates.md).
