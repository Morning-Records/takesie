# Takesie in one page

This page is for an AI that writes Takesie. Takesie is a coding language of its own, as Python and JavaScript are, and this is all of it. Follow it exactly, and don't bring syntax over from other languages.

Takesie makes apps and sites. Files end in `.takesie`. Every value remembers its past, so `undo` works in any app with no setup.

## Rules that matter most

1. **The first line is always `takesie 1`.** Nothing runs without it.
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
  if tasks.length is 0: Empty "Nothing yet."
  row:
    button "Undo" quiet: undo
    button "Help" quiet: go "Help"

screen "Help":
  TopBar "Help"
  text "Add things, tick them off, undo anything."

when left is 0: if tasks.length > 0: say "All done"
```

## Values

Number `5` `2.5` `15%`, text `"hi"`, `yes`/`no`, list `["a", "b"]`, group `(name: "Juno", score: 0)`, empty group `(:)`, `nothing`. Read and change groups with a dot: `player.score + 1`, `player.(key)`. Setting a new name adds it. Reading a missing one is a mistake, so use `get(player, "level", 1)`. Assigning copies. Places can go deep: `board.(i) = "X"`, `polls.2.votes + 1`. Names in a group lose their capitals unless quoted: `("Slow Tide": 3)`.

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
repeat 2: say size
repeat 2 as round: say round
for i in 1 to 10 by 5: say i
for song, i in ["Slow Tide", "Ferry"]: say "$i. $song"
while n > 0: n - 1
```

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

## Built-in commands

Numbers: `round(n, places)` `floor` `ceiling` `abs` `sqrt` `min` `max` `sum` `average` `sin` `cos` `pi` `random(1, 6)` `number(text, fallback)`. `7 mod 2` for what's left over, `2 ^ 8` for powers.
Text: `text` `money(n)` `commas(n)` `fixed(n, 2)` `upper` `lower` `trim` `split(t, ",")` `join(list, ", ")` `replace(t, a, b)` `starts` `ends`.
Lists: `length` `pick` `shuffle` `reverse` `unique` `slice(x, from, to)` `insert(list, x, place)` `position(list, x)` `copies(x, n)` (always a list) `keys(group)` `values(group)` `get(x, key, fallback)`.
Time: `date()` (a group with year, month, day, weekday, hour, minute, second, text) `daysUntil("2027-03-14")` `seconds()`. Also `kind(x)` and `ask("Question?")`.

## What it can't do yet

Load data from the internet, send forms, sign people in, share data between visitors, use other files, or give each screen its own web address. There's no `import`, and no install command. If someone asks for one of these, say so and build what's possible.

## Words you can't use as names

`if else while for in when give try oops part screen and or not is mod where making sorted has yes no true false nothing inside live keep say`

## Check your work

Give the person the whole program, not pieces. If they send back a message like "Line 4: ...", it names the line, what's wrong and how to fix it.

More, if you can open links: [every rule, with the grammar](spec.md), [mistakes AIs make](ai-mistakes.md), [requests and good answers](ai-examples.md).
