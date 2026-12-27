# Guide

A quick tour of the whole language. Every sample here runs. Never written code? Start with [first steps](first-steps.md).

## The first line

Every program starts with the same line. It says what the program is made with, and which version of the language, and nothing runs without it.

```takesie
takesie 1
say "It works"
```

## Say something

`say` writes a line. Text goes in double quotes, and a `$` puts a value inside it.

```takesie
takesie 1
name = "Juno"
say "Hi $name"
say "Next year is $(2026 + 1)"
```

## Values

`=` makes a value, or changes it if it already exists. Names can use letters and numbers, and capitals don't matter.

```takesie
takesie 1
price = 25
ready = yes
songs = ["Slow Tide", "Paper Moon"]
song = (name: "Slow Tide", length: 192)
say price, ready, songs.1, song.name
```

## The first name on a line changes

`score + 1` on a line of its own adds 1 to `score`. The same goes for the rest of the sum, for lists, and for picking out part of a list.

```takesie
takesie 1
score = 10
score + 1
score * 2 - 4
songs = ["Slow Tide"]
songs + "Paper Moon"
songs - "Slow Tide"
say score, songs
```

## Everything remembers

Every value keeps its past. Look back with `ago`, see it all with `history`, and go back with `undo`.

```takesie
takesie 1
score = 1
score + 4
score * 10
say score 1 ago
say history(score)
undo score
say score
```

## Make a screen

A colon starts a block, and the lines inside it are pushed in by two spaces. A button's block runs when it's tapped. The screen updates by itself.

`undo` on its own takes back everything the last tap did. Then try the Rewind bar.

```takesie
takesie 1
likes = 0

screen "Home":
  title "Paper Moon"
  text "$likes likes"
  button "Like": likes + 1
  button "Undo" quiet: undo
```

## Choose and repeat

`if` and `else` choose. `for` goes through a list, or counts. `is` compares.

```takesie
takesie 1
songs = ["Slow Tide", "Paper Moon", "Northbound"]
for song, i in songs:
  if i is 1: say "$song opens the show"
  else: say "then $song"
for n in 1 to 3: say n
say "long set" if songs.length > 5 else "short set"
```

## Live values

A `live` value works itself out again whenever something it uses changes.

```takesie
takesie 1
tickets = 2
live total = tickets * 30

screen "Tickets":
  text "$tickets tickets, $(money(total))" size 28 bold
  button "Add one": tickets + 1
```

## Ask people for things

Fields, switches, sliders and choices are linked to a value. When someone changes one, the value changes too.

```takesie
takesie 1
name = ""
loud = no
volume = 5
seat = "Floor"

screen "You":
  field "Your name", name
  toggle "Loud", loud
  slider "Volume", volume, 0 to 11
  choice "Seat", seat, ["Floor", "Balcony"]
  text "$name, $seat, volume $volume" if name is not "" else "Who's there?"
```

## Your own commands

A name with brackets and `=` works something out. With a colon it does something, and `give` hands back an answer.

```takesie
takesie 1
double(n) = n * 2

greet(name, hello = "Hi"):
  if name is "": give "Who's there?"
  give "$hello, $name"

say double(21)
say greet("Juno")
say greet("Juno", "Hey")
```

## Your own parts

A `part` is a piece of screen you can use again and again. Each use keeps its own values. An `@` input is linked to a value outside, so the part can change it.

```takesie
takesie 1
part Counter(label):
  count = 0
  button "$label: $count": count + 1

part Volume(@level):
  row:
    button "-": level - 1
    text level bold align "center"
    button "+": level + 1

drums = 5

screen "Studio":
  Counter "Likes"
  Counter "Shares"
  Volume drums
  text "Drums are at $drums"
```

## Lists of things

Change an item inside a `for`, and the list itself changes. `where`, `making` and `sorted by` make new lists, and `it` is each item.

```takesie
takesie 1
songs = [
  (name: "Slow Tide", plays: 120),
  (name: "Paper Moon", plays: 860),
]
for song in songs: song.plays + 10
say songs where it.plays > 500 making it.name
say songs sorted by it.plays down making it.name
```

## Save between visits

`keep` remembers a value on the visitor's own device, so it's still there next time.

```takesie
takesie 1
keep visits = 0
visits + 1
say "You've been here $visits times"
```

## React to changes

`when` runs a block each time something becomes true, or each time a value `changes`. `every` runs a block again and again.

```takesie
takesie 1
time = 5
when time is 0: say "Go!"
when time changes: say time
repeat 5: time - 1
```

## More than one screen

`go` moves to another screen, and `go back` returns. The first screen in the program shows first.

```takesie
takesie 1
screen "Home":
  title "Home"
  button "About us": go "About"

screen "About":
  TopBar "About"
  text "We make songs by the lake."
```

## A whole website

Every screen is also a page with its own address. `frame` holds what's on all of them, and `inside` marks where the page goes. `for` makes a page for each item in a list. There's more in [make a whole website](websites.md).

```takesie
takesie 1
site "Paper Boats"
songs = [(name: "Slow Tide"), (name: "Ferry Lights")]

frame:
  top stays:
    link "Paper Boats", "Home" quiet bold
    menu: link "Songs", "Songs"
  inside

screen "Home":
  title "PAPER BOATS" fit
  text "Songs for rainy days."

screen "Songs":
  title "Songs"
  for song in songs: link song.name, address("Song", song) quiet

screen "Song" for song in songs:
  title song.name
  image "" about song.name shape "square"
```

## When things go wrong

`try` runs a block, and `oops` says what to do if it fails. `fail` makes a problem of your own.

```takesie
takesie 1
half(n):
  if n mod 2 is 1: fail "$n is odd"
  give n / 2

try:
  say half(10)
  say half(7)
oops why:
  say "Couldn't do it: $why"
```

## Pick a look

`look` changes the whole app: `"clean"`, `"dark"` or `"bright"`, with your own colors on top.

```takesie
takesie 1
look "dark" accent "hotpink" corners 24

screen "Home":
  title "After hours"
  card:
    text "Doors at nine."
    button "Get in": say "in"
```
