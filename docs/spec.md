# Takesie language spec

Everything about Takesie 1, written to be exact. It's for AIs, for people who build tools, and for anyone who wants to settle a question. To learn the language, read the [guide](guide.md). For a short version, read [the language on one page](ai.md).

- [What it is](#what-it-is)
- [Files and lines](#files-and-lines)
- [Words and symbols](#words-and-symbols)
- [Grammar](#grammar)
- [Values](#values)
- [Working things out](#working-things-out)
- [Names, and where they live](#names-and-where-they-live)
- [Statements](#statements)
- [The past](#the-past)
- [Live values, when and every](#live-values-when-and-every)
- [Screens](#screens)
- [Whole websites](#whole-websites)
- [Parts](#parts)
- [Built-in commands](#built-in-commands)
- [Limits](#limits)
- [Not in the language](#not-in-the-language)

## What it is

Takesie is a coding language for making apps and sites. Blocks are shown by indenting. The kind of a value is checked when it's used, not declared ahead. Names are checked before anything runs. Every named value keeps its past.

A program is one text file ending in `.takesie`. Programs with a `screen` are apps. Programs without one run from top to bottom and show what they `say`.

## Files and lines

- The first line that isn't empty or a note is `takesie 1`. The number is the version of the language.
- Each statement takes one line. `;` can separate statements on one line.
- A note starts with `//` and runs to the end of the line.
- A line can break anywhere inside `( )` and `[ ]`. It can't break anywhere else, including after `and` or a comma outside brackets.
- A block starts with `:`. Its statements are pushed in further than the line that starts it, all by the same amount. Two spaces is the custom. A tab counts as two.
- A block can also be on the same line, after the colon: `if ready: say "Go"; count + 1`.
- Capitals don't matter in names and words. They're kept in text.
- A full stop at the end of a line is ignored.
- Curly quotes and long dashes work as straight quotes and minus signs.

## Words and symbols

**Names** start with a letter or `_`, and go on with letters, digits and `_`. Letters from any alphabet work.

**These words can't be names:** `if else while for in when give try oops part screen and or not is mod where making sorted has yes no true false nothing inside live keep say`

**Numbers** are digits with an optional decimal part: `5`, `2.5`. There's no `1,000`, `007` or `.5`. A `%` straight after a number or bracket divides by 100, so `15%` is 0.15.

**Text** goes in double quotes, on one line. Inside it:

| Write | Gives |
|---|---|
| `$name`, `$song.name` | a value, or something inside one |
| `$(a + b)` | anything worked out |
| `$$` | a dollar sign. One before a digit or space needs no doubling |
| `""` or `\"` | a quote mark |
| `\n`, `\t`, `\\` | a new line, a tab, a backslash |

## Grammar

`"x"` is written as it is. `[x]` can be left out, `{x}` can repeat, and `|` means or. `NEWLINE`, `INDENT` and `DEDENT` stand for line ends and steps in and out.

```ebnf
program     = "takesie" NUMBER NEWLINE { statement } ;
block       = ":" ( simple { ";" simple } NEWLINE
                  | NEWLINE INDENT statement { statement } DEDENT ) ;

statement   = simple | if | for | while | repeat | forever | try
            | when | every | command | part | screen | frame | piece | test ;

simple      = assign | change | call | say | give | "stop" | "skip" | "finish"
            | wait | fail | remove | undo | rewind | keep | live | go | look | site | page | font | "inside" ;

assign      = place "=" value ;
change      = place operation ;                 (* score + 1, songs where ..., songs sorted *)
place       = NAME { step } ;
step        = "." NAME | "." NUMBER | "." TEXT | "." "(" value ")" | "[" value "]" ;

keep        = "keep" NAME "=" value ;           (* left edge only *)
live        = "live" NAME "=" value ;
say         = "say" [ value { "," value } ] ;
give        = "give" [ value ] ;                (* inside a command *)
wait        = "wait" value ;
fail        = "fail" value ;
remove      = "remove" place ;
undo        = "undo" [ NAME ] ;
rewind      = "rewind" NAME ;
go          = "go" ( value | "back" ) ;
look        = "look" [ TEXT ] { option } ;

if          = "if" value block { "else" if } [ "else" block ]
            | "if" range "is" ":" NEWLINE INDENT choiceArm { choiceArm } [ "else" block ] DEDENT ;
choiceArm   = value { "," value } block ;
for         = "for" NAME [ "," NAME ] "in" value block [ "else" block ] ;
while       = "while" value block ;
repeat      = "repeat" value [ "times" ] [ "as" NAME ] block ;
forever     = "forever" block ;
try         = "try" block "oops" [ NAME ] block ;
when        = "when" value [ "changes" ] block ;
every       = "every" value block ;

command     = NAME "(" [ inputs ] ")" ( "=" value | block ) ;
part        = "part" NAME [ "(" [ inputs ] ")" ] block ;   (* left edge only *)
inputs      = input { "," input } ;
input       = [ "@" ] NAME [ "=" value ] ;       (* "@" in parts only, with no "=" *)

screen      = "screen" TEXT [ "for" NAME "in" value ] [ "at" value ] block ;   (* left edge only *)
frame       = "frame" block ;                   (* left edge only, once, with "inside" in it *)
site        = "site" value { option } ;         (* left edge only, once *)
page        = "page" { option } ;               (* straight inside a screen or a frame *)
font        = "font" value "," value ;          (* left edge only *)
piece       = NAME [ value { "," value } ] { option } [ block ] ;
option      = NAME [ value ] ;

value       = choice { "where" choice | "making" choice
                     | "sorted" [ "by" choice ] [ "down" ]
                     | "if" choice "else" value } ;
choice      = both { "or" both } ;
both        = opposite { "and" opposite } ;
opposite    = "not" opposite | compare ;
compare     = range { ( "is" [ "not" ] | "<" | ">" | "<=" | ">=" | "has" | [ "not" ] "in" ) range } ;
range       = sum [ "to" sum [ "by" sum ] ] ;
sum         = product { ( "+" | "-" ) product } ;
product     = minus { ( "*" | "/" | "mod" ) minus } ;
minus       = "-" minus | power ;
power       = reach { "%" } [ "^" minus ] ;
reach       = basic { step | "(" [ value { "," value } ] ")" | ( NUMBER | NAME ) "ago" } ;
basic       = NUMBER | TEXT | "yes" | "no" | "true" | "false" | "nothing" | NAME
            | "history" "(" place ")" | list | group | "(" value ")" ;
list        = "[" [ value { "," value } [ "," ] ] "]" ;
group       = "(" ":" ")" | "(" key ":" value { "," key ":" value } [ "," ] ")" ;
key         = NAME | NUMBER | TEXT ;
```

In a step or a call, there's no space before the `.`, `(` or `[`. So `greet("Juno")` is a call, and `text (a + b)` shows a value on a screen.

A line that begins with a name followed by `( )` and then `=` or `:` makes a command. Any other line that begins with a name changes it, calls it, or uses it as a piece of screen.

## Values

| Kind | `kind(x)` gives | Notes |
|---|---|---|
| Number | `"number"` | whole and decimal are one kind. About 15 digits |
| Text | `"text"` | any letters, symbols and emoji |
| Yes or no | `"yes or no"` | `true` and `false` mean the same |
| List | `"list"` | in order, any kinds mixed |
| Group | `"group"` | values by name, in the order they were added |
| Date | `"date"` | an immutable calendar day |
| Nothing | `"nothing"` | no value |
| Command | `"command"` | your own and built-in ones. Can be passed around |

**Copies.** `b = a` copies, and so does giving a value to a command. Changing one never changes the other.

**The same.** `is` compares what's inside, so `[1, 2] is [1, 2]` is yes. Different kinds are never the same: `"1" is 1` is no. Text compares exactly, with capitals. Tiny rounding differences don't count, so `0.1 + 0.2 is 0.3` is yes.

**Yes or no is strict.** `if`, `while`, `when`, `where`, `and`, `or` and `not` take a yes or no and nothing else.

## Working things out

From what happens first to what happens last:

| Level | Operators |
|---|---|
| 1 | `x.y`, `x.1`, `x.(i)`, `x[i]`, `f(x)`, `x 1 ago` |
| 2 | `15%` |
| 3 | `^`, from the right |
| 4 | `-x` |
| 5 | `*`, `/`, `mod` |
| 6 | `+`, `-` |
| 7 | `1 to 10 by 2` |
| 8 | `is`, `is not`, `<`, `>`, `<=`, `>=`, `has`, `in`, `not in` |
| 9 | `not` |
| 10 | `and` |
| 11 | `or` |
| 12 | `where`, `making`, `sorted`, `a if ready else b`, from the left |

```takesie
takesie 1
say 2 + 3 * 4, (2 + 3) * 4
say -5 ^ 2, 2 ^ 3 ^ 2
say -7 mod 3, 7.5 mod 2
say 1 to 3 + 2
say [3, 1, 2] where it > 1 making it * 10
```

It shows:

```text
14 20
-25 512
2 1.5
[1, 2, 3, 4, 5]
[30, 20]
```

What each one takes:

| Operator | Takes | Gives |
|---|---|---|
| `+` | two numbers | the sum |
| | two texts | them joined |
| | a list and anything | the list with it at the end. A second list is joined on item by item |
| | two groups | both. The second wins where a name is in both |
| `-` | two numbers | the difference |
| | a list and anything | the list without the first item that's the same |
| `*` `/` `^` | two numbers | dividing by 0 is a mistake |
| `mod` | two numbers | what's left over, never below 0 when the second is above 0 |
| `<` `>` `<=` `>=` | two numbers, or two texts | text goes by alphabet, and capitals don't matter |
| `x has y`, `y in x` | a list | is it one of the items |
| | a group | is it one of the names |
| | text | is it part of the text. Capitals don't matter |
| `a to b by c` | numbers | a list that includes `b` when it lands on it. `by` is 1 if left out, and can be below 0 |
| `list where test` | a list, group or text | the items where the test is yes |
| `list making x` | a list, group or text | `x` for each item |
| `list sorted by x down` | a list | in order. `by` and `down` can be left out. Equal ones keep their order |

`it` is each item, inside `where`, `making` and `sorted by`. Text and a number don't add. Put both in quotes: `"Score: $score"`.

## Names, and where they live

- `name = value` changes a name that can be seen from there. If there isn't one, it makes one in the current block.
- A name made in a block can be seen in that block and the ones inside it. It's gone after the block.
- Names at the left edge can be seen everywhere, including in commands, parts and screens.
- A value has to be made before the line that reads it runs. Commands and parts can be used above where they're made.
- `for`, `repeat ... as` and command inputs make names for their own block.
- Command names, live values, loop positions and the numbers of a `1 to 10` loop can't be changed.

**Lists and groups** are read and changed by place:

```takesie
takesie 1
player = (name: "Juno", songs: ["Slow Tide", "Ferry"])
player.name = "Juno Vale"
player.city = "Halifax"
player.songs.2 = "Low Light"
player.songs + "Northbound"
n = 1
say player.songs.(n), player.songs.last, player.songs.length
remove player.city
say player
```

It shows:

```text
Slow Tide Northbound 3
(name: "Juno Vale", songs: ["Slow Tide", "Low Light", "Northbound"])
```

- Lists and text have numbered places from 1, and `first`, `last` and `length`. The letters of a text can be read this way but not changed.
- Groups have names. Setting a new name adds it. Reading a missing one is a mistake, so use `get(group, "name", other)`. Use `length(group)` for how many it has.
- **Names in a group keep how they were written** when they're shown: `keys((Food: 1))` is `["Food"]`. Reading minds no capitals, so `menu.food` works. A name in quotes, `("Hot food": 1)`, is exact: read it with `menu."Hot food"`, or with a value, `menu.(tab)`.
- `x.name` is always the name written. `x.(name)` uses the value of `name`.

## Statements

| Statement | What it does |
|---|---|
| `x = value` | makes or changes a value |
| `x + 1`, `x * 2`, `list + item`, `list where ...` | works it out and puts the answer back in the first name on the line |
| `say a, b` | shows a line, with a space between the values. On its own, an empty line |
| `if a: ... else if b: ... else: ...` | runs the first block whose check is yes |
| `if x is:` | works out x once, runs the first matching choice (values or number ranges), then an optional else |
| `for x in y:` | goes through a list, group or text. With `for x, i in y:`, `i` is the position, or the name in a group |
| `for x in y where test:` | only the items that fit. `x` works in the test, and so does `it` |
| `for ... else:` | runs else only when no item runs the loop body |
| `for i in 1 to 10 by 2:` | counts |
| `repeat 3:`, `repeat 3 as n:` | runs a number of times |
| `while test:`, `forever:` | runs while it's yes, or until `stop` |
| `stop`, `skip` | leaves the loop, or goes to its next round |
| `name(a, b = 1) = value` | makes a command that works something out |
| `name(a, b = 1):` | makes a command with a block |
| `give value` | hands back an answer and leaves the command. Without a value it gives `nothing` |
| `try: ... oops why: ...` | runs the second block if the first fails. `why` is the message |
| `fail "words"` | makes a mistake |
| `remove list.2`, `remove group.name` | takes something out |
| `wait 2` | pauses this run for that many seconds. The rest of the app carries on |
| `finish` | ends the program |

**Loops change the real items.** In `for song in songs:`, `song.plays + 1` and `song = other` change the list, and `remove song` takes the item out safely. This works when `songs` is a name or a place in one. It doesn't work for a list made on the spot, such as `songs sorted`.

**Commands** take their inputs in order. Inputs with `=` can be left out, and can use the ones before them. Commands can call themselves.

## The past

| Write | Does |
|---|---|
| `x 1 ago` | the value one change ago, or `nothing` |
| `history(x)` | a list of every value, oldest first, with the current one last |
| `undo x` | goes back one change. At the first value, does nothing |
| `rewind x` | goes back to the first value |
| `undo` | takes back everything the last tap changed |

- `ago` and `history` can look inside: `player.score 1 ago`. They work on live values too.
- Setting a value to what it already is isn't a change.
- `undo` steps through taps, typing, sliders, toggles and choices, newest first. Typing in one field, or one slide, is one step. It leaves out what `every` did, and anything before the first tap.
- `undo x` and `rewind x` don't work on live values, on something inside a list or group, or on a part's `@` input.
- Undo changes values. It doesn't change screens back or undo what a link did.

## Live values, when and every

- `live x = ...` is worked out again whenever something it uses changes. It can't be set.
- `when test:` runs its block each time the test turns from no to yes, and once at the start if it's already yes.
- `when x changes:` runs its block after each change to `x`.
- `every n:` runs its block again and again, `n` seconds apart, starting after the first gap. The least is 0.01.

They go at the left edge, or straight inside a screen or part. In a part they stop when the part leaves the screen.

## Screens

`screen "Name":` makes a screen. The first one in the program shows first. `go "Name"` moves to one, `go back` returns, and `here` is the name of the one showing.

A screen draws its pieces from top to bottom, and draws again when a value it shows changes. While it draws, it can't change values, or use `say`, `wait`, `ask`, `go` or `undo`. Those go in a `button`, `when`, `every` or a command called from one.

**Pieces**

| Piece | Inputs | Options of its own |
|---|---|---|
| `title` `heading` `text` `small` | a value | `fit` on a title |
| `button` | label, then a block that runs on a tap | `quiet` |
| `link` | label, address or a screen's name | `quiet` |
| `image` | address or file name | `about` `round` `shape` |
| `audio` `video` | address or file name | `about` |
| `field` | label, linked text or number | `hint` `lines` `secret` `required` `email` `valid` `message` |
| `toggle` | label, linked yes or no | |
| `slider` | label, linked number, range | `step` |
| `choice` | label, linked value, list | `menu` |
| `meter` | how far, out of how many | |
| `form` | a block of fields and gated submit actions | `gap` |
| `row` `column` `card` | a block of pieces | `gap`, and `wrap` and `stack` on a row |
| `grid` | a block of pieces | `gap` `across` `stack` |
| `section` | a block of pieces | `gap` `wide` `tall` `picture` |
| `top` `bottom` | a block of pieces | `gap` `wide`, and `stays` on `top` |
| `menu` | a block of links | `gap` |
| `line` `space` | nothing | |

**Options for every piece:** `color` `background` `size` `bold` `align` `width` `font` `only`

- Inputs have commas between them. Options come after, with no commas and no `=`: `text "Hi" size 40 color "coral" bold`.
- `bold` `quiet` `round` `wrap` `secret` `menu` `fit` `wide` `tall` `stays` `stack` `still` mean yes on their own, or take a yes or no: `bold no`, or `bold (n > 3)` with brackets.
- `color` and `background` take a color name, a code such as `"#ff6a4d"`, or `"accent"`, `"paper"`, `"ink"` or `"soft"`.
- `align` takes `"left"`, `"center"` or `"right"`. `size`, `width` and `gap` take numbers.
- A linked input has to be a name, or a place inside one: `field "Title", notes.(i).title`.
- A `field` linked to a number stays a number. Letters typed into it are ignored, and an empty box counts as 0.
- A `choice` with more than six options shows as a menu.
- Links go to `https://`, `http://`, `mailto:` and `tel:` addresses. A path like `"/privacy"` works too. Media needs `https://`, or the name of your own file, like `"cover.jpg"`. YouTube and Vimeo page links work in `video`.

**Looks:** `look "clean"`, `"dark"` or `"bright"`, then any of `accent`, `paper`, `ink`, `font`, `titles`, `corners`, `width` and `still`. Fonts are `"plain"`, `"rounded"`, `"serif"` and `"mono"`.

## Whole websites

[Make a whole website](websites.md) explains this with examples. The exact rules:

- The first screen's address is `/`. Any other screen's is its name, in small letters with dashes. `at` replaces it. An address starts with `/` and holds letters, numbers, `-`, `_`, `.` and `/`.
- `screen "Song" for song in songs:` makes one page for each item. Its address is the screen's, then the item's `slug`, `name` or `title`, or its place in the list. Two pages can't share an address.
- `go` and `link` take a screen's name, or an address that starts with `/`. An address that isn't one of the program's own opens as a normal link.
- `address("Song", song)` is the address of an item's page. `slug(text)` makes text safe for an address.
- When an address has no page, the screen called `"Not found"` shows, or a plain message.
- `site` takes `about`, `address`, `picture`, `icon` and `language`. `page` takes `title`, `about` and `picture`.
- Values made straight inside a screen belong to that page, and for item pages to that one item. Values in the frame are kept from page to page.
- A file name is letters, numbers, spaces, `-`, `_`, `.`, `(`, `)` and `/`, and ends in a kind of picture, sound, film or font. It can't leave the site's own folder.

## Parts

`part Name(inputs):` makes a piece of your own, at the left edge. Use it like any piece: `Name value, value option value`.

- Inputs go in order, or by name after them: `Counter "Likes" step 10`.
- `@name` is linked to a value outside. Changing it in the part changes that value.
- `x = value` straight inside a part is a value of its own for each use. It's set once, the first time.
- `inside` shows, or runs, the block given to the part.
- `key` tells uses apart in a `for`: `Row song key song.id`.

[Ready-made parts](parts.md#ready-made-parts) work the same way. They are `Stepper` `Stat` `Badge` `Tabs` `Fold` `Confirm` `Rating` `TopBar` `Empty` `UndoBar` `Hero` `Cover` `Track` `TourDate` `Countdown` `Quote` `Follow`.

## Built-in commands

`list` can also be several inputs for `min`, `max`, `sum` and `average`. An input in `[ ]` can be left out.

**Numbers**

| Command | Gives | Example |
|---|---|---|
| `round(n, [places])` | the nearest number, whole or to that many decimals | `round(3.14159, 2)` is `3.14` |
| `floor(n)` | the whole number at or below | `floor(2.7)` is `2` |
| `ceiling(n)` | the whole number at or above | `ceiling(2.1)` is `3` |
| `abs(n)` | without its minus sign | `abs(-3)` is `3` |
| `sqrt(n)` | the square root | `sqrt(16)` is `4` |
| `min(list)` | the smallest | `min(3, 1, 2)` is `1` |
| `max(list)` | the biggest | `max([4, 9])` is `9` |
| `sum(list)` | all of them added. 0 for an empty list | `sum([1, 2, 3])` is `6` |
| `average(list)` | the average | `average([1, 2])` is `1.5` |
| `sin(n)` | the sine, in degrees | `sin(90)` is `1` |
| `cos(n)` | the cosine, in degrees | `cos(180)` is `-1` |
| `random(a, b)` | a random whole number from `a` to `b` | `random(1, 6)` might be `4` |
| `number(x, [other])` | text as a number. `other` is for when it isn't one | `number("$1,200.50")` is `1200.5` |
| `fixed(n, places)` | text with exactly that many decimals | `fixed(2.5, 2)` is `2.50` |
| `money(n, [sign])` | text with a sign, commas and two decimals | `money(1234.5, "€")` is `€1,234.50` |
| `commas(n)` | text with commas | `commas(1234567)` is `1,234,567` |

**Text**

| Command | Gives | Example |
|---|---|---|
| `text(x)` | any value as text | `text(5) + "a"` is `5a` |
| `upper(t)` | in capitals | `upper("hi")` is `HI` |
| `lower(t)` | in small letters | `lower("HI")` is `hi` |
| `trim(t)` | without spaces at the ends | `trim("  hi ")` is `hi` |
| `split(t, by)` | a list of the pieces. `""` splits into letters | `split("a,b", ",")` is `["a", "b"]` |
| `join(list, [between])` | one text. `", "` goes between if you leave it out | `join([1, 2], " and ")` is `1 and 2` |
| `replace(t, a, b)` | every `a` as `b` | `replace("a-b-c", "-", " ")` is `a b c` |
| `starts(t, a)` | does it start with `a`. Capitals count | `starts("hello", "he")` is `yes` |
| `ends(t, a)` | does it end with `a`. Capitals count | `ends("hello", "lo")` is `yes` |

**Lists and groups**

| Command | Gives | Example |
|---|---|---|
| `length(x)` | how many items, letters or names | `length([5, 6])` is `2` |
| `slice(x, from, to)` | those items or letters. Both ends included | `slice([1, 2, 3, 4], 2, 3)` is `[2, 3]` |
| `reverse(x)` | a list or text backwards | `reverse([1, 2])` is `[2, 1]` |
| `unique(list)` | without repeats | `unique([1, 1, 2])` is `[1, 2]` |
| `insert(list, x, place)` | the list with `x` at that place | `insert([1, 3], 2, 2)` is `[1, 2, 3]` |
| `position(x, y)` | where `y` is in a list or text, or `nothing` | `position([5, 6], 6)` is `2` |
| `copies(x, n)` | a list with `x` in it `n` times | `copies(0, 3)` is `[0, 0, 0]` |
| `pick(list)` | one at random | `pick(["a", "b"])` might be `b` |
| `shuffle(list)` | all of them in a random order | `shuffle([1, 2, 3])` might be `[2, 3, 1]` |
| `keys(group)` | its names | `keys((a: 1, b: 2))` is `["a", "b"]` |
| `values(group)` | its values | `values((a: 1, b: 2))` is `[1, 2]` |
| `get(x, key, other)` | what's there, or `other` if it's missing | `get((a: 1), "b", 0)` is `0` |

**Time and the rest**

| Command | Gives | Example |
|---|---|---|
| `date()` | now, as a group: `year` `month` `day` `weekday` `hour` `minute` `second` `text` | `date().text` might be `2027-03-14` |
| `date(text)`, `today()` | a calendar day | `date("2028-02-29")` |
| `daysUntil(date)` | whole days from today to a day value or `"year-month-day"`. Below 0 if it's past | `daysUntil("2027-03-14")` might be `12` |
| `seconds()` | seconds since the program started | `seconds()` might be `4.2` |
| `kind(x)` | the name of its kind | `kind([])` is `list` |
| `ask([question])` | waits for the person to type, and gives the text | `ask("Your name?")` might be `Juno` |

`pi` is 3.14159265359. `here` is the name of the screen that's showing.

## Limits

| Thing | Most |
|---|---|
| Items in a list, letters in a text | 200,000 |
| Lists inside lists | 200 deep |
| Commands calling commands | 5,000 deep |
| Pieces on one screen | 20,000 |
| Changes a value remembers | 1,000 or more, fewer for very big values |

## Not in the language

There's no `import`, classes, `null`, `return`, `print`, `let`, `+=`, `++`, `{ }` or `'single quotes'`. A program can't read files, use the internet, reach the page around it, or run code from another language.

`==` and `!=` are understood, and `is` and `is not` are the way to write them.

[What's planned](roadmap.md) is on the roadmap. Don't use it before it's there.


## Tests and calendar dates

```text
test = "test" TEXT ":" NEWLINE INDENT testStep { testStep } DEDENT ;
testStep = "press" value | "fill" value "," value | "expect" value ;
```

Tests belong at the left edge. They don't run as part of the normal program. A check expression reads top-level values, paths and comparisons and must produce yes. Each test gets its own isolated app. Forms group `field` pieces and `submit` actions; required, email and valid checks derive from the current field values, and a submit is disabled if any is invalid. This does not send data.

Calendar dates are immutable day values. `date(text)` parses a valid ISO calendar day for years 0001 to 9999 and `today()` gives the local day. Their kind is `date`; their text is ISO year-month-day. Dates compare by day, add or subtract whole days and subtract dates to count days. They can be kept and undone. `date()` retains its date-and-time group behavior. See [checks, forms, tests and dates](checks-tests-dates.md).
