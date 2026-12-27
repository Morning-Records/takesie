# Build an artist page

A page for an artist: a name, songs, shows, a countdown and links. It uses ready-made parts, so most of the work is filling in your own words. The artist here, Juno Vale, is made up.

- [1. The name](#1-the-name)
- [2. Songs](#2-songs)
- [3. Shows](#3-shows)
- [4. Tabs](#4-tabs)
- [5. A video, a countdown and a quote](#5-a-video-a-countdown-and-a-quote)
- [6. Your colors](#6-your-colors)
- [The whole page](#the-whole-page)
- [Pictures, sound and links](#pictures-sound-and-links)

## 1. The name

```takesie
takesie 1
look "dark"

screen "Artist":
  Hero "Juno Vale" line "Late-night pop by the lake."
```

`Hero` is a ready-made part that shows a big name. `line` is an option. Another one is `photo`, which takes the address of a picture: `photo "https://example.com/juno.jpg"`.

## 2. Songs

Put the songs in a list, and let `for` draw a line for each. When a new song comes out, you add one line at the top and nothing else changes.

```takesie
takesie 1
songs = [
  (name: "Slow Tide", length: "3:12", link: "https://example.com/slow-tide"),
  (name: "Paper Moon", length: "2:48", link: "https://example.com/paper-moon"),
]

screen "Artist":
  Hero "Juno Vale"
  for song, i in songs:
    Track i, song.name length song.length link song.link
```

`Track` takes a number and a title. The `length` and `link` options can be left out.

## 3. Shows

```takesie
takesie 1
shows = [
  (date: "Mar 6", place: "Harbour Hall", city: "Halifax", tickets: "https://example.com/halifax"),
  (date: "Mar 13", place: "The Garrison", city: "Toronto", tickets: ""),
]

screen "Artist":
  heading "Shows"
  for show in shows:
    TourDate show.date, show.place city show.city tickets show.tickets
  if shows.length is 0: Empty "No shows right now."
```

When `tickets` is empty, `TourDate` shows "Soon" in place of the button.

## 4. Tabs

A phone screen is small, so show one thing at a time. `tab` holds the name of the open tab, and `Tabs` changes it.

```takesie
takesie 1
tab = "Music"

screen "Artist":
  Hero "Juno Vale"
  Tabs tab, ["Music", "Shows", "About"]
  if tab is "Music":
    Track 1, "Slow Tide" length "3:12"
  else if tab is "Shows":
    TourDate "Mar 6", "Harbour Hall" city "Halifax"
  else:
    text "Juno Vale writes late-night pop by the lake."
```

## 5. A video, a countdown and a quote

```takesie
takesie 1
screen "Artist":
  video "https://www.youtube.com/watch?v=aaaaaaaaaaa" about "Slow Tide, the video"
  Countdown "Northbound", "2030-06-14"
  Quote "The best thing I heard all winter." from "A friend"
```

- `video` takes a YouTube or Vimeo link, or a video file. The one above is a stand-in, so swap in your own.
- `Countdown` takes a date as year, month and day. It counts the days, then says the song is out.
- Only use quotes that somebody really said.

## 6. Your colors

`look` picks the style, and options change it.

```takesie
takesie 1
look "dark" accent "#ff5c8a" font "serif" corners 0

screen "Artist":
  Hero "Juno Vale"
  link "Listen", "https://example.com/listen"
```

| Option | Changes |
|---|---|
| `accent` | buttons and highlights |
| `paper` | the background |
| `ink` | the words |
| `font` | `"plain"`, `"rounded"`, `"serif"` or `"mono"` |
| `corners` | how round things are, from 0 |

Colors are names such as `"coral"`, or codes such as `"#ff5c8a"`.

## The whole page

```takesie
takesie 1
// An artist page. Change the names, dates and links to yours.
look "dark" accent "#ff5c8a"

songs = [
  (name: "Slow Tide", length: "3:12", link: "https://example.com/slow-tide"),
  (name: "Paper Moon", length: "2:48", link: "https://example.com/paper-moon"),
]
shows = [
  (date: "Mar 6", place: "Harbour Hall", city: "Halifax", tickets: "https://example.com/halifax"),
  (date: "Mar 13", place: "The Garrison", city: "Toronto", tickets: ""),
]
tab = "Music"

screen "Artist":
  Hero "Juno Vale" line "Late-night pop by the lake."
  link "Listen to Slow Tide", "https://example.com/slow-tide"
  Tabs tab, ["Music", "Shows", "About"]
  if tab is "Music":
    for song, i in songs:
      Track i, song.name length song.length link song.link
    Countdown "Northbound", "2030-06-14"
  else if tab is "Shows":
    for show in shows:
      TourDate show.date, show.place city show.city tickets show.tickets
    if shows.length is 0: Empty "No shows right now."
  else:
    text "Juno Vale writes late-night pop by the lake."
    link "Email", "mailto:hello@example.com" quiet
  line
  Follow ("Instagram": "https://instagram.com/example", "YouTube": "https://youtube.com/@example")
```

## Pictures, sound and links

- **Pictures, sound and video** need a full address that starts with `https://`. Takesie doesn't hold files yet, so the picture has to be online already.
- **Always say what a picture shows**, with `about`: `image "https://example.com/cover.jpg" about "The Slow Tide cover"`. Screen readers read it out, and it shows if the picture doesn't load.
- **Links** can go to a web page, an email address with `mailto:` or a phone number with `tel:`.

**Capitals in a group:** names in a group come out in small letters, unless they're in quotes. That's why the last line says `"Instagram":` and not `Instagram:`.

**What it can't do yet:** a mailing list form, or a separate address for each song. The [roadmap](roadmap.md) has both. Until then, link to the sign-up page you already use.
