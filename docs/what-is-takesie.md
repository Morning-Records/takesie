# What is Takesie?

Takesie is a coding language. You write instructions in a text file, and they turn into an app or a site that people can use. HTML, Python and JavaScript are coding languages too, and Takesie has the same things that make them languages: its own words, its own grammar, and its own rules for what a program means.

- [What you can make](#what-you-can-make)
- [What a program looks like](#what-a-program-looks-like)
- [What makes it a language](#what-makes-it-a-language)
- [What's different about it](#whats-different-about-it)
- [Next to other languages](#next-to-other-languages)
- [The same app in each one](#the-same-app-in-each-one)
- [When to pick something else](#when-to-pick-something-else)

## What you can make

Small apps and one-page sites that run in a web browser, on a phone or a computer. For example a to-do list, a tip calculator, a quiz, a stopwatch, a booking page that adds up the price, or an artist page with songs and shows. There are [whole programs](../examples) to read and change.

It can also do sums and print lines of text without any screen, like a small Python script.

## What a program looks like

```takesie
takesie 1
// A tip calculator. Lines that start with two slashes are notes for people.
bill = 80
tip = 15
live total = bill + bill * tip / 100

screen "Tip":
  title "What do we owe?"
  field "Bill", bill
  slider "Tip %", tip, 0 to 30
  text money(total) size 48 bold
  button "Undo" quiet: undo
```

Read it from the top:

1. `takesie 1` says what language this is and which version. Every program starts with it.
2. `bill = 80` makes a value and gives it a name.
3. `live total` is worked out from the others, and stays right when they change.
4. `screen` starts a screen, and the lines pushed in under it are what's on it.
5. `field` and `slider` are linked to values. Move the slider and `tip` changes, so `total` does too.

## What makes it a language

Takesie isn't a website builder with a text box, and it isn't a set of shortcuts for another language. It has:

- **Values:** numbers, text, yes or no, lists, groups and nothing.
- **Choices and loops:** `if` and `else`, `for`, `while`, `repeat`.
- **Commands of your own,** which other languages call functions. They take inputs, give answers and can call themselves.
- **Parts of your own,** which React calls components.
- **Handling for mistakes:** `try` and `oops`.
- **A written grammar** and [rules for all of it](reference.md).

So you can write any calculation in it, not only pages. This one has no screen:

```takesie
takesie 1
fib(n) = n if n < 2 else fib(n - 1) + fib(n - 2)

isPrime(n):
  if n < 2: give no
  for i in 2 to floor(sqrt(n)):
    if n mod i is 0: give no
  give yes

say (1 to 10) making fib(it)
say (1 to 30) where isPrime(it)
```

It shows:

```text
[1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
[2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
```

Every language is built with another one. The usual Python is written in C, and Takesie is written in JavaScript. Your Takesie code is read and run by Takesie itself, and browsers show the result as a web page.

## What's different about it

**Everything remembers.** Every value keeps its past. `undo` takes back a whole tap, `score 1 ago` looks back, and `history(score)` lists everything it has been. In most languages you'd build that yourself.

```takesie
takesie 1
score = 10
score + 5
score * 2
say score, score 1 ago, history(score)
undo score
say score
```

It shows:

```text
30 15 [10, 15, 30]
15
```

**A line that starts with a name changes it.** `score + 5` is all you write. There's no `score = score + 5` or `score += 5`.

**The page and the program are one thing.** There's no separate file for the layout, the look and the behavior.

**It reads like words.** `is` compares, `yes` and `no` are yes and no, and counting starts at 1.

**It stops you early.** Names are checked before anything runs, and a mistake comes with its line and a fix.

## Next to other languages

| | Made for | Runs in |
|---|---|---|
| **HTML** | what's on a web page | browsers |
| **CSS** | how a page looks | browsers |
| **JavaScript** | what a page does, and servers | browsers, servers |
| **Python** | data, AI, servers, scripts | computers, servers |
| **Takesie** | small apps and sites | browsers |

**HTML** is a markup language. It describes headings, words, pictures and forms, and it's what every web page is made of in the end. It has no sums, choices or loops, which is why pages also use CSS and JavaScript. Takesie describes what's on the page and what it does together.

**Python** is a general language that's easy to read, with a huge set of libraries. Takesie borrows its indenting. Python programs usually run on your computer or a server, so to make a web page with it you'd normally add a framework such as Flask or Django.

**JavaScript** is the main language browsers run, and it can do anything a page can do. **React** isn't a language of its own. It's a library for JavaScript, where you build screens from components. Takesie's `part` does the same job, and its screens update by themselves in a similar way.

## The same app in each one

A number of guests, and a way to add one.

**Takesie**

```takesie
takesie 1
guests = 2

screen "Table":
  text "$guests guests"
  button "One more": guests + 1
```

**HTML and JavaScript**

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

**React**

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

**Python, in a terminal**

```python
guests = 2
while input("One more? (yes/no) ") == "yes":
    guests += 1
    print(guests, "guests")
```

To undo the last tap, the Takesie version needs one more line: `button "Undo": undo`. The others need code that stores the earlier values first.

## When to pick something else

Takesie is at version 0.1, and it's early. Pick another language when you need:

- people to sign in, or data shared between visitors
- to send forms, or load data from the internet
- a site with many pages that each have their own address. This is being built for Takesie now
- to work with files, or train AI
- a phone app from an app store
- something that has to be dependable today

The [roadmap](roadmap.md) says what's planned. To start, take the [first steps](first-steps.md), or the [quick guide](guide.md) if you already code. You can also give your AI [the language on one page](ai.md).
