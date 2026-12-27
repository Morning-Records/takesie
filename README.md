![Takesie. Build it. Break it. Take it back.](brand/header.png)

# Takesie is a coding language

**You write code in it, the way you write Python or HTML, and it makes apps and sites.** Its files end in `.takesie`, and its big idea is that everything can be taken back.

![Drawing: tapping a button takes a number from 2 to 5, then a Rewind bar brings it back to 2.](brand/demo.gif)

**[What is Takesie?](docs/what-is-takesie.md)** · **[First steps](docs/first-steps.md)** · **[Examples](examples/README.md)** · **[Use it with AI](docs/ai-setup.md)** · **[All the docs](docs/README.md)**

## What the code looks like

This is a whole program. It makes a page with a number, a button that adds to it, and an undo button that works.

```takesie
takesie 1
guests = 2

screen "Table":
  title "Book a table"
  text "$guests guests"
  button "One more": guests + 1
  button "Undo": undo
```

- `takesie 1` says which language this is, and which version.
- `guests = 2` makes a value, called a variable in most languages.
- `screen` holds what people see. Indenting shows what belongs to what, as in Python.
- `guests + 1` changes the value when someone taps, and the screen updates by itself.

## Is it like HTML, Python or JavaScript?

It's the same kind of thing: a language with its own words and its own rules. Each one is made for something different.

- **HTML** says what's on a web page. On its own it can't count, choose or remember, so pages add CSS for the look and JavaScript for the behavior.
- **Python** is for almost anything, such as data, AI, servers and scripts. It doesn't run in web pages by itself.
- **JavaScript** is the main language browsers run. **React** is a library for it that builds screens out of components.
- **Takesie** is only for apps and sites. What's on the page, how it looks and what it does are all in one language, and undo is built in.

Here's the same small thing in the others: a number, and a way to add one.

<details>
<summary><b>HTML and JavaScript</b></summary>

```html
<p id="guests">2 guests</p>
<button id="more">One more</button>

<script>
  let guests = 2
  document.getElementById("more").onclick = () => {
    guests += 1
    document.getElementById("guests").textContent = guests + " guests"
  }
</script>
```

</details>

<details>
<summary><b>React</b></summary>

```jsx
import { useState } from "react"

export default function Table() {
  const [guests, setGuests] = useState(2)
  return (
    <>
      <p>{guests} guests</p>
      <button onClick={() => setGuests(guests + 1)}>One more</button>
    </>
  )
}
```

</details>

<details>
<summary><b>Python, in a terminal</b></summary>

```python
guests = 2
while input("One more? (yes/no) ") == "yes":
    guests += 1
    print(guests, "guests")
```

</details>

Those languages do far more than Takesie does, and millions of people have used them for years. Takesie is new and small on purpose. [The full comparison](docs/what-is-takesie.md#next-to-other-languages) says when to pick which.

## Everything remembers

Every value keeps its past. `undo` takes back a whole tap, however many values it changed. `guests 1 ago` looks back, and `history(guests)` shows the lot.

## Make a part once, use it anywhere

![Drawing: a Counter part used twice, with 12 likes and 3 shares.](brand/component.png)

Each use keeps its own values. [Seventeen parts come ready-made](docs/parts.md#ready-made-parts), with a set for artist and music pages, and you can [read how they're written](parts).

## One word changes the look

![Drawing: the same app in the clean, dark and bright looks.](brand/looks.png)

## Your AI can learn it from one page

No AI has learned Takesie the way it has learned Python. That's fine, because there's one way to do each thing, and the whole language fits on [one page](docs/ai.md). Paste it into ChatGPT, Claude, Cursor or any other AI, then ask for the app you want. [How to set it up](docs/ai-setup.md).

Mistakes say which line, what's wrong and how to fix it:

```
Line 3: I don’t know what “scroe” is.

  3 | scroe + 1
      ^^^^^

Did you mean score?
```

## Try it

**Coming soon.** You'll write and run Takesie on its own website, on a phone or a computer, with nothing to install. It isn't open yet. For now, read the [guide](docs/guide.md) and the [examples](examples).

## Learn it

- **Never coded?** [First steps](docs/first-steps.md) starts from nothing.
- **Want to make something?** Build [an app](docs/build-an-app.md) or [an artist page](docs/build-an-artist-page.md), one step at a time.
- **Know another language?** Come from [Python](docs/from-python.md), [HTML](docs/from-html.md) or [React](docs/from-react.md).
- **Stuck on something?** Try the [cookbook](docs/cookbook.md), the [error guide](docs/errors.md) or the [questions](docs/faq.md).
- **Looking something up?** There's a [cheat sheet](docs/cheat-sheet.md), a [reference](docs/reference.md) and a [full spec with the grammar](docs/spec.md).
- **Using an AI?** Give it [one page](docs/ai.md), or [everything in one file](llms-full.txt).

[All the docs](docs/README.md) · [20 example programs](examples/README.md)

## Where it stands

**Version 0.1, early.** It runs, and every sample in these docs is tested. It isn't ready for important work yet: it can't send forms, load data from the internet or make phone apps. The [roadmap](docs/roadmap.md) says what's left.

## Help out

Ideas, mistakes in the docs and new examples are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md), or [AGENTS.md](AGENTS.md) if you're an AI. For a security problem, see [SECURITY.md](SECURITY.md). [CHANGELOG.md](CHANGELOG.md) lists what changed.

There's no license yet, so nothing here is free to copy or reuse. One is on its way.
