# Screens and parts

What can go on a screen, the parts that come ready-made, and how to make your own.

- [Built-in pieces](#built-in-pieces)
- [Options](#options)
- [Make your own parts](#make-your-own-parts)
- [Ready-made parts](#ready-made-parts)

## Built-in pieces

| Piece | Shows |
|---|---|
| `title "Words"` | the big heading. Use one on each screen |
| `heading "Words"` | a smaller heading |
| `text x`, `small x` | words, or any value |
| `button "Label": ...` | a button that runs its block |
| `link "Label", "https://..."` | a link. Give it a screen's name to go there |
| `field "Label", name` | a box to type in, for text or numbers |
| `toggle "Label", name` | a switch, for yes or no |
| `slider "Label", name, 0 to 10` | a slider |
| `choice "Label", name, ["A", "B"]` | pick one of a list |
| `meter 3, 10` | a bar that's 3 out of 10 full |
| `image "https://..."` | a picture. Your own file works too, like `"cover.jpg"` |
| `audio "https://..."`, `video "https://..."` | a player. Video takes YouTube and Vimeo links too |
| `row:`, `column:`, `grid:`, `card:` | holds other pieces side by side, stacked, in a grid, or in a box |
| `line`, `space` | a thin line, a gap |
| `section:`, `top:`, `bottom:`, `menu:` | bands and menus, for [whole websites](websites.md) |

`field`, `toggle`, `slider` and `choice` are linked to a value. It has to be a name, or a place inside one, like `player.name`.

```takesie
takesie 1
name = "Juno"
level = 4
loud = yes
size = "M"

screen "All of them":
  title "Hi $name"
  row:
    field "Name", name hint "Who's this?"
    button "Clear": name = ""
  card:
    slider "Level", level, 0 to 10
    toggle "Loud", loud
    choice "Size", size, ["S", "M", "L"]
    meter level, 10
  grid across 3:
    for n in 1 to 3: image "" about "Cover $n"
  link "Listen", "https://example.com/listen" quiet
```

A picture that has no address, or doesn't load, shows as a colored square with its `about` words.

## Options

Options go at the end of the line, before the colon if there is one: `button "Save" color "teal" size 20: save()`.

| Option | On | Takes |
|---|---|---|
| `color`, `background` | everything | a color name, a code like `"#ff6a4d"`, or `"accent"`, `"paper"`, `"ink"`, `"soft"` from the look |
| `size` | everything | a number. Big sizes shrink to fit a phone |
| `bold` | words | on its own, or `yes` or `no` |
| `align` | everything | `"left"`, `"center"` or `"right"` |
| `width` | everything | a number |
| `quiet` | `button`, `link` | on its own. An outline in place of a fill |
| `hint`, `lines`, `secret` | `field` | grey words, a taller box, dots in place of letters |
| `step` | `slider` | how far each move goes |
| `menu` | `choice` | on its own. A drop-down |
| `about`, `round` | `image` | words for people who can't see it, a circle |
| `about` | `audio`, `video` | its name |
| `gap` | `row`, `column`, `card`, `grid` | the space between |
| `wrap` | `row` | on its own. Moves on to a new line when it's full |
| `across` | `grid` | how many side by side |
| `stack` | `row`, `grid` | on its own. Under each other on a phone |
| `shape` | `image` | `"square"`, `"wide"` or `"tall"` |
| `fit` | `title` | on its own. As big as the page allows |
| `font` | everything | the name of a font |
| `only` | everything | `"phone"` or `"computer"`, to show it on just one |
| `key` | your own parts | something that tells each one apart |

## Make your own parts

A part is a piece of screen with a name. Use it the same way as a built-in piece. Parts go at the left edge of the program, and they can use other parts.

```takesie
takesie 1
part Counter(label, step = 1):
  count = 0
  button "$label: $count": count + step

screen "Home":
  Counter "Likes"
  Counter "Streams" step 100
```

**Inputs.** Give them in order after the name. An input with `=` is optional, and can also be given by name, like `step 100`.

**Its own values.** `count = 0` straight inside a part gives each use its own `count`. That line only runs the first time, so the value stays when the screen draws again. A value is let go when its part leaves the screen.

**Linked inputs.** An input with `@` is linked to a value outside, so the part can change it.

```takesie
takesie 1
part Stars(@score):
  row:
    for n in 1 to 5:
      button "★" if n <= score else "☆" quiet: score = n

song = (name: "Slow Tide", stars: 3)

screen "Rate":
  Stars song.stars
  text "$(song.name) has $(song.stars) stars"
```

**Holding other pieces.** `inside` marks where the block given to a part goes. It works in a button too, so a part can be a new kind of button.

```takesie
takesie 1
part Panel(name):
  card:
    heading name
    inside

part BigButton(label):
  button label size 24 color "coral": inside

taps = 0

screen "Home":
  Panel "Taps":
    text taps
    BigButton "Tap me": taps + 1
```

**Lists of parts.** Inside a `for`, each use is told apart by its place in the list. If items can move or be removed and the part has values of its own, add a `key`.

```takesie
takesie 1
part SongRow(name):
  open = no
  button name quiet: open = not open
  if open: text "More about $name"

songs = [(id: 1, name: "Slow Tide"), (id: 2, name: "Ferry")]

screen "Songs":
  for song in songs: SongRow song.name key song.id
  button "Remove the first": if songs.length > 0: remove songs.1
```

`live`, `when` and `every` work inside a part too, and stop when it leaves the screen.

## Ready-made parts

These come with the language and are [written in it](../parts). Make a part with the same name to replace one.

**Everyday**

| Part | What it does |
|---|---|
| `Stepper label, @amount` | minus and plus. Options: `step`, `least`, `most` |
| `Stat value, label` | a big number with a small label |
| `Badge words` | words on a color. Option: `color` |
| `Tabs @current, names` | buttons to switch between things |
| `Fold label:` | shows its block when opened |
| `Confirm label:` | asks before it runs its block. Option: `question` |
| `Rating label, @stars` | stars to tap. Option: `most` |
| `TopBar name` | a back button and a name |
| `Empty words` | a box for when there's nothing to show |
| `UndoBar` | an undo button |

**Artist and music pages**

| Part | What it does |
|---|---|
| `Hero name` | a big name. Options: `line`, `photo` |
| `Cover title` | artwork with a title. Options: `by`, `art`, `link` |
| `Track number, title` | a line in a track list. Options: `length`, `link` |
| `TourDate date, place` | a show. Options: `city`, `tickets` |
| `Countdown name, date` | days until a release |
| `Quote words` | a review. Option: `from` |
| `Follow places` | a row of links from a group |

```takesie
takesie 1
guests = 2
tab = "Music"

screen "Juno Vale":
  Hero "Juno Vale" line "Late-night pop by the lake."
  Tabs tab, ["Music", "Shows"]
  if tab is:
    "Music":
      Track 1, "Slow Tide" length "3:12"
      Track 2, "Paper Moon" length "2:48"
    "Shows":
      TourDate "Mar 6", "Harbour Hall" city "Halifax"
      Stepper "Tickets", guests most 8
  Countdown "Northbound", "2030-01-01"
  Fold "contact": link "Email", "mailto:hello@example.com" quiet
  Follow (Instagram: "https://instagram.com/example", YouTube: "https://youtube.com/@example")
```


## Forms that check themselves

`form:` is a group of fields with one or more `submit "Label": ...` actions. Submit buttons are disabled when any field in that form is invalid. A field can have `required`, `email`, `valid condition` and `message "What to fix"`. These checks are local, and no data is sent automatically. See [checks, forms, tests and dates](checks-tests-dates.md).
