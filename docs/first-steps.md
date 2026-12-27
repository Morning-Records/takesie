# First steps: your first code

This page is for someone who has never written code. You don't need to know any maths.

- [What code is](#what-code-is)
- [1. Make the computer say something](#1-make-the-computer-say-something)
- [2. Give something a name](#2-give-something-a-name)
- [3. Change it](#3-change-it)
- [4. Take it back](#4-take-it-back)
- [5. Make a mistake on purpose](#5-make-a-mistake-on-purpose)
- [6. Make a decision](#6-make-a-decision)
- [7. Do something many times](#7-do-something-many-times)
- [8. Make a screen](#8-make-a-screen)
- [9. Make it do something](#9-make-it-do-something)
- [What next](#what-next)

## What code is

Code is a list of instructions, written so a computer can follow them exactly. A **coding language** is the set of words and rules you write them in. Takesie is one. HTML, Python and JavaScript are others.

A finished list of instructions is called a **program**. The computer reads it from the top, one line at a time.

You write and run Takesie on its website, on a phone or a computer, with nothing to install. It isn't open yet. Until then you can read along, because every program here shows what comes out of it.

## 1. Make the computer say something

```takesie
takesie 1
say "Hello"
say "My name is Juno"
```

It shows:

```text
Hello
My name is Juno
```

The first line, `takesie 1`, tells the computer which language this is. Every program starts with it.

`say` means "show this". The words go in double quotes, so the computer knows where they start and stop. Words in quotes are called **text**.

**Try this:** change `Juno` to your name, and add a third line that says something else.

## 2. Give something a name

```takesie
takesie 1
name = "Juno"
age = 24
say "$name is $age"
say "In ten years: $(age + 10)"
```

It shows:

```text
Juno is 24
In ten years: 34
```

`name = "Juno"` keeps the text under the name `name`. From then on you can use the name in place of the text. Other languages call this a **variable**.

Inside quotes, a dollar sign puts a value into the words. Use `$name` for a value, and `$( )` to work something out first.

Numbers don't need quotes. `24` is a number you can do sums with, and `"24"` is just two characters.

**Try this:** make a value called `city`, and say a sentence that uses all three.

## 3. Change it

```takesie
takesie 1
coins = 10
coins + 5
coins * 2
coins - 1
say coins
```

It shows:

```text
29
```

A line that starts with a name and does a sum changes that name. So `coins + 5` makes `coins` 15, `coins * 2` makes it 30, and `coins - 1` makes it 29. The star means multiply, and `/` means divide.

## 4. Take it back

Takesie remembers everything a value has been. Most languages forget.

```takesie
takesie 1
coins = 10
coins + 5
coins * 2
say history(coins)
undo coins
say coins
```

It shows:

```text
[10, 15, 30]
15
```

`history(coins)` shows the whole past, oldest first. `undo coins` goes back one step.

## 5. Make a mistake on purpose

Everyone who writes code makes mistakes all day. The skill is reading the message. This program spells `coins` wrong:

```takesie wrong
takesie 1
coins = 10
say cions
```

```text
Line 3: I don’t know what “cions” is.

  3 | say cions
          ^^^^^

Did you mean coins?
```

The message has the line, the exact spot, and a guess at the fix. Nothing is broken. Fix the word and run it again.

## 6. Make a decision

```takesie
takesie 1
age = 24
if age >= 19:
  say "Come in"
  say "The bar is on the left"
else:
  say "Sorry, not tonight"
```

It shows:

```text
Come in
The bar is on the left
```

`if` checks something. When it's true, the lines under it run. When it isn't, the lines under `else` run.

Two things to notice:

- The line ends with a **colon**. It means "here's what belongs to this".
- The lines that belong to it are **pushed in by two spaces**. That's how the computer knows where the block stops.

To check whether two things are the same, write `is`: `if name is "Juno":`. You can also use `<`, `>`, `<=` (at most), `>=` (at least) and `is not`.

**Try this:** what does it say when `age` is 19? And 18?

## 7. Do something many times

A **list** holds several things in order. `for` goes through them one at a time.

```takesie
takesie 1
songs = ["Slow Tide", "Paper Moon", "Northbound"]
say "There are $(songs.length) songs"
for song in songs:
  say "Now playing $song"
```

It shows:

```text
There are 3 songs
Now playing Slow Tide
Now playing Paper Moon
Now playing Northbound
```

The first time round, `song` is `"Slow Tide"`. The next time it's `"Paper Moon"`. You choose the name after `for`.

`songs + "Low Light"` on a line of its own adds one more to the end.

## 8. Make a screen

So far everything came out as lines of text. A `screen` makes a page.

```takesie
takesie 1
screen "Home":
  title "Paper Moon"
  text "A song by Juno Vale"
  link "Listen", "https://example.com/listen"
```

`title`, `text` and `link` are pieces that go on a screen. There are about twenty, and they're all in [screens and parts](parts.md).

## 9. Make it do something

```takesie
takesie 1
likes = 0

screen "Home":
  title "Paper Moon"
  text "$likes likes"
  button "Like": likes + 1
  button "Undo" quiet: undo
  if likes >= 10: text "People love this one"
```

This is a real app. Here's how to read it:

- `likes = 0` is a value, as before. It sits above the screen, at the left edge.
- `button "Like":` makes a button. What's after the colon happens when someone taps it.
- `likes + 1` changes the value. You don't tell the screen to update. It does that by itself.
- `undo` on its own takes back the last tap.
- `if` works on a screen too. The last line only shows once there are ten likes.

**Try this:** add a second button that adds 5. Then add `look "dark"` on the line under `takesie 1`.

## What next

You now know values, sums, decisions, lists, screens and buttons. That's most of what programs are made of, in any language.

- [Build a set list planner](build-an-app.md): a useful app, one step at a time
- [Build an artist page](build-an-artist-page.md): a page with songs, shows and links
- [Cheat sheet](cheat-sheet.md): everything on one page, to keep open
- [Glossary](glossary.md): what the words mean
