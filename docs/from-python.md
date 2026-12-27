# Coming from Python

You'll recognize a lot: indenting shows blocks, and lines end with a colon. This page is the differences.

- [The same thing in both](#the-same-thing-in-both)
- [What will surprise you](#what-will-surprise-you)
- [A program in both](#a-program-in-both)
- [What isn't there](#what-isnt-there)

## The same thing in both

| Python | Takesie |
|---|---|
| `# a note` | `// a note` |
| `print(x)` | `say x` |
| `x = 5` | `x = 5` |
| `x += 1` | `x + 1` |
| `x == 5`, `x != 5` | `x is 5`, `x is not 5` |
| `True`, `False`, `None` | `yes`, `no`, `nothing` |
| `f"Hi {name}"` | `"Hi $name"` |
| `f"{a + b}"` | `"$(a + b)"` |
| `elif` | `else if` |
| `for x in items:` | `for x in items:` |
| `for i, x in enumerate(items, 1):` | `for x, i in items:` |
| `for i in range(1, 11):` | `for i in 1 to 10:` |
| `break`, `continue` | `stop`, `skip` |
| `def f(a, b=1):` | `f(a, b = 1):` |
| `return x` | `give x` |
| `lambda n: n * 2` | `double(n) = n * 2` |
| `items.append(x)` | `items + x` |
| `items[0]`, `items[-1]` | `items.1`, `items.last` |
| `len(items)` | `items.length` |
| `[f(x) for x in items if x > 2]` | `items where it > 2 making f(it)` |
| `sorted(items, key=..., reverse=True)` | `items sorted by it.plays down` |
| `{"name": "Juno"}` | `(name: "Juno")` |
| `d["name"]`, `d.get("name", "")` | `d.name`, `get(d, "name", "")` |
| `7 % 2`, `2 ** 8` | `7 mod 2`, `2 ^ 8` |
| `try:` `except E as e:` | `try:` `oops e:` |
| `raise ValueError("no")` | `fail "no"` |
| `input("Name? ")` | `ask("Name?")` |

## What will surprise you

**A sum on a line of its own changes the value.** In Python `score + 1` does nothing you can see. Here it adds 1 to `score`.

**Counting starts at 1,** and ranges include the end. `1 to 3` is 1, 2, 3.

**There's no truthiness.** `if items:` is a mistake. Write `if items.length > 0:`.

**Assigning copies.** After `b = a`, changing `b` never changes `a`, even for lists.

```takesie
takesie 1
a = [1, 2]
b = a
b + 3
say a, b
```

It shows:

```text
[1, 2] [1, 2, 3]
```

**Loops can change the list.** Changing the item in a `for` changes the real one, and `remove` is safe while you loop.

```takesie
takesie 1
songs = [(name: "Slow Tide", plays: 5), (name: "Ferry", plays: 900)]
for song in songs:
  song.plays + 1
  if song.plays < 10: remove song
say songs
```

It shows:

```text
[(name: "Ferry", plays: 901)]
```

**Commands can change values outside them,** with no `global`. Their inputs are copies.

**Capitals don't matter.** `Score` and `score` are the same name.

**`/` always gives an exact answer,** as in Python 3. Use `floor(a / b)` for whole numbers.

## A program in both

Python:

```python
songs = [("Slow Tide", 1200), ("Paper Moon", 860), ("Northbound", 2300)]

def best(items, count):
    return sorted(items, key=lambda s: s[1], reverse=True)[:count]

for i, (name, plays) in enumerate(best(songs, 2), 1):
    print(f"{i}. {name}, {plays:,} plays")
```

Takesie:

```takesie
takesie 1
songs = [
  (name: "Slow Tide", plays: 1200),
  (name: "Paper Moon", plays: 860),
  (name: "Northbound", plays: 2300),
]

best(items, count) = slice(items sorted by it.plays down, 1, count)

for song, i in best(songs, 2):
  say "$i. $(song.name), $(commas(song.plays)) plays"
```

Both show:

```text
1. Northbound, 2,300 plays
2. Slow Tide, 1,200 plays
```

## What isn't there

No `import`, packages, classes, files, or internet. What Takesie has in their place is [screens](parts.md), so your program can be an app that people tap, and a [past](reference.md#the-past) for every value.
