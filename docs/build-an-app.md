# Build an app: a set list planner

You're playing a 30-minute set, and you want to know whether your songs fit. This page builds an app for that in seven steps. Each step is a whole program that runs, so you can stop anywhere.

New to code? Do [first steps](first-steps.md) before this.

- [1. A list on a screen](#1-a-list-on-a-screen)
- [2. Add up the time](#2-add-up-the-time)
- [3. Add a song](#3-add-a-song)
- [4. Remove, and take it back](#4-remove-and-take-it-back)
- [5. Say whether it fits](#5-say-whether-it-fits)
- [6. Change the order](#6-change-the-order)
- [7. Save it and dress it up](#7-save-it-and-dress-it-up)

## 1. A list on a screen

Each song has a name and a length, so a song is a **group**: values with names, in round brackets. All the songs together are a **list**, in square brackets.

```takesie
takesie 1
songs = [
  (name: "Slow Tide", minutes: 4),
  (name: "Paper Moon", minutes: 3),
]

screen "Set list":
  title "Set list"
  for song in songs:
    text "$(song.name), $(song.minutes) min"
```

`song.name` looks inside the group. A `for` on a screen draws its block once for each item.

## 2. Add up the time

```takesie
takesie 1
songs = [
  (name: "Slow Tide", minutes: 4),
  (name: "Paper Moon", minutes: 3),
]
live total = sum(songs making it.minutes)

screen "Set list":
  title "Set list"
  text "$total minutes" size 32 bold
  for song in songs:
    text "$(song.name), $(song.minutes) min"
```

`songs making it.minutes` turns the list of songs into a list of numbers, `[4, 3]`, and `sum` adds them up. `it` stands for each item.

`live` means `total` is worked out again whenever the songs change. You never have to remember to update it.

## 3. Add a song

```takesie
takesie 1
songs = [
  (name: "Slow Tide", minutes: 4),
  (name: "Paper Moon", minutes: 3),
]
live total = sum(songs making it.minutes)
newName = ""
newMinutes = 3

addSong():
  if trim(newName) is "": give
  songs + (name: trim(newName), minutes: newMinutes)
  newName = ""

screen "Set list":
  title "Set list"
  text "$total minutes" size 32 bold
  for song in songs:
    text "$(song.name), $(song.minutes) min"
  card:
    field "Song", newName hint "What's it called?"
    Stepper "Minutes", newMinutes least 1 most 15
    button "Add": addSong()
```

Three new things:

- `field` is a box to type in. It's linked to `newName`, so whatever people type is in that value.
- `Stepper` is a ready-made part with a minus and a plus.
- `addSong():` makes a command of your own. `give` leaves it early, so an empty name adds nothing. `trim` takes off spaces at the ends.

## 4. Remove, and take it back

Inside a `for`, the name stands for the real item in the list, so `remove song` takes it out.

```takesie
takesie 1
songs = [
  (name: "Slow Tide", minutes: 4),
  (name: "Paper Moon", minutes: 3),
]
live total = sum(songs making it.minutes)

screen "Set list":
  title "Set list"
  text "$total minutes" size 32 bold
  for song in songs:
    row:
      text "$(song.name), $(song.minutes) min"
      button "Remove" quiet: remove song
  if songs.length is 0: Empty "No songs yet."
  button "Undo" quiet: undo
```

`row` puts pieces side by side. Undo brings back a song you removed by accident, and you didn't have to write any code for that.

This step leaves the adding part out, to keep it short. It comes back in step 7.

## 5. Say whether it fits

```takesie
takesie 1
songs = [
  (name: "Slow Tide", minutes: 4),
  (name: "Paper Moon", minutes: 3),
]
slot = 30
live total = sum(songs making it.minutes)
live left = slot - total

screen "Set list":
  title "Set list"
  slider "My slot, in minutes", slot, 5 to 90 step 5
  meter total, slot
  if left >= 0: text "$left minutes left" size 24 bold
  else: text "$(0 - left) minutes too long" size 24 bold color "crimson"
  for song in songs:
    text "$(song.name), $(song.minutes) min"
```

`meter` draws a bar that's `total` out of `slot` full. Move the slider and the bar, the words and the color all follow, because `left` is live.

## 6. Change the order

To move a song up, swap it with the one above. `for song, i in songs` also gives the position, counting from 1.

```takesie
takesie 1
songs = [
  (name: "Slow Tide", minutes: 4),
  (name: "Paper Moon", minutes: 3),
  (name: "Northbound", minutes: 5),
]

moveUp(i):
  above = songs.(i - 1)
  songs.(i - 1) = songs.(i)
  songs.(i) = above

screen "Set list":
  title "Set list"
  for song, i in songs:
    row:
      text "$i. $(song.name)"
      if i > 1: button "Up" quiet: moveUp(i)
  button "Undo" quiet: undo
```

`songs.(i)` means the item at position `i`. The first song has no Up button, because of the `if`.

## 7. Save it and dress it up

Everything together. `keep` saves the songs on the visitor's own device, so they're there next time, and `look` changes the style.

```takesie
takesie 1
// A set list planner. Add songs, put them in order, and see if they fit your slot.
look "dark"

keep songs = [
  (name: "Slow Tide", minutes: 4),
  (name: "Paper Moon", minutes: 3),
]
keep slot = 30
newName = ""
newMinutes = 3
live total = sum(songs making it.minutes)
live left = slot - total

addSong():
  if trim(newName) is "": give
  songs + (name: trim(newName), minutes: newMinutes)
  newName = ""

moveUp(i):
  above = songs.(i - 1)
  songs.(i - 1) = songs.(i)
  songs.(i) = above

screen "Set list":
  title "Set list"
  meter total, slot
  if left >= 0: text "$left minutes left" size 24 bold
  else: text "$(0 - left) minutes too long" size 24 bold color "salmon"
  for song, i in songs:
    row:
      text "$i. $(song.name)" bold
      small "$(song.minutes) min"
      if i > 1: button "Up" quiet: moveUp(i)
      button "×" quiet: remove song
  if songs.length is 0: Empty "No songs yet."
  card:
    field "Song", newName hint "What's it called?"
    Stepper "Minutes", newMinutes least 1 most 15
    button "Add": addSong()
  slider "My slot, in minutes", slot, 5 to 90 step 5
  button "Undo" quiet: undo
```

That's a finished app in under fifty lines. This one is in the examples too, as [setlist.takesie](../examples/setlist.takesie).

**Make it yours**

- Add a `key` to each song, such as `"Am"`, and show it in the row.
- Use `look "bright"`, or pick a color with `look "dark" accent "hotpink"`.
- Add a second screen for playing live, with just the names in big text. The [cookbook](cookbook.md#go-to-another-screen) shows how screens link up.
