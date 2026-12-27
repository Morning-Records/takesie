# Make a whole website

One program can be a whole site: several pages, each with its own address, a menu on all of them, and a page for every song, show or product in a list.

Every screen is a page. Links between screens are ordinary links, so the Back button works, and people can share or save any page.

- [A small site](#a-small-site)
- [The site line](#the-site-line)
- [Addresses](#addresses)
- [A page for each item](#a-page-for-each-item)
- [What a page tells search engines](#what-a-page-tells-search-engines)
- [The frame: what's on every page](#the-frame-whats-on-every-page)
- [Sections, phones and computers](#sections-phones-and-computers)
- [Your own pictures and fonts](#your-own-pictures-and-fonts)
- [Movement](#movement)
- [Put it online](#put-it-online)

## A small site

```takesie
takesie 1
site "Paper Boats" about "Songs for rainy days."
look "dark" accent "coral"

frame:
  top stays:
    link "Paper Boats", "Home" quiet bold
    menu:
      link "Shows", "Shows"
      link "About", "About"
  inside
  bottom: small "© 2026 Paper Boats"

screen "Home":
  title "PAPER BOATS" fit
  link "See the shows", "Shows"

screen "Shows":
  title "Shows"
  text "Toronto, March 14"

screen "About":
  title "About"
  text "Two people and a tape machine."
```

This makes three pages: `/`, `/shows` and `/about`.

## The site line

`site "Paper Boats"` names the whole site. It goes at the left edge, near the top. These options are all up to you:

| Option | What it's for |
|---|---|
| `about "..."` | one sentence about the site, for search engines and shared links |
| `address "https://..."` | where it will live. Needed for share pictures and for the list of pages that search engines read |
| `picture "cover.jpg"` | the picture shown when someone shares a link |
| `icon "icon.png"` | the small picture in a browser tab and on a home screen |
| `language "fr"` | the language it's written in. English when you leave it out |

## Addresses

The first screen is `/`. The others get an address from their name, so `screen "About us":` is `/about-us`. To pick one yourself, use `at`:

```takesie
takesie 1
screen "Home": link "Meet us", "About us"
screen "About us" at "/about": title "About us"
```

Link with the screen's name, like `link "Meet us", "About us"`. An address works too: `link "Privacy", "/privacy"`. It can point to a page beside your site that Takesie didn't make.

A screen called `"Not found"` is shown when someone opens an address that isn't there. Without one, Takesie shows a plain message.

## A page for each item

`for ... in ...` after a screen's name makes one page for every item in a list.

```takesie
takesie 1
songs = [
  (name: "Slow Tide", year: 2026),
  (name: "Ferry Lights", year: 2025)
]

screen "Songs":
  title "Songs"
  for song in songs: link song.name, address("Song", song) quiet

screen "Song" for song in songs at "/songs/$(slug(song.name))":
  title song.name
  text "Out since $(song.year)"
  link "All songs", "Songs"
```

This makes `/`, `/songs/slow-tide` and `/songs/ferry-lights`. Add a song to the list and its page is there.

- `address("Song", song)` gives the address of an item's page, for a link.
- `slug("Slow Tide")` gives `slow-tide`: small letters and dashes, safe in an address.
- Without `at`, the address comes from the screen's name and the item's `slug`, `name` or `title`.
- A value made straight inside the screen, like `plays = 0`, belongs to that one item's page.

## What a page tells search engines

`page` goes straight inside a screen. It sets the page's title, a sentence about it, and the picture for shared links.

```takesie
takesie 1
site "Paper Boats"
screen "Home": title "Paper Boats"
screen "Shows":
  page title "Shows in 2026" about "Every date this spring." picture "stage.jpg"
  title "Shows"
```

A page without a `page` line uses its screen's name. The name of the site is added by itself.

When you save a website, every page is written out as plain HTML. Search engines can read all of the words without running anything.

## The frame: what's on every page

`frame:` holds what every page shares. `inside` marks where the page goes. A site has one frame.

- `top:` is the bar at the top. `top stays:` keeps it there while people scroll.
- `menu:` holds links. On a phone a long menu folds up behind a button. The link to the page you're on is marked.
- `bottom:` is the bar at the end of the page.

Values made in the frame stay the same from page to page.

## Sections, phones and computers

`section:` is a band across the whole width of the page. The things in it stay in the middle.

```takesie
takesie 1
look "clean" width 1000

screen "Home":
  section tall picture "boat.jpg":
    title "PAPER BOATS" fit
    text "Songs for rainy days."
  section background "soft":
    row stack:
      image "band.jpg" about "The band on a pier" shape "square"
      column:
        heading "Who we are"
        text "Two people and a tape machine."
  section:
    grid across 4 stack:
      for n in 1 to 4: image "" about "Cover $n" shape "square"
    small "Turn your phone sideways to see more." only "phone"
```

| Write | On | What it does |
|---|---|---|
| `tall` | `section` | at least most of the height of the window |
| `wide` | `section`, `top`, `bottom` | the things in it use the whole width too |
| `picture "..."` | `section` | a picture behind it |
| `stack` | `row`, `grid` | side by side on a computer, under each other on a phone. A grid keeps two side by side |
| `only "phone"`, `only "computer"` | anything | shows it on one of them |
| `shape "square"`, `"wide"`, `"tall"` | `image` | cuts the picture to that shape |
| `fit` | `title` | makes the words as big as the page allows, on one line |
| `width 1000` | `look` | how wide a page can get |

## Your own pictures and fonts

Use a file by its name. On the Takesie website, add it with **Pictures and fonts**. In a finished site, it sits in the folder called `files`.

```takesie
takesie 1
font "Marker", "marker.woff2"
look "bright" titles "Marker"

screen "Home":
  title "Hello"
  image "cover.jpg" about "A paper boat on a lake"
```

`font "Name", "file"` adds a font. Then use the name: `titles` in `look` is for titles and headings, `font` in `look` is for everything, and `font` on one piece is for that piece.

Use fonts you're allowed to put on a website. Some licenses don't let you.

## Movement

Apps move by themselves: buttons give a little, screens slide, list items glide to their new place, and undo plays backwards. A tap never waits for it.

`look "dark" still` turns it off. It's also off for people who asked their phone or computer for less movement.

## Put it online

On the Takesie website, choose **Save as a website**. You get one zip with every page, your pictures and fonts, a page for wrong addresses, and a list of pages for search engines.

**Cloudflare Pages:** sign in, open Workers & Pages, create an application, choose Pages, then drag and drop the zip.

**Netlify:** open [app.netlify.com/drop](https://app.netlify.com/drop), sign in, and drop the zip there.

**Anywhere else:** unzip it, and upload everything inside. It's plain files, so nothing has to run on the server.

A site can't do these things yet: send forms, load data from the internet, or sign people in. The [roadmap](roadmap.md) has what's next.
