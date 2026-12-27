# Cookbook

Short answers to "how do I...?". Every program here is whole and runs as it is, so you can start from one and change it.

**Values and text**

- [Count something](#count-something)
- [Work out a percentage or a price](#work-out-a-percentage-or-a-price)
- [Show time as minutes and seconds](#show-time-as-minutes-and-seconds)
- [Check what someone typed](#check-what-someone-typed)
- [Turn text into a number](#turn-text-into-a-number)
- [Join a list into a sentence](#join-a-list-into-a-sentence)

**Lists**

- [Find something in a list](#find-something-in-a-list)
- [Filter with a search box](#filter-with-a-search-box)
- [Sort a list](#sort-a-list)
- [Edit an item](#edit-an-item)
- [Remove an item, and ask first](#remove-an-item-and-ask-first)
- [Give each item its own number](#give-each-item-its-own-number)
- [Count how often each thing appears](#count-how-often-each-thing-appears)

**Screens**

- [Show something only sometimes](#show-something-only-sometimes)
- [Go to another screen](#go-to-another-screen)
- [Show one item on its own screen](#show-one-item-on-its-own-screen)
- [Make tabs](#make-tabs)
- [Put things side by side](#put-things-side-by-side)
- [Make a grid of pictures](#make-a-grid-of-pictures)
- [Use the same piece twice](#use-the-same-piece-twice)

**Undo and saving**

- [Add undo](#add-undo)
- [Go back to the start](#go-back-to-the-start)
- [Show what changed](#show-what-changed)
- [Remember things between visits](#remember-things-between-visits)

**Time and chance**

- [Make a countdown timer](#make-a-countdown-timer)
- [Count the days to a date](#count-the-days-to-a-date)
- [Say good morning](#say-good-morning)
- [Roll dice or pick at random](#roll-dice-or-pick-at-random)

## Count something

```takesie
takesie 1
count = 0

screen "Counter":
  text count size 80 bold align "center"
  row align "center":
    button "-" quiet: if count > 0: count - 1
    button "+": count + 1
```

The `if` stops it going below 0.

## Work out a percentage or a price

```takesie
takesie 1
price = 80
say "Tax: $(money(price * 13%))"
say "With tax: $(money(price + price * 13%))"
say "Half off: $(money(price * 50%))"
say money(price, "€")
```

It shows:

```text
Tax: $10.40
With tax: $90.40
Half off: $40.00
€80.00
```

`13%` is the same as `0.13`. `money` adds the sign, the commas and two decimals.

## Show time as minutes and seconds

```takesie
takesie 1
clock(s) = "$(floor(s / 60)):$(twoDigits(s mod 60))"
twoDigits(n) = "0$n" if n < 10 else "$n"

say clock(65), clock(192), clock(600)
```

It shows:

```text
1:05 3:12 10:00
```

`mod` is what's left after dividing, so `65 mod 60` is 5.

## Check what someone typed

```takesie
takesie 1
email = ""
sent = no

screen "Join":
  field "Email", email hint "you@example.com"
  if email is not "" and not (email has "@"):
    small "That doesn't look like an email yet." color "crimson"
  button "Next": if email has "@": sent = yes
  if sent: text "Thanks, $email"
```

Fields can't send anything anywhere yet. They're for things that happen in the app.

## Turn text into a number

```takesie
takesie 1
say number("12") + 1
say number("$1,200.50")
say number("twelve", 0)
```

It shows:

```text
13
1200.5
0
```

The second input is what to use when the text isn't a number. Without it, that's a mistake.

You rarely need this for a `field`. When the value it's linked to starts as a number, it stays one.

## Join a list into a sentence

```takesie
takesie 1
names = ["Juno", "Kit", "Sol"]
say join(names, ", ")

sentence(list):
  if list.length is 0: give "nobody"
  if list.length is 1: give list.1
  give "$(join(slice(list, 1, list.length - 1), ", ")) and $(list.last)"

say sentence(names)
say sentence(["Juno"])
```

It shows:

```text
Juno, Kit, Sol
Juno, Kit and Sol
Juno
```

## Find something in a list

```takesie
takesie 1
songs = [(name: "Slow Tide", plays: 120), (name: "Paper Moon", plays: 860)]

find(name):
  for song in songs:
    if song.name is name: give song
  give nothing

found = find("Paper Moon")
if found is nothing: say "Not there"
else: say "$(found.name) has $(found.plays) plays"

say songs has (name: "Slow Tide", plays: 120)
say position(["a", "b", "c"], "b")
```

It shows:

```text
Paper Moon has 860 plays
yes
2
```

`give` leaves the command as soon as there's an answer. `position` gives `nothing` when the item isn't there.

## Filter with a search box

```takesie
takesie 1
songs = ["Slow Tide", "Paper Moon", "Northbound", "Low Light"]
search = ""
live found = songs where it has search

screen "Songs":
  field "Search", search hint "Type part of a name"
  for song in found: text song
  if found.length is 0: Empty "Nothing matches."
```

`has` doesn't mind capitals, and an empty search matches everything.

## Sort a list

```takesie
takesie 1
songs = [(name: "Slow Tide", plays: 120), (name: "Ferry", plays: 860), (name: "Low Light", plays: 40)]
say songs sorted by it.name making it.name
say songs sorted by it.plays down making it.name
say [3, 1, 2] sorted
```

It shows:

```text
["Ferry", "Low Light", "Slow Tide"]
["Ferry", "Slow Tide", "Low Light"]
[1, 2, 3]
```

These make a new list and leave `songs` as it was. To sort the list itself, put it on a line of its own: `songs sorted by it.name`.

## Edit an item

Link a field straight to the place inside the list.

```takesie
takesie 1
notes = [(title: "Mix", done: no), (title: "Master", done: no)]
open = 0

screen "Notes":
  for note, i in notes:
    if open is i:
      row:
        field "Title", note.title
        button "Done": open = 0
    else:
      row:
        toggle note.title, note.done
        button "Edit" quiet: open = i
```

## Remove an item, and ask first

```takesie
takesie 1
songs = ["Slow Tide", "Paper Moon"]

screen "Songs":
  for song in songs:
    row:
      text song
      Confirm "remove" question "Remove $song?": remove song
  button "Undo" quiet: undo
```

`Confirm` is a ready-made part. With undo beside it, you may not need to ask at all.

## Give each item its own number

A counter of your own is the simplest way to give items an id. Save it with `keep` if the items are saved too.

```takesie
takesie 1
keep made = 0
keep tasks = []

addTask(name):
  made + 1
  tasks + (id: made, name: name)

addTask("Mix")
addTask("Master")
say tasks
```

It shows:

```text
[(id: 1, name: "Mix"), (id: 2, name: "Master")]
```

## Count how often each thing appears

```takesie
takesie 1
votes = ["Bar", "Patio", "Bar", "Window", "Bar"]
counts = (:)
for vote in votes: counts.(vote) = get(counts, vote, 0) + 1
for count, name in counts: say "$name: $count"
```

It shows:

```text
Bar: 3
Patio: 1
Window: 1
```

`counts.(vote)` uses the value of `vote` as the name. `get` gives 0 when that name isn't there yet.

## Show something only sometimes

```takesie
takesie 1
open = no

screen "Home":
  button "Hide the address" if open else "Show the address": open = not open
  if open: text "12 Harbour Street"
```

`open = not open` turns no into yes and yes into no.

## Go to another screen

```takesie
takesie 1
screen "Home":
  title "Home"
  button "Play live": go "Live"

screen "Live":
  TopBar "Live"
  text "Slow Tide" size 60 bold
```

The first screen in the program shows first. `TopBar` has a Back button. You can also write `button "Back": go back`.

## Show one item on its own screen

Keep the number of the open item, and let a `live` value fetch it.

```takesie
takesie 1
songs = [
  (name: "Slow Tide", words: "Out past the harbour"),
  (name: "Paper Moon", words: "Fold me a light"),
]
open = 1
live song = songs.(open)

screen "Songs":
  title "Songs"
  for s, i in songs:
    button s.name quiet:
      open = i
      go "Song"

screen "Song":
  TopBar song.name
  text song.words size 24
```

## Make tabs

```takesie
takesie 1
tab = "Music"

screen "Home":
  Tabs tab, ["Music", "Shows"]
  if tab is "Music": text "Three songs"
  else: text "Two shows"
```

## Put things side by side

```takesie
takesie 1
screen "Home":
  row:
    text "Left"
    text "Right" align "right"
  card:
    heading "In a box"
    row gap 24:
      Stat 128, "likes"
      Stat 12, "shares"
```

## Make a grid of pictures

```takesie
takesie 1
covers = ["Slow Tide", "Paper Moon", "Northbound", "Low Light"]

screen "Covers":
  grid across 2 gap 12:
    for name in covers: image "" about name
```

With no address, a picture shows as a colored square with its words. Put an `https://` address in the quotes to show a real one.

## Use the same piece twice

Make it a part. Each use keeps its own values.

```takesie
takesie 1
part Counter(label):
  count = 0
  button "$label: $count": count + 1

screen "Home":
  Counter "Likes"
  Counter "Shares"
```

There's more in [make your own parts](parts.md#make-your-own-parts).

## Add undo

```takesie
takesie 1
words = ""
color = "coral"

screen "Poster":
  text "Your words here" if words is "" else words size 48 bold color color
  field "Words", words
  choice "Color", color, ["coral", "teal", "gold"]
  button "Undo" quiet: undo
```

One line, whatever the app does. Each tap of Undo takes back one tap, one change of a slider or switch, or everything typed into one field in one go.

## Go back to the start

```takesie
takesie 1
score = 0

screen "Game":
  text score size 60 bold
  button "+1": score + 1
  button "Start again" quiet: rewind score
```

`rewind score` goes back to the value it had first. It works on one value at a time.

## Show what changed

```takesie
takesie 1
price = 20
when price changes:
  if price > price 1 ago: say "Up from $(price 1 ago) to $price"
  else: say "Down from $(price 1 ago) to $price"
price = 25
price = 18
```

It shows:

```text
Up from 20 to 25
Down from 25 to 18
```

## Remember things between visits

```takesie
takesie 1
keep name = ""

screen "Hi":
  if name is "": text "Nice to meet you."
  else: text "Welcome back, $name."
  field "Your name", name
```

`keep` saves on the visitor's own device. Nobody else can see it, and it isn't shared between their devices. Don't keep passwords.

## Make a countdown timer

```takesie
takesie 1
left = 60
running = no

every 1: if running and left > 0: left - 1
when left is 0: running = no

screen "Timer":
  text left size 96 bold align "center"
  row align "center":
    button "Pause" if running else "Start": running = not running
    button "Reset" quiet:
      running = no
      left = 60
  if left is 0: text "Time's up" align "center"
```

`every 1` runs its block each second. `when` runs its block at the moment something becomes true.

## Count the days to a date

```takesie
takesie 1
live days = daysUntil("2030-06-14")

screen "Soon":
  Stat days, "days to go"
  Countdown "Northbound", "2030-06-14"
```

Write dates as year, month and day. A date that has passed gives a number below 0.

## Say good morning

```takesie
takesie 1
hour = date().hour
say "Good morning" if hour < 12 else "Good afternoon" if hour < 18 else "Good evening"
```

`date()` also has `year`, `month`, `day`, `weekday`, `minute`, `second` and `text`.

## Roll dice or pick at random

```takesie
takesie 1
songs = ["Slow Tide", "Paper Moon", "Northbound"]
roll = 1
song = ""

screen "Chance":
  text roll size 80 bold
  button "Roll": roll = random(1, 6)
  if song is not "": text "Play $song"
  button "Pick a song": song = pick(songs)
```

`shuffle(songs)` gives the whole list in a random order.
