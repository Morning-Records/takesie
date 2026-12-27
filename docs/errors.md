# When something goes wrong

Every mistake comes with the line, the exact spot, what went wrong and usually how to fix it. This page has the common ones, with the message as you'll see it.

```takesie wrong
takesie 1
score = 5
say scroe
```

```text
Line 3: I don’t know what “scroe” is.

  3 | say scroe
          ^^^^^

Did you mean score?
```

- **Line 3** is where it noticed. When that line looks right, look at the one above it.
- **The `^^^^^`** points at the exact spot.
- **The last line** is a suggestion. It's often right, and sometimes it's only a guess.

Many mistakes are found before anything runs: names it doesn't know, blocks that don't line up, options that don't exist. Others, such as dividing by zero, only show when that line runs. When a mistake happens after a tap, that tap stops and the rest of the app keeps working.

**Using an AI?** Copy the whole message back to it. It has everything the AI needs.

**Starting**

- [The first line is missing](#the-first-line-is-missing)
- [A line starts with a word from another language](#a-line-starts-with-a-word-from-another-language)
- [A line starts with text or a number](#a-line-starts-with-text-or-a-number)

**Blocks and spaces**

- [The colon is missing](#the-colon-is-missing)
- [Nothing is pushed in](#nothing-is-pushed-in)
- [A line is pushed in too far](#a-line-is-pushed-in-too-far)
- [A line lines up with nothing](#a-line-lines-up-with-nothing)

**Names**

- [A name it doesn't know](#a-name-it-doesnt-know)
- [A name used before it has a value](#a-name-used-before-it-has-a-value)
- [A name that only lives in a block](#a-name-that-only-lives-in-a-block)
- [One of the language's own words as a name](#one-of-the-languages-own-words-as-a-name)

**Text and numbers**

- [The quotes never close](#the-quotes-never-close)
- [Single quotes](#single-quotes)
- [Adding text and a number](#adding-text-and-a-number)
- [Text that looks like a number](#text-that-looks-like-a-number)
- [A comma in a big number](#a-comma-in-a-big-number)
- [Dividing by zero](#dividing-by-zero)

**Checks and changes**

- [`=` in a check](#-in-a-check)
- [A check that isn't yes or no](#a-check-that-isnt-yes-or-no)
- [A check with nothing to do](#a-check-with-nothing-to-do)
- [Adding with `+=` as in Python](#adding-with--as-in-python)
- [Changing a live value](#changing-a-live-value)

**Lists and groups**

- [An item that isn't there](#an-item-that-isnt-there)
- [A name a group doesn't have](#a-name-a-group-doesnt-have)
- [Round brackets for a list](#round-brackets-for-a-list)
- [Going through a number](#going-through-a-number)

**Commands**

- [The wrong number of inputs](#the-wrong-number-of-inputs)
- [A command that gives nothing](#a-command-that-gives-nothing)
- [A command that never stops](#a-command-that-never-stops)

**Screens and parts**

- [Changing a value while drawing](#changing-a-value-while-drawing)
- [`say` on a screen](#say-on-a-screen)
- [A piece outside a screen](#a-piece-outside-a-screen)
- [A button with nothing to do](#a-button-with-nothing-to-do)
- [A field without a value](#a-field-without-a-value)
- [An option it doesn't have](#an-option-it-doesnt-have)
- [A screen that isn't there](#a-screen-that-isnt-there)
- [A part that's missing an input](#a-part-thats-missing-an-input)

**And more**

- [Handle a mistake yourself](#handle-a-mistake-yourself)
- [It runs, but it does the wrong thing](#it-runs-but-it-does-the-wrong-thing)

## The first line is missing

```takesie wrong
say "Hello"
```

```text
Line 1: This program is missing its first line.

  1 | say "Hello"
      ^^^

Put this line at the very top:
takesie 1
```

Every program starts with `takesie 1`, on a line of its own.

## A line starts with a word from another language

```takesie wrong
takesie 1
print("Hello")
```

```text
Line 2: “print” isn’t a word Takesie knows.

  2 | print("Hello")
      ^^^^^

To show something write: say "hello"
```

Takesie has words of its own. It knows many words from other languages, such as `let`, `def`, `return` and `elif`, and says what to write in their place.

## A line starts with text or a number

```takesie wrong
takesie 1
"Hello"
```

```text
Line 2: A line can’t start with this text.

  2 | "Hello"
      ^^^^^^^

To show something write: say "Hello"
```

A line starts with something to do, or with a name that changes.

## The colon is missing

```takesie wrong
takesie 1
score = 5
if score > 3
  say "Good"
```

```text
Line 3: I expected a colon here.

  3 | if score > 3
                 ^

A colon starts what belongs to if.
```

Lines that start a block end with a colon: `if`, `else`, `for`, `while`, `repeat`, `button`, `screen`, `part` and the rest.

## Nothing is pushed in

```takesie wrong
takesie 1
if yes:
say "Hi"
```

```text
Line 2: There’s nothing inside this if.

  2 | if yes:
      ^^

Push the lines that belong to it in by two spaces.
```

The lines that belong to a block go under it, two spaces further in.

## A line is pushed in too far

```takesie wrong
takesie 1
if yes:
  say "One"
    say "Two"
```

```text
Line 4: This line is pushed in further than the one above it.

  4 |     say "Two"
          ^^^

Line it up with the line above, or end the line above with a colon.
```

Lines in the same block start at the same place.

## A line lines up with nothing

```takesie wrong
takesie 1
if yes:
    say "One"
  say "Two"
```

```text
Line 4: This line doesn’t line up with anything above it.

  4 |   say "Two"
        ^^^

Give it the same number of spaces as the block it belongs to.
```

Use two spaces for each step in, everywhere.

## A name it doesn't know

```takesie wrong
takesie 1
score = 5
scroe + 1
```

```text
Line 3: I don’t know what “scroe” is.

  3 | scroe + 1
      ^^^^^

Did you mean score?
```

Usually a spelling mistake. It suggests the closest name it knows.

## A name used before it has a value

```takesie wrong
takesie 1
say total
total = 5
```

```text
Line 2: “total” doesn’t have a value yet.

  2 | say total
          ^^^^^

It gets one on line 3, which hasn’t run yet. Move that line up.
```

Programs run from the top, so a value has to be made above the line that uses it. Commands and parts can go anywhere.

## A name that only lives in a block

```takesie wrong
takesie 1
if yes:
  word = "Hi"
say word
```

```text
Line 4: “word” only exists inside the block that makes it.

  4 | say word
          ^^^^

It’s made on line 3. To use it here, give it a starting value before that block.
```

A name made inside a block is gone when the block ends. Give it a value above the block first, and change it inside.

## One of the language's own words as a name

```takesie wrong
takesie 1
where = "Halifax"
```

```text
Line 2: A line can’t start with “where”.

  2 | where = "Halifax"
      ^^^^^

It’s one of Takesie’s own words, so it can’t be a name.
```

[The list](reference.md#words-you-cant-use-as-names) is short. Pick a longer name, such as `whereAt`.

## The quotes never close

```takesie wrong
takesie 1
say "Hello
```

```text
Line 2: This text never closes.

  2 | say "Hello
          ^^^^^^

Add a " where the text should stop.
```

Text starts and stops on the same line. For a new line inside text, write `\n`.

## Single quotes

```takesie wrong
takesie 1
say 'Hello'
```

```text
Line 2: I don’t know what ' means here.

  2 | say 'Hello'
          ^

Text goes in double quotes, like "hello".
```

Text always takes double quotes.

## Adding text and a number

```takesie wrong
takesie 1
score = 5
say "Score: " + score
```

```text
Line 3: I can’t add text and a number.

  3 | say "Score: " + score
          ^^^^^^^^^^^^^^^^^

To join them as text, put both inside quotes, like "Score: $score"
```

Put the value inside the text: `"Score: $score"`.

## Text that looks like a number

```takesie wrong
takesie 1
price = "20"
say price * 2
```

```text
Line 3: I can’t multiply text and a number.

  3 | say price * 2
          ^^^^^^^^^

The text looks like a number. Turn it into one with number(...).
```

Leave the quotes off, or turn it into a number with `number(price)`.

## A comma in a big number

```takesie wrong
takesie 1
plays = 1,200
```

```text
Line 2: I didn’t expect “,” here.

  2 | plays = 1,200
               ^

If this is one big number, leave the comma out, like 1000.
```

Write `1200`. To show the comma, use `commas(plays)`.

## Dividing by zero

```takesie wrong
takesie 1
songs = []
say 30 / songs.length
```

```text
Line 3: Nothing can be divided by 0.

  3 | say 30 / songs.length
          ^^^^^^^^^^^^^^^^^

Check the number after the / first.
```

Check first: `if songs.length > 0:`.

## `=` in a check

```takesie wrong
takesie 1
score = 5
if score = 5: say "Five"
```

```text
Line 3: I expected a colon here but found “=”.

  3 | if score = 5: say "Five"
               ^

To compare two values write is, like score is 5.
```

One `=` gives a value. To compare, write `is`.

## A check that isn't yes or no

```takesie wrong
takesie 1
songs = ["Ferry"]
if songs.length: say "Songs"
```

```text
Line 3: if needs a yes or no, and this is a number.

  3 | if songs.length: say "Songs"
         ^^^^^^^^^^^^
```

Say what you're checking: `if songs.length > 0:`.

## A check with nothing to do

```takesie wrong
takesie 1
score = 5
score is 5
```

```text
Line 3: This compares two values but doesn’t do anything with the answer.

  3 | score is 5
      ^^^^^^^^^^

To act on it write: if score is 5:
```

A check needs an `if` in front, or a name to keep the answer: `won = score is 5`.

## Adding with `+=` as in Python

```takesie wrong
takesie 1
score = 5
score += 1
```

```text
Line 3: There’s no += here.

  3 | score += 1
             ^

A line that starts with a name already changes it, so just write: score + 1
```

`score + 1` on a line of its own is enough.

## Changing a live value

```takesie wrong
takesie 1
price = 10
live total = price * 2
total = 50
```

```text
Line 4: “total” can’t be changed.

  4 | total = 50
      ^^^^^^^^^^

It’s live, so it works itself out from other values. Change those instead.
```

Change what it's worked out from, here `price`.

## An item that isn't there

```takesie wrong
takesie 1
songs = ["Ferry", "Slow Tide"]
say songs.3
```

```text
Line 3: songs doesn’t have that item.

  3 | say songs.3
          ^^^^^^^

It has 2 items, so there’s no number 3.
```

Counting starts at 1 and stops at `songs.length`. `get(songs, 3, "")` gives something else when the item is missing.

## A name a group doesn't have

```takesie wrong
takesie 1
song = (name: "Ferry", plays: 40)
say song.title
```

```text
Line 3: song has nothing called title.

  3 | say song.title
          ^^^^^^^^^^

It has name, plays.
```

Reading needs a name that's there. Setting a new one adds it: `song.title = "Ferry"`.

## Round brackets for a list

```takesie wrong
takesie 1
songs = ("Ferry", "Slow Tide")
```

```text
Line 2: A list goes in square brackets.

  2 | songs = ("Ferry", "Slow Tide")
                      ^

Like ["One", "Two"]
```

Lists take square brackets. Round ones are for groups, with a name for each value.

## Going through a number

```takesie wrong
takesie 1
for i in 5: say i
```

```text
Line 2: I can only go through a list, a group or text, and this is a number.

  2 | for i in 5: say i
               ^

To count write: for i in 1 to 5:
```

Count with `to`.

## The wrong number of inputs

```takesie wrong
takesie 1
double(n) = n * 2
say double(2, 3)
```

```text
Line 3: “double” takes 1 input, and this gives it 2.

  3 | say double(2, 3)
          ^^^^^^^^^^^^

They are: n.
```

Give the inputs in order. Ones with `=` can be left out.

## A command that gives nothing

```takesie wrong
takesie 1
total(a, b): a + b
say total(1, 2) + 1
```

```text
Line 3: I can’t add nothing and a number.

  3 | say total(1, 2) + 1
          ^^^^^^^^^^^^^^^

One of them is nothing. If it comes from a command, that command needs a give.
```

A block hands back an answer only with `give`: `give a + b`. The short form does it for you: `total(a, b) = a + b`.

## A command that never stops

```takesie wrong
takesie 1
count(n) = count(n + 1)
say count(1)
```

```text
Line 2: “count” keeps calling itself without stopping.

  2 | count(n) = count(n + 1)
                 ^^^^^^^^^^^^

Give it a way out, like an if that gives an answer without calling itself again.
(while running count, started on line 2)
(while running count, started on line 2)
(while running count, started on line 2)
(while running count, started on line 2)
(while running count, started on line 2)
```

A command that calls itself needs a case where it doesn't.

## Changing a value while drawing

```takesie wrong
takesie 1
visits = 0
screen "Home":
  visits + 1
  text visits
```

```text
Line 4: A screen can’t change “visits” while it’s being drawn.

  4 |   visits + 1
        ^^^^^^^^^^

Put the change in a button, a when or an every.
```

A screen only shows. Put changes in a `button`, `when`, `every` or command. To count visits, change the value above the screen.

## `say` on a screen

```takesie wrong
takesie 1
screen "Home":
  say "Hello"
```

```text
Line 3: say can’t be used while a screen is being drawn.

  3 |   say "Hello"
        ^^^^^^^^^^^

To put words on the screen write: text "hello"
```

On a screen, words go in `text`, `small`, `heading` or `title`.

## A piece outside a screen

```takesie wrong
takesie 1
text "Hello"
```

```text
Line 2: “text” belongs on a screen, and nothing is being drawn here.

  2 | text "Hello"
      ^^^^^^^^^^^^

Put it inside a screen or a part. To change what shows after a tap, change a value and use if on the screen.
```

Pieces go inside a `screen` or a `part`.

## A button with nothing to do

```takesie wrong
takesie 1
screen "Home":
  button "Save"
```

```text
Line 3: I expected a colon here.

  3 |   button "Save"
               ^^^^^^

A button needs something to do, like: button "Save": save()
```

A button needs a colon and something after it.

## A field without a value

```takesie wrong
takesie 1
screen "Home":
  field "Name", "Juno"
```

```text
Line 3: This has to be the name of a value that can change.

  3 |   field "Name", "Juno"
                      ^^^^^^

Make one first, like: name = ""
```

`field`, `toggle`, `slider` and `choice` are linked to a value with a name. Make it above the screen: `name = "Juno"`.

## An option it doesn't have

```takesie wrong
takesie 1
screen "Home":
  text "Hi" colour "red"
```

```text
Line 3: text has no option called colour.

  3 |   text "Hi" colour "red"
                  ^^^^^^

Did you mean color?
```

The options for each piece are in [screens and parts](parts.md#options).

## A screen that isn't there

```takesie wrong
takesie 1
screen "Home":
  button "Next": go "Song"
screen "Songs":
  text "Songs"
```

```text
Line 3: There’s no screen called “Song”.

  3 |   button "Next": go "Song"
                          ^^^^^^

Did you mean "Songs"?
```

The name after `go` has to match the screen's name.

## A part that's missing an input

```takesie wrong
takesie 1
part SongRow(name, plays):
  text "$name, $plays"
screen "Home":
  SongRow "Ferry"
```

```text
Line 5: SongRow needs plays.

  5 |   SongRow "Ferry"
        ^^^^^^^^^^^^^^^

Its inputs are: name, plays.
```

Give every input that has no `=`.

## Handle a mistake yourself

`try` runs a block, and `oops` says what to do if it fails. The name after `oops` holds the message.

```takesie
takesie 1
try:
  say number("abc")
oops why:
  say "That didn't work: $why"
```

It shows:

```text
That didn't work: “abc” isn’t a number.
```

`fail` makes a mistake of your own:

```takesie
takesie 1
book(guests):
  if guests > 8: fail "We only seat 8"
  give "Booked for $guests"

try: say book(12)
oops why: say why
```

It shows:

```text
We only seat 8
```

## It runs, but it does the wrong thing

There's no message, because every line is allowed. Things to try:

- **Look at the past.** `say history(score)` lists every value `score` has had, in order. The first wrong one tells you which change to look at.
- **Say things along the way.** Put `say` in a command to see what it's working with.
- **Check the order of an `else if`.** Only the first one that's true runs.
- **Check the brackets.** `2 + 3 * 4` is 14, and `(2 + 3) * 4` is 20.
- **Use undo.** Tap until it goes wrong, then undo one tap at a time.
