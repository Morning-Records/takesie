# Coming from HTML and CSS

HTML says what's on a page, CSS says how it looks, and JavaScript says what it does. Takesie does all three in one file, with its own words. You don't write tags, and nothing needs closing.

- [The same page in both](#the-same-page-in-both)
- [Tags and pieces](#tags-and-pieces)
- [Styles and options](#styles-and-options)
- [What you can do now that HTML can't](#what-you-can-do-now-that-html-cant)
- [What HTML does that Takesie doesn't](#what-html-does-that-takesie-doesnt)

## The same page in both

HTML and CSS:

```html
<style>
  body { background: #111318; color: #f1f3f8; font-family: sans-serif; }
  .card { background: #1e212a; border-radius: 10px; padding: 20px; }
</style>

<h1>Juno Vale</h1>
<p>Late-night pop by the lake.</p>
<div class="card">
  <h2>Slow Tide</h2>
  <a href="https://example.com/listen">Listen</a>
</div>
```

Takesie:

```takesie
takesie 1
look "dark"

screen "Juno Vale":
  title "Juno Vale"
  text "Late-night pop by the lake."
  card:
    heading "Slow Tide"
    link "Listen", "https://example.com/listen"
```

Where HTML puts things between an opening and a closing tag, Takesie pushes them in by two spaces under a colon.

## Tags and pieces

| HTML | Takesie |
|---|---|
| `<h1>Hi</h1>` | `title "Hi"` |
| `<h2>Hi</h2>` | `heading "Hi"` |
| `<p>Hi</p>` | `text "Hi"` |
| `<small>Hi</small>` | `small "Hi"` |
| `<a href="...">Go</a>` | `link "Go", "https://..."` |
| `<img src="..." alt="A cover">` | `image "https://..." about "A cover"` |
| `<button>Save</button>` | `button "Save": ...` |
| `<input>` | `field "Name", name` |
| `<textarea>` | `field "Notes", notes lines 5` |
| `<input type="password">` | `field "Code", code secret` |
| `<input type="checkbox">` | `toggle "Loud", loud` |
| `<input type="range">` | `slider "Level", level, 0 to 10` |
| `<select>` | `choice "Size", size, ["S", "M"] menu` |
| `<progress>` | `meter done, total` |
| `<audio>`, `<video>` | `audio "https://..."`, `video "https://..."` |
| `<hr>` | `line` |
| `<div>` side by side | `row:` |
| `<div>` stacked | `column:` |
| `<div>` with a box | `card:` |
| a CSS grid | `grid across 3:` |
| `<!-- a note -->` | `// a note` |

## Styles and options

There's no style sheet. `look` sets the style for the whole app, and options go at the end of a line.

| CSS | Takesie |
|---|---|
| `color: coral` | `color "coral"` |
| `background: #ff6a4d` | `background "#ff6a4d"` |
| `font-size: 40px` | `size 40` |
| `font-weight: bold` | `bold` |
| `text-align: center` | `align "center"` |
| `width: 200px` | `width 200` |
| `gap: 24px` | `gap 24`, on a row, column, card or grid |
| `border-radius` | `look "clean" corners 20`, for the whole app |
| `font-family` | `look "clean" font "serif"`, for the whole app |
| a class you use again | a [part](parts.md#make-your-own-parts) |

You don't need to write anything for small screens. Text and pictures shrink to fit.

## What you can do now that HTML can't

Remember, count and choose, with nothing extra:

```takesie
takesie 1
shows = ["Halifax", "Toronto", "Sarnia"]
saved = []

screen "Shows":
  title "$(saved.length) saved"
  for show in shows:
    row:
      text show
      button "Saved" if show in saved else "Save" quiet:
        if show in saved: saved - show
        else: saved + show
  button "Undo" quiet: undo
```

- `for` draws the same piece for each item in a list.
- `if` works in the page itself.
- A button's own block says what it does.
- The page keeps itself up to date.

## What HTML does that Takesie doesn't

HTML has over a hundred tags and full control of every detail. Takesie has about twenty pieces and a few looks. Tables, forms that send, pages with their own addresses, and your own fonts aren't here yet. You also can't paste HTML or CSS into a program. The [roadmap](roadmap.md) says what's coming.
