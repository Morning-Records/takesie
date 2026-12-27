# Coming from React and JavaScript

A Takesie screen works a lot like a React one: you say what it should look like for the values you have, and it updates when they change. There are no hooks and there's no build step.

- [React and Takesie](#react-and-takesie)
- [JavaScript and Takesie](#javascript-and-takesie)
- [A component in both](#a-component-in-both)
- [How it behaves](#how-it-behaves)
- [What isn't there](#what-isnt-there)

## React and Takesie

| React | Takesie |
|---|---|
| a component | `part Name(inputs):` |
| props | inputs, `part Card(title, size = 20):` |
| `useState(0)` | `count = 0`, straight inside a part or at the left edge |
| `setCount(count + 1)` | `count + 1` |
| `value` and `onChange` | `field "Name", name` is linked both ways |
| passing a setter down | an `@` input, `part Mixer(@level):` |
| `children` | `inside` |
| `useMemo`, or a value worked out in the body | `live total = price * count` |
| `useEffect` on a value | `when total changes:` |
| `setInterval` in an effect | `every 1:` |
| `{open && <p>Hi</p>}` | `if open: text "Hi"` |
| `{songs.map(s => <Row key={s.id} />)}` | `for s in songs: Row s key s.id` |
| `localStorage` in an effect | `keep name = ""` |
| a router | `go "Screen name"`, without addresses |
| undo with a history array | `undo` |

## JavaScript and Takesie

| JavaScript | Takesie |
|---|---|
| `let x = 5`, `const x = 5` | `x = 5` |
| `x += 1`, `x++` | `x + 1` |
| `===`, `!==` | `is`, `is not` |
| `&&`, `\|\|`, `!` | `and`, `or`, `not` |
| `ok ? "a" : "b"` | `"a" if ok else "b"` |
| `` `Hi ${name}` `` | `"Hi $name"` |
| `null`, `undefined` | `nothing` |
| `const f = (a, b = 1) => a + b` | `f(a, b = 1) = a + b` |
| `return x` | `give x` |
| `items[0]`, `items.at(-1)` | `items.1`, `items.last` |
| `items.push(x)` | `items + x` |
| `items.filter(x => x > 2)` | `items where it > 2` |
| `items.map(x => x.name)` | `items making it.name` |
| `items.includes(x)` | `items has x` |
| `{ name: "Juno" }` | `(name: "Juno")` |
| `{ ...a, ...b }` | `a + b` |
| `a % b`, `a ** b` | `a mod b`, `a ^ b` |
| `throw new Error("no")` | `fail "no"` |
| `catch (e)` | `oops e:` |
| `console.log(x)` | `say x` |

## A component in both

React:

```jsx
import { useState } from "react"

function Counter({ label, step = 1 }) {
  const [count, setCount] = useState(0)
  return <button onClick={() => setCount(count + step)}>{label}: {count}</button>
}

export default function App() {
  return (
    <>
      <Counter label="Likes" />
      <Counter label="Streams" step={100} />
    </>
  )
}
```

Takesie:

```takesie
takesie 1
part Counter(label, step = 1):
  count = 0
  button "$label: $count": count + step

screen "App":
  Counter "Likes"
  Counter "Streams" step 100
```

In both, each `Counter` keeps its own count.

## How it behaves

**Changes are plain statements.** There's no setter, and no copying before you change something nested. This changes one field of one item, and everything that uses it updates:

```takesie
takesie 1
songs = [(id: 1, name: "Slow Tide", stars: 3), (id: 2, name: "Ferry", stars: 4)]

part Stars(@score):
  row:
    text "$score"
    button "+" quiet: if score < 5: score + 1

screen "Songs":
  for song in songs:
    text song.name bold
    Stars song.stars key song.id
```

**A change is there on the next line.** After `count + 1`, `count` already has its new value. There are no stale closures to think about.

**Drawing can't change anything.** Changing a value straight inside a screen or part is a mistake. Changes go in a `button`, `when`, `every` or command.

**A part's `count = 0` runs once for each use,** as `useState` does, and is let go when the part leaves the screen. In a `for`, give parts a `key` when items can move or be removed.

**`live` finds what it depends on by itself.** There's no list of dependencies.

**Yes and no are strict.** `if songs:` is a mistake. Write `if songs.length > 0:`.

## What isn't there

No `import`, packages, JSX, CSS, `fetch`, `async`, context or refs. One program is one file. Values at the left edge can be used by every part, which covers most of what context is for. You can't use React components inside Takesie, or the other way round.
