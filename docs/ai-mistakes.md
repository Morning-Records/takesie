# Mistakes AIs make in Takesie

For an AI that writes Takesie, and for people reading what it wrote. AIs know Python and JavaScript very well, so they slip into them. Each one here has the wrong version, the message it gives, and the right version.

Read [the language on one page](ai.md) first.

- [Leaving out the first line](#leaving-out-the-first-line)
- [Adding with `+=` as in Python](#adding-with--as-in-python)
- [Using `=` to compare](#using--to-compare)
- [Checking a value as if it were yes or no](#checking-a-value-as-if-it-were-yes-or-no)
- [Joining text and a number with `+` signs](#joining-text-and-a-number-with--signs)
- [Counting from 0](#counting-from-0)
- [Writing `return` or `print`](#writing-return-or-print)
- [Making a list with round brackets](#making-a-list-with-round-brackets)
- [Commas or `=` in options](#commas-or--in-options)
- [Changing a value while the screen draws](#changing-a-value-while-the-screen-draws)
- [Linking a field to text in quotes](#linking-a-field-to-text-in-quotes)
- [Changing a `live` value](#changing-a-live-value)
- [Making a name in a block and using it outside](#making-a-name-in-a-block-and-using-it-outside)
- [Naming the inputs of a command](#naming-the-inputs-of-a-command)
- [Breaking a line outside brackets](#breaking-a-line-outside-brackets)
- [Things that run but aren't what you meant](#things-that-run-but-arent-what-you-meant)
- [Things that don't exist](#things-that-dont-exist)
- [Before you answer](#before-you-answer)

## Leaving out the first line

Wrong:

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

Right:

```takesie
takesie 1
say "Hello"
```

Always write it, even in a small sample.

## Adding with `+=` as in Python

Wrong:

```takesie wrong
takesie 1
score = 0
score += 1
```

```text
Line 3: There’s no += here.

  3 | score += 1
             ^

A line that starts with a name already changes it, so just write: score + 1
```

Right:

```takesie
takesie 1
score = 0
score + 1
say score
```

A line that starts with a name and does a sum changes that name. The same goes for `-`, `*` and `/`, and there's no `++`.

## Using `=` to compare

Wrong:

```takesie wrong
takesie 1
name = "Juno"
if name = "Juno": say "Hi"
```

```text
Line 3: I expected a colon here but found “=”.

  3 | if name = "Juno": say "Hi"
              ^

To compare two values write is, like score is 5.
```

Right:

```takesie
takesie 1
name = "Juno"
if name is "Juno": say "Hi"
```

Write `is` and `is not`.

## Checking a value as if it were yes or no

Wrong:

```takesie wrong
takesie 1
songs = []
if not songs: say "Empty"
```

```text
Line 3: The word not needs a yes or no, and this is a list.

  3 | if not songs: say "Empty"
             ^^^^^
```

Right:

```takesie
takesie 1
songs = []
if songs.length is 0: say "Empty"
```

Numbers, text and lists are never yes or no. For text write `if name is "":`, and for a missing value `if found is nothing:`.

## Joining text and a number with `+` signs

Wrong:

```takesie wrong
takesie 1
count = 3
say "You have " + count + " songs"
```

```text
Line 3: I can’t add text and a number.

  3 | say "You have " + count + " songs"
          ^^^^^^^^^^^^^^^^^^^

To join them as text, put both inside quotes, like "Score: $score"
```

Right:

```takesie
takesie 1
count = 3
say "You have $count songs"
```

Two texts can be added. Text and a number can't.

## Counting from 0

Wrong:

```takesie wrong
takesie 1
songs = ["Slow Tide", "Ferry"]
say songs.0
```

```text
Line 3: songs doesn’t have that item.

  3 | say songs.0
          ^^^^^^^

It has 2 items, so there’s no number 0. Counting starts at 1.
```

Right:

```takesie
takesie 1
songs = ["Slow Tide", "Ferry"]
say songs.1, songs.last
for i in 1 to songs.length: say songs.(i)
```

The first item is 1, and `1 to 3` includes the 3. `songs.i` looks for something called i, so write `songs.(i)`.

## Writing `return` or `print`

Wrong:

```takesie wrong
takesie 1
double(n):
  return n * 2
say double(4)
```

```text
Line 3: “return” isn’t a word Takesie knows.

  3 |   return n * 2
        ^^^^^^

To hand back an answer write: give total
```

Right:

```takesie
takesie 1
double(n):
  give n * 2
say double(4)
```

It's `give` and `say`. Short ones fit on a line: `double(n) = n * 2`.

## Making a list with round brackets

Wrong:

```takesie wrong
takesie 1
sizes = ("S", "M")
```

```text
Line 2: A list goes in square brackets.

  2 | sizes = ("S", "M")
                  ^

Like ["One", "Two"]
```

Right:

```takesie
takesie 1
sizes = ["S", "M"]
shirt = (size: "M", price: 30)
say sizes, shirt.price
```

Square brackets make lists. Round ones make groups, and every value in a group has a name.

## Commas or `=` in options

Wrong:

```takesie wrong
takesie 1
screen "Home":
  text "Hi", size = 40
```

```text
Line 3: I didn’t expect “=” here.

  3 |   text "Hi", size = 40
                        ^

Options go at the end of the line, like size 40 color "coral".
```

Right:

```takesie
takesie 1
screen "Home":
  text "Hi" size 40 color "coral" bold
```

Inputs come first, with commas between them. Options follow with nothing between.

## Changing a value while the screen draws

Wrong:

```takesie wrong
takesie 1
total = 0
screen "Home":
  for n in [1, 2, 3]: total + n
  text total
```

```text
Line 4: A screen can’t change “total” while it’s being drawn.

  4 |   for n in [1, 2, 3]: total + n
                            ^^^^^^^^^

Put the change in a button, a when or an every.
```

Right:

```takesie
takesie 1
live total = sum([1, 2, 3])
screen "Home":
  text total
```

A screen only shows. Work things out with `live` or a command, and change things in a button, `when` or `every`.

## Linking a field to text in quotes

Wrong:

```takesie wrong
takesie 1
screen "Home":
  field "Name", ""
```

```text
Line 3: This has to be the name of a value that can change.

  3 |   field "Name", ""
                      ^^

Make one first, like: name = ""
```

Right:

```takesie
takesie 1
name = ""
screen "Home":
  field "Name", name
```

`field`, `toggle`, `slider` and `choice` need the name of a value, made above the screen.

## Changing a `live` value

Wrong:

```takesie wrong
takesie 1
price = 10
live total = price * 2
screen "Home":
  button "Reset": total = 0
```

```text
Line 5: “total” can’t be changed.

  5 |   button "Reset": total = 0
                        ^^^^^^^^^

It’s live, so it works itself out from other values. Change those instead.
```

Right:

```takesie
takesie 1
price = 10
live total = price * 2
screen "Home":
  text total
  button "Reset": price = 0
```

Change what it's worked out from.

## Making a name in a block and using it outside

Wrong:

```takesie wrong
takesie 1
score = 9
if score > 5: word = "Good"
else: word = "Hm"
say word
```

```text
Line 5: “word” only exists inside the block that makes it.

  5 | say word
          ^^^^

It’s made on line 4. To use it here, give it a starting value before that block.
```

Right:

```takesie
takesie 1
score = 9
word = "Good" if score > 5 else "Hm"
say word
```

A new name lives in its block. Choose in one line, or give it a value above the `if`.

## Naming the inputs of a command

Wrong:

```takesie wrong
takesie 1
area(w, h) = w * h
say area(w: 2, h: 3)
```

```text
Line 3: Inputs to a command don’t take names.

  3 | say area(w: 2, h: 3)
               ^
```

Right:

```takesie
takesie 1
area(w, h) = w * h
say area(2, 3)
```

Commands take inputs in order. Only parts take them by name, as options: `Counter "Likes" step 10`.

## Breaking a line outside brackets

Wrong:

```takesie wrong
takesie 1
a = 1
b = 2
if a is 1 and
  b is 2: say "Both"
```

```text
Line 4: Something is missing after “and”. I found the end of the line instead of a value.

  4 | if a is 1 and
                ^^^

A value is a number, "some text", a name, yes, no or a list.
```

Right:

```takesie
takesie 1
a = 1
b = 2
if (a is 1 and
  b is 2): say "Both"
```

A line can only break inside `( )` or `[ ]`.

## Things that run but aren't what you meant

These give no message, so watch for them.

- **`songs - 1` doesn't remove the first song.** It takes out an item that is the number 1. Write `remove songs.1`.
- **`total = price * count` doesn't update itself.** It's worked out once. Write `live total = price * count`.
- **`songs where it.plays > 5` on a line of its own changes `songs`.** To only look, use it in a value: `popular = songs where it.plays > 5`, or loop with `for song in songs where song.plays > 5:`.
- **`copies("-", 3)` is a list.** For one text write `join(copies("-", 3), "")`.
- **`"a" is "A"` is no,** but `"Apple" has "app"` is yes. `is` minds capitals, `has` doesn't.
- **`(Food: 1)` holds the name `food`.** Names in a group lose their capitals. When people will see them, use quotes: `("Food": 1)`.
- **A part that keeps values of its own in a `for` needs a `key`** when items can move or be removed. Without one, the values stay with the position.
- **A field linked to `0` only takes numbers.** For words, start with `""`.

## Things that don't exist

Don't write these, and tell the person when they ask for one. [The roadmap](roadmap.md) has what's planned.

- `import`, packages, modules, or more than one file
- `fetch`, or loading data from the internet
- forms that send, email, sign-in, accounts, databases, payments
- data shared between visitors. `keep` is only on one device
- HTML, CSS or JavaScript inside a program
- a web address for each screen
- animations, tables, drag and drop, pop-ups, keyboard shortcuts
- an install command, a package or a command line tool for people to use

## Before you answer

1. Is the first line `takesie 1`?
2. Does every `if`, `else`, `for`, `button`, `screen` and `part` line have its colon, with two spaces in for what's inside?
3. Do all changes happen in a `button`, `when`, `every` or command, and none straight in a `screen` or `part`?
4. Does every name have a value above the first line that reads it?
5. Is everything a person can change linked to a name?
6. Is there an `undo` button? It costs one line, and people like it.
7. Did you give the whole program, and say what it can't do?
