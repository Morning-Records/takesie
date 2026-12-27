# Cheat sheet

Takesie on one page, for people. The [reference](reference.md) has the details.

## Start

```takesie
takesie 1
// This is a note. The line above is always first.
say "Hello"
```

## Values

| Write | Means |
|---|---|
| `score = 5` | make it, or change it |
| `score + 1` | add 1 to it, on a line of its own |
| `live total = price * 2` | works itself out again |
| `keep best = 0` | saved on the visitor's device |
| `5`, `2.5`, `15%` | numbers |
| `"hi"` | text |
| `"Hi $name, $(a + b)"` | values inside text |
| `yes`, `no`, `nothing` | yes, no, and no value |
| `["a", "b"]` | a list |
| `(name: "Juno", age: 24)` | a group |

## Sums and checks

| Write | Means |
|---|---|
| `+ - * /` | add, subtract, multiply, divide |
| `7 mod 2`, `2 ^ 8` | what's left over, to the power of |
| `is`, `is not` | the same, not the same |
| `<`, `>`, `<=`, `>=` | less, more, at most, at least |
| `has`, `in`, `not in` | looks inside a list, group or text |
| `and`, `or`, `not` | joins checks |

## Choose and repeat

```takesie
takesie 1
score = 7
if score > 9: say "Wow"
else if score > 5: say "Good"
else: say "Keep going"

size = "big" if score > 5 else "small"

for song in ["Slow Tide", "Ferry"]: say song
for i in 1 to 3: say i
repeat 2: say size
while score > 5: score - 1
```

`stop` leaves a loop, `skip` goes to the next round.

## Lists and groups

| Write | Means |
|---|---|
| `songs.1`, `songs.first`, `songs.last` | one item. Counting starts at 1 |
| `songs.(i)` | the item at position `i` |
| `songs.length` | how many |
| `songs + "New"`, `songs - "Old"` | add one, take one out |
| `remove songs.1` | take out by position |
| `songs where it has "a"` | the ones that fit |
| `songs making upper(it)` | something from each |
| `songs sorted`, `sorted by it.plays down` | in order |
| `song.name`, `song.plays + 1` | read and change a group |

## Commands

```takesie
takesie 1
double(n) = n * 2

greet(name, hello = "Hi"):
  if name is "": give "Who's there?"
  give "$hello, $name"

say double(4), greet("Juno"), greet("Juno", "Hey")
```

## The past

| Write | Means |
|---|---|
| `undo` | take back the last tap |
| `undo score` | one value, one step back |
| `rewind score` | back to its first value |
| `score 1 ago` | what it was before |
| `history(score)` | everything it has been |

## Screens

```takesie
takesie 1
look "bright"
name = ""
level = 5
loud = no
size = "M"

screen "Home":
  title "Big words"
  heading "Smaller words"
  text "Words" size 24 color "coral" bold
  field "Name", name hint "Type here"
  slider "Level", level, 0 to 10
  toggle "Loud", loud
  choice "Size", size, ["S", "M", "L"]
  meter level, 10
  row:
    button "Clear": name = ""
    button "Next" quiet: go "Two"
  card: text "In a box"
  grid across 2:
    image "" about "A cover"
    image "" about "Another"
  link "Listen", "https://example.com"

screen "Two":
  TopBar "Two"
```

## Your own parts

```takesie
takesie 1
part Counter(label, step = 1):
  count = 0
  button "$label: $count": count + step

part Louder(@level):
  button "Louder": level + 1

volume = 5

screen "Home":
  Counter "Likes"
  Counter "Plays" step 10
  Louder volume
  text volume
```

An `@` input is linked to a value outside, so the part can change it.

## Time and mistakes

```takesie
takesie 1
left = 3
every 1: if left > 0: left - 1
when left is 0: say "Go"
when left changes: say left

try: say number("abc")
oops why: say why
```

## Handy commands

`round(n, 2)` `floor` `ceiling` `abs` `min` `max` `sum` `average` `random(1, 6)` `money(n)` `commas(n)` `upper` `lower` `trim` `split(t, ",")` `join(list, ", ")` `replace(t, a, b)` `pick(list)` `shuffle(list)` `reverse` `slice(x, 1, 3)` `date()` `daysUntil("2030-06-14")` `number(t, 0)`

All of them, with their inputs, are in the [language spec](spec.md#built-in-commands).
