![Takesie. Build it. Break it. Take it back.](brand/header.png)

# Build it. Break it. Take it back.

Takesie is a small programming language for apps and sites, where everything can be taken back.

![Drawing: tapping a button takes a number from 2 to 5, then a Rewind bar brings it back to 2.](brand/demo.gif)

**[Guide](docs/guide.md)** · **[Examples](examples)** · **[Use it with AI](docs/ai-setup.md)** · **[Reference](docs/reference.md)** · **[Roadmap](docs/roadmap.md)**

## A whole app

```takesie
takesie 1
guests = 2

screen "Table":
  title "Book a table"
  text "$guests guests"
  button "One more": guests + 1
  button "Undo": undo
```

The button works, the screen keeps itself right, and Undo takes back the last tap. There's nothing to set up.

## Everything remembers

Every value keeps its past. `undo` takes back a whole tap, however many values it changed. `guests 1 ago` looks back, and `history(guests)` shows the lot.

## Make a part once, use it anywhere

![Drawing: a Counter part used twice, with 12 likes and 3 shares.](brand/component.png)

Each use keeps its own values. [Seventeen parts come ready-made](docs/parts.md#ready-made-parts), with a set for artist and music pages, and you can [read how they're written](parts).

## One word changes the look

![Drawing: the same app in the clean, dark and bright looks.](brand/looks.png)

## Your AI can learn it from one page

There's one way to do each thing, and the whole language fits on [one page](docs/ai.md). Paste it into ChatGPT, Claude, Cursor or any other AI, then ask for the app you want. [How to set it up](docs/ai-setup.md).

Mistakes say which line, what's wrong and how to fix it:

```
Line 3: I don’t know what “scroe” is.

  3 | scroe + 1
      ^^^^^

Did you mean score?
```

## Try it

**Coming soon.** You'll write and run Takesie on its own website, on a phone or a computer, with nothing to install. It isn't open yet. For now, read the [guide](docs/guide.md) and the [examples](examples).

## Read more

- [Guide](docs/guide.md): learn it in about ten minutes
- [Reference](docs/reference.md): look something up
- [Screens and parts](docs/parts.md): everything that goes on a screen
- [The language on one page](docs/ai.md): for your AI
- [How it works](docs/how-it-works.md): what happens when a program runs
- [Logos and pictures](brand/README.md): when to use which

## Where it stands

**Version 0.1, early.** It runs, and every sample in these docs is tested. It isn't ready for important work yet: it can't send forms, load data from the internet or make phone apps. The [roadmap](docs/roadmap.md) says what's left.

## Help out

Ideas, mistakes in the docs and new examples are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md), or [AGENTS.md](AGENTS.md) if you're an AI. For a security problem, see [SECURITY.md](SECURITY.md). [CHANGELOG.md](CHANGELOG.md) lists what changed.

There's no license yet, so nothing here is free to copy or reuse. One is on its way.
