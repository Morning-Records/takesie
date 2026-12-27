<picture>
  <source media="(prefers-color-scheme: dark)" srcset="brand/logo-dark.svg">
  <img src="brand/logo-light.svg" alt="Takesie" width="210">
</picture>

# Takesie

**A programming language for building web apps and websites with built-in undo, reactive state, reusable UI parts, and portable HTML export.**

Takesie programs describe the interface, its appearance and its behavior together. Values remember their past; applications can undo a tap or return to an earlier state without implementing their own history system.

[**Open the playground →**](https://takesie.dev/playground/) · [Language reference](docs/reference.md) · [Examples](examples/README.md) · [AI guide](https://takesie.dev/llms-full.txt)

> **Version 0.1 — early.** The browser playground is available. Takesie is not yet ready for important production work.

<img src="brand/time-machine.png" alt="Takesie's live homepage with an interactive value history demonstration." width="900">

## A complete Takesie program

```takesie
takesie 1
guests = 2

screen "Table":
  title "Book a table"
  text "$guests guests"
  button "One more": guests + 1
  button "Undo": undo
```

Save the code as a `.takesie` file, or paste it into the browser playground. The first line is mandatory: a program without `takesie 1` is rejected. The number identifies the language version.

<img src="brand/playground-rewind.gif" alt="Recording of the actual Takesie playground: add guests, undo a tap and rewind to the beginning." width="900">

## Language at a glance

| Area | Takesie |
| --- | --- |
| Source | `.takesie` files; indented blocks opened by a colon |
| Values | Numbers, text, yes/no, lists, groups, calendar dates, commands and nothing |
| Assignment | `score = 0`; standalone `score + 1` changes its value |
| Conditions | `if score is 3:`; strict yes/no, not truthiness |
| Loops | `for song in songs:`, `repeat`, `while`, `forever`; empty-list `else` |
| Collections | Lists start at 1; groups have named values; `where`, `making`, `sorted` |
| Commands | Your own commands take inputs and return with `give` |
| Reactive state | `live` recalculates a derived value when its inputs change; `when` and `every` run actions |
| Local persistence | `keep` saves values on the visitor's device |
| UI | `screen`, parts, buttons, two-way bound fields, layout, menus, media and themes |
| Dates | `date("2028-02-29")`, `today()`; day arithmetic, comparison and history |
| Errors | Line, explanation and a suggested fix; early notes for definite mistakes |
| Export | A self-contained app HTML file, or a static website folder with pages and assets |

[Full grammar and specification →](docs/spec.md)

## Undo is a language feature

```takesie
takesie 1
score = 10
score + 5
score * 2
say score, score 1 ago, history(score)
undo score
say score
```

Output:

```text
30 15 [10, 15, 30]
15
```

| Operation | Behavior |
| --- | --- |
| `undo` | Takes back the entire last tap, even if several values changed |
| `undo score` | Steps a named value back one change |
| `rewind score` | Resets a value to its starting point |
| `score 1 ago` | Reads an earlier value without changing the present |
| `history(score)` | Returns the recorded values |

Derived values stay up to date as their inputs change. The playground's rewind control lets you inspect earlier app states and carry on from there.

## Reusable, stateful UI parts

```takesie
takesie 1
part Counter(label, step = 1):
  count = 0
  button "$label: $count": count + step

screen "Home":
  Counter "Likes"
  Counter "Streams" step 100
```

Each instance has its own state. Parts also support linked inputs, nested content, and keys for repeated items. [Seventeen ready-made parts](docs/parts.md#ready-made-parts) include everyday controls and pieces for music and artist pages.

## Websites and export

Takesie can generate multiple pages with distinct addresses, a shared frame, menus, custom fonts and pictures. Exported websites include plain HTML for search engines, per-page titles and descriptions, and a folder of files that can be put online with a static host.

- [Whole websites guide](docs/websites.md)
- [Complete website program](examples/site.takesie)
- [Screens, layouts and custom parts](docs/parts.md)

## Validation, tests and dates

A form checks required fields, email-shaped values and custom yes/no conditions. Submit actions stay disabled until their form is valid. No information is sent to a server automatically.

```takesie
takesie 1
address = ""
done = no
screen "Contact":
  form:
    field "Email", address required email
    submit "Save": done = yes
  if done: text "Saved"
test "Contact":
  fill "Email", "hello@example.com"
  press "Save"
  expect done is yes
```

<img src="brand/validated-form.png" width="900" alt="Actual Takesie editor showing a checked email field and a test program.">

<img src="brand/test-result.png" width="900" alt="Actual Takesie playground test result: Passed: Contact.">

Each test starts an isolated app and presses or fills the same controls a visitor uses. Tests report failures with a line and explanation. Dates are real calendar days, so you can add whole days and calculate date differences.

[Checks, forms, tests and dates →](docs/checks-tests-dates.md)

## Teach an AI to write Takesie

An AI can study Takesie's actual grammar, examples, error messages and supported parts before writing real Takesie code.

| Resource | URL |
| --- | --- |
| Short AI guide | [takesie.dev/docs/ai/](https://takesie.dev/docs/ai/) |
| AI discovery index | [takesie.dev/llms.txt](https://takesie.dev/llms.txt) |
| Complete machine-readable reference | [takesie.dev/llms-full.txt](https://takesie.dev/llms-full.txt) |
| Example projects | [examples/](examples/README.md) |
| Mistakes to avoid | [AI mistakes](docs/ai-mistakes.md) |

## Learn and explore

[First steps](docs/first-steps.md) · [Quick guide](docs/guide.md) · [Build an app](docs/build-an-app.md) · [Build an artist page](docs/build-an-artist-page.md) · [From HTML](docs/from-html.md) · [From Python](docs/from-python.md) · [From React](docs/from-react.md)

[Language reference](docs/reference.md) · [Specification](docs/spec.md) · [Cookbook](docs/cookbook.md) · [Cheat sheet](docs/cheat-sheet.md) · [Error guide](docs/errors.md)

## Limitations and roadmap

Takesie currently uses single-file source programs. It does not have shared multi-visitor data, login, internet data fetching, form submission to a server, or native App Store apps. Larger multi-file projects, backend development and richer developer tools are future work, not features of this version.

[Roadmap](docs/roadmap.md) · [Changelog](CHANGELOG.md) · [Contribution guide](CONTRIBUTING.md) · [Security](SECURITY.md)

There's no license yet, so nothing here is free to copy or reuse. One is on its way.
