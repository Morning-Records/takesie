# Language reference

Everything the language can do, in one place. New here? Start with the [guide](guide.md). Need the grammar, or an example of each command? They're in the [language spec](spec.md).

- [The first line](#the-first-line)
- [Lines and blocks](#lines-and-blocks)
- [Values](#values)
- [Changing values](#changing-values)
- [The past](#the-past)
- [Sums and comparing](#sums-and-comparing)
- [Lists](#lists)
- [Groups](#groups)
- [Text](#text)
- [Choosing and repeating](#choosing-and-repeating)
- [Commands of your own](#commands-of-your-own)
- [Live values, when and every](#live-values-when-and-every)
- [Screens](#screens)
- [Saving](#saving)
- [When things go wrong](#when-things-go-wrong)
- [Built-in commands](#built-in-commands)
- [Words you can't use as names](#words-you-cant-use-as-names)
- [Limits](#limits)

## The first line

```takesie
takesie 1
```

Every program starts with this line. Without it, the program doesn't run, check or build, and the message gives you the line to add. The number is the version of the language, so an older copy of Takesie can tell you when a program needs a newer one. Notes and empty lines can come before it.

## Lines and blocks

Each line does one thing. A colon starts a block, and the lines that belong to it are pushed in by two spaces. A block with one short line can stay on the same line, and `;` separates several.

```takesie
takesie 1
ready = yes
if ready:
  say "Doors open"
  say "Come in"
if ready: say "Doors open"; say "Come in"
```

- Notes start with `//` and run to the end of the line.
- Capitals don't matter: `Score` and `score` are the same name.
- Inside `( )` and `[ ]` you can break a line anywhere.
- Curly quotes and long dashes, which phones like to type, work the same as straight ones.
- A full stop at the end of a line is ignored.

## Values

| Kind | Looks like |
|---|---|
| Number | `5`, `2.5`, `-3`, `15%` (the same as 0.15) |
| Text | `"hello"` |
| Yes or no | `yes`, `no` (`true` and `false` work too) |
| List | `["One", "Two"]`, `[]` |
| Group | `(name: "Juno", score: 0)`, `(:)` |
| Nothing | `nothing` |

Names use letters, numbers and `_`, and start with a letter. Letters from any alphabet work.

Values are copies. After `b = a`, changing `a` leaves `b` alone. This is true for lists and groups too.

## Changing values

`=` makes a value, or changes it if the name already exists.

A line that starts with a name and works something out changes that name to the answer. The first name on the line is the one that changes.

```takesie
takesie 1
score = 10
score + 5
score * 2 - 1
player = (name: "Juno", lives: 3)
player.lives - 1
player.level = 1
say score, player
```

A name made inside a block only exists in that block. A name made outside it can be used and changed inside.

## The past

Every named value remembers what it was.

| Write | To |
|---|---|
| `score 1 ago` | get the value one change ago. `nothing` if there wasn't one |
| `history(score)` | get a list of every value it has had, oldest first |
| `undo score` | go back one change |
| `rewind score` | go back to the first value |
| `undo` | take back everything the last tap did, however many values it changed |

```takesie
takesie 1
score = 1
score + 1
score + 5
say score 1 ago, score 2 ago, history(score)
undo score
say score
rewind score
say score
```

`ago` and `history` can look inside a group: `player.lives 1 ago`. Setting a value to what it already is doesn't count as a change.

On its own, `undo` steps back through taps, typing, sliders and switches, newest first. Typing in one field counts as one change. It leaves out changes made by `every`, and changes made before the first tap.

A value remembers its last 1,000 changes or more, and fewer when it's a very big list or text.

## Sums and comparing

| Write | Means |
|---|---|
| `+ - * /` | add, subtract, multiply, divide |
| `^` | to the power of |
| `7 mod 2` | what's left after dividing |
| `15%` | 15 divided by 100, so `bill * 15%` |
| `is`, `is not` | the same, not the same |
| `< > <= >=` | less, more, at most, at least. Text compares by alphabet |
| `has`, `in`, `not in` | looks inside a list, group or text |
| `and`, `or`, `not` | join yes or no values |
| `a if ready else b` | picks one of two values |

`*` and `/` go before `+` and `-`. Use brackets to change that.

```takesie
takesie 1
bill = 80
say bill * 15%, 7 mod 2, 2 ^ 8
say 0.1 + 0.2 is 0.3
say "Slow Tide" has "tide", 3 in [1, 2, 3]
say "late" if bill > 50 and bill < 100 else "early"
```

`if`, `while`, `and`, `or` and `not` need a real yes or no. A number or text there is a mistake, not a guess.

## Lists

Counting starts at 1.

```takesie
takesie 1
songs = ["Slow Tide", "Paper Moon"]
songs + "Northbound"
songs + ["Low Light", "Ferry"]
songs - "Ferry"
songs.1 = "Slower Tide"
i = 2
say songs.first, songs.last, songs.length, songs.(i)
remove songs.1
say songs
```

`songs + x` adds one item, or joins on another list. `songs - x` takes out the first item that is the same. `songs[i]` works too, and means the same as `songs.(i)`.

These make a new list. `it` stands for each item.

| Write | Gives |
|---|---|
| `songs where it.plays > 100` | the items that fit |
| `songs making it.name` | a list with something worked out from each |
| `songs sorted` | the items in order |
| `songs sorted by it.plays down` | sorted by something, biggest first |

They can follow each other, and on a line of their own they change the list.

```takesie
takesie 1
songs = [(name: "Slow Tide", plays: 120), (name: "Paper Moon", plays: 860), (name: "Ferry", plays: 40)]
say songs where it.plays > 50 sorted by it.plays down making it.name
songs where it.plays > 50
say songs.length
```

## Groups

A group holds values by name.

```takesie
takesie 1
song = (name: "Slow Tide", plays: 120)
song.plays + 1
song.mood = "calm"
key = "name"
say song.name, song.(key), song has "mood"
remove song.mood
for value, name in song: say "$name: $value"
```

Names in a group are shown the way you wrote them, and capitals don't matter when you read them: `(TikTok: 5)` has `links.tiktok`. For names with spaces, use quotes: `("Slow Tide": 12)`, and read them with `votes."Slow Tide"` or `votes.(name)`. Names in quotes do mind capitals.

Setting a name that isn't there adds it. Reading one that isn't there is a mistake. Use `get(song, "mood", "none")` when you're not sure. `a + b` joins two groups, and `b` wins where both have a name.

## Text

Inside quotes, `$name` puts in a value, `$song.name` looks inside it, and `$( )` works something out. Write `$$` for a dollar sign next to a letter, and `""` for a quote mark. A dollar sign before a number is just a dollar sign.

```takesie
takesie 1
name = "Juno"
price = 12.5
say "Hi $name, that's $(money(price * 2))"
say "She said ""louder"". It cost $5."
say name.length, name.1, name + " Vale"
```

To join text and a number, put both inside quotes: `"Score: $score"`. `"Score: " + score` is a mistake.

## Choosing and repeating

```takesie
takesie 1
score = 7
if score > 9: say "Wow"
else if score > 5: say "Good"
else: say "Keep going"

repeat 2: say "again"
repeat 2 as n: say "round $n"
for i in 1 to 3: say i
for i in 10 to 0 by -5: say i
for song, i in ["Slow Tide", "Ferry"]: say "$i. $song"
n = 3
while n > 0: n - 1
forever:
  n + 1
  if n is 2: skip
  if n > 3: stop
  say n
```

When it all depends on one value, write `if` with `is:` and give each choice a line:

```takesie
takesie 1
score = 7
mood = "calm"
if mood is:
  "calm": say "Slow songs"
  "loud", "wild": say "Fast songs"
  else: say "Any songs"
if score is:
  0: say "Try again"
  1 to 5: say "Good"
  6 to 10:
    say "Great"
    say "Really"
```

The value is worked out once. The first choice that fits runs, and `else` is for anything that's left. A line can hold several choices with commas between them, or a range of numbers.

An `else` after a `for` runs when there was nothing to go through:

```takesie
takesie 1
songs = [(name: "Ferry", plays: 40)]
for song in songs where it.plays > 100: say song.name
else: say "Nothing that popular yet"
```

- `stop` leaves the loop, and `skip` jumps to the next round.
- `for x in list where it > 2:` only goes through the items that fit. If none fit, its `else` runs. After a `stop` it doesn't.
- Changing an item inside `for` changes the list, and `remove item` takes it out. This works when you loop over a name, or a place inside one. It doesn't work on a list made on the spot.
- `finish` ends the whole program.
- `wait 2` pauses for two seconds. The rest of the app keeps working.

## Commands of your own

```takesie
takesie 1
double(n) = n * 2

total(list, extra = 0):
  sum = extra
  for n in list: sum + n
  give sum

say double(4), total([1, 2, 3]), total([1, 2, 3], 10)
```

- `name(inputs) = answer` works something out in one line.
- `name(inputs):` runs a block. `give` hands back an answer and leaves. Without `give`, the answer is `nothing`.
- An input with `=` is optional.
- Inputs are copies. A command can change values made outside it by name.
- Commands can be used before the line that makes them, can call themselves, and can be passed around by name.

## Live values, when and every

```takesie
takesie 1
price = 10
live total = price * 2
when total > 25: say "That's a lot: $total"
when price changes: say "Price was $(price 1 ago), now $price"
price = 12
price = 15
```

- `live name = ...` works itself out again when anything it uses changes. It can't be set by hand.
- `when something:` runs its block each time `something` turns from no to yes. If it's already yes at the start, it runs right away.
- `when name changes:` runs its block after each change.
- `every 1:` runs its block again and again, with that many seconds between. It starts after the first gap.

`when` and `every` go at the left edge of the program, or straight inside a screen or part.

## Screens

A program with a `screen` is an app. The first one shows first. See [screens and parts](parts.md) for everything that can go on one.

```takesie
takesie 1
name = "you"

screen "Home":
  title "Hi $name"
  field "Your name", name
  button "Next": go "Second"

screen "Second":
  text "That's all, $name."
  button "Back": go back
```

- A screen shows values. It can't change them while it draws. Changes go in a button, a `when` or an `every`.
- It draws again by itself whenever something it shows changes.
- `go "Name"` moves to a screen, `go back` returns, and `here` is the name of the screen that's showing.
- `look` picks a style: `look "clean"`, `look "dark"` or `look "bright"`. Add any of `accent`, `paper`, `ink`, `font` and `corners` to change it: `look "dark" accent "hotpink" corners 0`. Fonts are `"plain"`, `"rounded"`, `"serif"` and `"mono"`.

## Saving

```takesie
takesie 1
keep best = 0
best + 1
say "Best so far: $best"
```

`keep name = value` starts with that value the first time, and with whatever it was last time after that. It's saved on the visitor's own device, in their browser, so other people can't see it and clearing the browser's data removes it. Don't keep passwords.

## When things go wrong

```takesie
takesie 1
try:
  say number("ten")
oops why:
  say "That didn't work: $why"

check(age):
  if age < 0: fail "An age can't be below 0"
  give age

try: say check(-1)
oops why: say why
```

A mistake outside `try` stops that tap or that program, and says which line it's on and how to fix it. The rest of the app keeps working.

## Built-in commands

**Numbers**

| Command | Gives |
|---|---|
| `round(n)`, `round(n, 2)` | the nearest whole number, or that many decimals |
| `floor(n)`, `ceiling(n)` | the whole number below, or above |
| `abs(n)`, `sqrt(n)` | without its minus sign, square root |
| `min(a, b)`, `max(a, b)`, `sum(a, b)`, `average(a, b)` | also take one list |
| `sin(n)`, `cos(n)`, `pi` | in degrees |
| `random(1, 6)` | a random whole number |
| `number("12")`, `number(x, 0)` | text as a number, with something to use if it isn't one |

**Text**

| Command | Gives |
|---|---|
| `text(x)` | any value as text |
| `money(n)`, `money(n, "€")` | `$1,234.50` |
| `commas(n)`, `fixed(n, 2)` | `1,234`, `2.50` |
| `upper(t)`, `lower(t)`, `trim(t)` | capitals, small letters, no spaces at the ends |
| `split(t, ",")`, `join(list, ", ")` | text to list, list to text |
| `replace(t, "a", "b")` | every `a` as `b` |
| `starts(t, "a")`, `ends(t, "a")` | yes or no. Capitals count |

**Lists and groups**

| Command | Gives |
|---|---|
| `length(x)` | how many items, or letters |
| `pick(list)`, `shuffle(list)` | one at random, all in a random order |
| `reverse(x)`, `unique(list)` | backwards, no repeats |
| `slice(x, 2, 4)` | items 2 to 4 |
| `insert(list, x, 1)` | a copy with `x` at that place |
| `position(list, x)` | where it is, or `nothing` |
| `copies(x, 3)` | a list with `x` in it three times. `join(copies("ha", 3), "")` makes `hahaha` |
| `keys(group)`, `values(group)` | its names, its values |
| `get(x, key, other)` | what's there, or `other` |

**Time and the rest**

| Command | Gives |
|---|---|
| `date()` | a group with `year`, `month`, `day`, `weekday`, `hour`, `minute`, `second` and `text` |
| `date("2028-02-29")`, `today()` | a calendar date |
| `daysUntil("2027-03-14")` | whole days from today, below 0 if it's past; also accepts a date value |
| `seconds()` | seconds since the program started |
| `kind(x)` | `"number"`, `"text"`, `"yes or no"`, `"list"`, `"group"`, `"date"`, `"command"` or `"nothing"` |
| `ask("Your name?")` | what the person types |

## Words you can't use as names

`if else while for in when give try oops part screen and or not is mod where making sorted has yes no true false nothing inside live keep say`

Other words, like `count`, `text` or `list`, are fine as names.

## Limits

| Thing | Most |
|---|---|
| Items in a list, letters in a text | 200,000 |
| Lists inside lists | 200 deep |
| Commands calling commands | 5,000 deep |
| Pieces on one screen | 20,000 |

Going past a limit is an ordinary mistake with a clear message. A loop that never ends doesn't freeze the page, and the app can always be stopped.


## Checks, tests and forms

The checker makes notes about definite literal mistakes and wrong inputs to built-in commands. A changing value can still cause a runtime error. See [checks, forms, tests and dates](checks-tests-dates.md) for working samples.

A calendar date is made with `date("2028-02-29")`; `today()` returns the current local calendar day. Dates compare and sort by day, and can be kept or undone. Add or subtract a whole number of days; subtract two dates for the number of days between them. `date()` still gives the existing date-and-time group. `daysUntil` takes a date or its text.
