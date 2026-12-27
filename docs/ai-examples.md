# From a request to a program

What someone might ask, and a good answer in Takesie. It's for AIs to learn the style from, and for people to see what to ask for. Every program is whole and runs.

- ["Make me a tip calculator"](#make-me-a-tip-calculator)
- ["A to-do list that saves"](#a-to-do-list-that-saves)
- ["A quiz about my band"](#a-quiz-about-my-band)
- ["A countdown to my release"](#a-countdown-to-my-release)
- ["Something to split chores"](#something-to-split-chores)
- ["A dice roller for game night"](#a-dice-roller-for-game-night)
- ["A budget tracker"](#a-budget-tracker)
- ["A menu for my café"](#a-menu-for-my-café)
- ["A breathing exercise"](#a-breathing-exercise)
- ["Work out what I need on the final exam"](#work-out-what-i-need-on-the-final-exam)
- ["A login page"](#a-login-page)
- ["Sort these numbers without using sorted"](#sort-these-numbers-without-using-sorted)
- [What makes these good answers](#what-makes-these-good-answers)

## "Make me a tip calculator"

```takesie
takesie 1
bill = 50
tip = 15
people = 1
live each = bill * (1 + tip / 100) / people

screen "Tip":
  title "$(money(each)) each"
  field "Bill", bill
  slider "Tip %", tip, 0 to 30
  Stepper "People", people least 1 most 20
  button "Undo" quiet: undo
```

**Why like this:** the answer is `live`, so there's no Calculate button. `bill` starts as a number, so the field only takes numbers.

## "A to-do list that saves"

```takesie
takesie 1
keep tasks = []
draft = ""

addTask():
  if trim(draft) is "": give
  tasks + (text: trim(draft), done: no)
  draft = ""

screen "To do":
  title "$(length(tasks where not it.done)) to do"
  row:
    field "New task", draft
    button "Add": addTask()
  for task in tasks:
    row:
      toggle task.text, task.done
      button "×" quiet: remove task
  if tasks.length is 0: Empty "Nothing to do."
  button "Undo" quiet: undo
```

**Why like this:** `keep` saves the list on their device. The toggle is linked straight to the item. The empty list has words of its own.

## "A quiz about my band"

```takesie
takesie 1
// Change the questions to yours. right is the number of the right answer.
questions = [
  (ask: "Where did we play our first show?", answers: ["A garage", "A church", "A boat"], right: 3),
  (ask: "Who sings on Paper Moon?", answers: ["Juno", "Kit", "Sol"], right: 1),
]
number = 1
score = 0
live question = questions.(number)

answer(i):
  if i is question.right: score + 1
  if number < questions.length: number + 1
  else: go "Score"

screen "Quiz":
  small "Question $number of $(questions.length)"
  title question.ask
  for words, i in question.answers:
    button words quiet width 320: answer(i)

screen "Score":
  title "$score out of $(questions.length)"
  button "Play again":
    rewind number
    rewind score
    go "Quiz"
```

**Why like this:** the questions are a list, so the person can add more without touching anything else. The note says how.

## "A countdown to my release"

```takesie
takesie 1
look "dark" accent "hotpink"

screen "Northbound":
  title "Northbound"
  image "" about "Northbound cover"
  Countdown "Northbound", "2030-06-14"
  link "Save it for later", "https://example.com/northbound"
```

**Why like this:** `Countdown` is ready-made and handles the day itself and the days after. Say which date and links are stand-ins.

## "Something to split chores"

```takesie
takesie 1
people = ["Juno", "Kit", "Sol"]
chores = ["Dishes", "Bins", "Vacuum", "Laundry"]
order = people

screen "Chores":
  title "This week"
  for chore, i in chores:
    row:
      text chore bold
      text order.((i - 1) mod order.length + 1) align "right"
  button "Shuffle": order = shuffle(people)
  button "Undo" quiet: undo
```

**Why like this:** `mod` goes round the people again when there are more chores than people. Counting starts at 1, so take 1 off first and add it back after.

## "A dice roller for game night"

```takesie
takesie 1
sides = 6
count = 2
rolls = []

screen "Dice":
  if rolls.length > 0: title "$(sum(rolls))"
  else: title "Ready?"
  text join(rolls, " + ") size 24
  choice "Sides", sides, [4, 6, 8, 10, 12, 20]
  Stepper "Dice", count least 1 most 10
  button "Roll": rolls = (1 to count) making random(1, sides)
```

**Why like this:** `(1 to count) making random(1, sides)` rolls once for each die.

## "A budget tracker"

```takesie
takesie 1
keep entries = []
name = ""
amount = 0
way = "Out"
live left = sum(entries making (it.amount if it.cameIn else 0 - it.amount))

add():
  if trim(name) is "" or amount <= 0: give
  entries + (name: trim(name), amount: amount, cameIn: way is "In")
  name = ""
  amount = 0

screen "Budget":
  title money(left)
  card:
    choice "Money", way, ["In", "Out"]
    field "What for", name
    field "How much", amount
    button "Add": add()
  for entry in entries:
    row:
      text entry.name
      text money(entry.amount if entry.cameIn else 0 - entry.amount) align "right" bold
      button "×" quiet: remove entry
  button "Undo" quiet: undo
```

**Why like this:** `in` is one of the language's own words, so it can't be a name.

## "A menu for my café"

```takesie
takesie 1
look "clean" accent "seagreen" font "serif"
menu = (
  "Drinks": [(name: "Flat white", price: 4.5), (name: "Mint tea", price: 3)],
  "Food": [(name: "Toast", price: 5), (name: "Soup", price: 8.5)],
)
tab = "Drinks"

screen "Menu":
  title "Harbour Café"
  Tabs tab, keys(menu)
  for item in menu.(tab):
    row:
      text item.name bold
      text money(item.price) align "right"
  line
  link "Call us", "tel:+15555550100"
```

**Why like this:** the tabs come from the menu itself, so a new section shows up by itself. `menu.(tab)` uses the value of `tab` as the name. The names are in quotes because plain names in a group lose their capitals.

## "A breathing exercise"

```takesie
takesie 1
look "dark"
steps = [(say: "Breathe in", time: 4), (say: "Hold", time: 4), (say: "Breathe out", time: 6)]
step = 1
left = steps.1.time
running = no

every 1:
  if running:
    left - 1
    if left is 0:
      step = step mod steps.length + 1
      left = steps.(step).time

screen "Breathe":
  title steps.(step).say align "center"
  text left size 96 bold align "center"
  meter left, steps.(step).time
  button "Stop" if running else "Start" align "center": running = not running
```

**Why like this:** the steps are a list, so the times are easy to change. `step mod 3 + 1` goes 1, 2, 3, then back to 1.

## "Work out what I need on the final exam"

```takesie
takesie 1
now = 72
goal = 80
worth = 40
live need = (goal - now * (100 - worth) / 100) / (worth / 100)

screen "Final":
  if need <= 0: title "You've already got it"
  else if need > 100: title "Not possible, sorry"
  else: title "You need $(ceiling(need))%"
  slider "My grade now", now, 0 to 100
  slider "The grade I want", goal, 0 to 100
  slider "The final is worth, %", worth, 5 to 100 step 5
```

**Why like this:** it covers the two odd cases as well as the ordinary one.

## "A login page"

Takesie can't sign people in, so say so first, then offer what it can do. A good answer:

> Takesie can't do accounts or logins yet. If you want the app to greet people by name on their own device, this does that. It isn't secure, so don't put anything private behind it.

```takesie
takesie 1
keep name = ""
draft = ""

screen "Hello":
  if name is "":
    title "What's your name?"
    field "Name", draft
    button "Save": name = trim(draft)
  else:
    title "Hi $name"
    button "That's not me" quiet: name = ""
```

**Why like this:** never make a page that looks like a login but isn't one.

## "Sort these numbers without using sorted"

```takesie
takesie 1
sortUp(list):
  if list.length < 2: give list
  middle = list.1
  rest = slice(list, 2, list.length)
  give sortUp(rest where it < middle) + [middle] + sortUp(rest where it >= middle)

say sortUp([5, 3, 8, 1, 9, 2])
```

It shows:

```text
[1, 2, 3, 5, 8, 9]
```

**Why like this:** there's no screen to show, so `say` is enough.

## What makes these good answers

- The whole program, starting with `takesie 1`.
- Things to change, such as songs and questions, at the top in a list.
- `live` for anything worked out, in place of a button that works it out.
- An `undo` button wherever people change things.
- Words for when a list is empty.
- An honest line about what can't be done, before the code.
- Made-up names, dates and links pointed out, so nobody publishes them by accident.
