<picture>
  <source media="(prefers-color-scheme: dark)" srcset="brand/logo-dark.svg">
  <img src="brand/logo-light.svg" alt="Takesie" width="210">
</picture>

# Build it. Break it. Take it back.

Takesie is a small programming language for making apps and websites. Every value remembers its past, so undo is part of the language.

**[Try Takesie →](https://takesie.dev/)** · [Learn the language](docs/guide.md) · [Examples](examples/README.md) · [Teach your AI](docs/ai.md)

> **Version 0.1 — early.** Takesie runs in your browser. It's still being built and isn't ready for important work.

![An illustration of taking a counter from 2 to 5, then rewinding to 2.](brand/demo.gif)

## Write the entire app in one file

```takesie
takesie 1
guests = 2

screen "Table":
  title "Book a table"
  text "$guests guests"
  button "One more": guests + 1
  button "Undo": undo
```

The first line tells Takesie which language version to use. A colon opens a block; the indented lines are what belongs to it.

Tap **One more**. The number changes. Tap **Undo**. The last tap is taken back, including every value it changed.

## A language with a memory

<img src="brand/rewind.png" alt="A value moves from 2, to 3, to 4, to 5, and undo brings it back to 4." width="600">

| Write | What it does |
| --- | --- |
| `guests + 1` | Change a value |
| `guests 1 ago` | Read its previous value |
| `history(guests)` | Read the values it has been |
| `undo` | Take back the last tap |
| `rewind guests` | Take the value back to where it started |

## Make your own parts

A part is a reusable piece of screen. Each use keeps its own values.

```takesie
takesie 1
part Counter(label, step = 1):
  count = 0
  button "$label: $count": count + step

screen "Home":
  Counter "Likes"
  Counter "Streams" step 100
```

<img src="brand/component.png" alt="A Counter part used twice, with separate values." width="600">

[Read the parts guide →](docs/parts.md)

## Whole websites

Create screens with their own addresses, a shared frame and menus. Takesie exports a folder of files with plain HTML for search engines. Add your own fonts and pictures.

[Build a website →](docs/websites.md) · [Read the site example →](examples/site.takesie)

## Check it before it goes live

- Notes point out definite mistakes before code runs.
- Tests press buttons, fill fields and check values.
- Forms check their own fields before a submit action can run.
- Calendar dates can be compared, changed, kept and undone.

[Read checks, forms, tests and dates →](docs/checks-tests-dates.md)

## Learn Takesie

| Start here | What to read |
| --- | --- |
| Never coded before | [First steps](docs/first-steps.md) |
| Already know a language | [Quick guide](docs/guide.md) · [From HTML](docs/from-html.md) · [From Python](docs/from-python.md) |
| Build something | [Build an app](docs/build-an-app.md) · [Build an artist page](docs/build-an-artist-page.md) |
| Look something up | [Reference](docs/reference.md) · [Language spec](docs/spec.md) · [Error guide](docs/errors.md) |
| Browse ready-made programs | [Examples](examples/README.md) |

## Use Takesie with your own AI

Give your AI the [one-page language guide](docs/ai.md), or the [complete reference in one file](llms-full.txt). Ask it for the app you want, then paste its Takesie program into the playground.

[AI setup](docs/ai-setup.md) · [AI examples](docs/ai-examples.md) · [AI mistakes](docs/ai-mistakes.md)

## Where it stands

Takesie is for apps and websites that run in the browser. Accounts, shared data, forms that send, internet data and App Store apps are not available yet.

[Roadmap](docs/roadmap.md) · [Changelog](CHANGELOG.md) · [Contribution guide](CONTRIBUTING.md) · [Security](SECURITY.md)

There's no license yet, so nothing here is free to copy or reuse. One is on its way.
