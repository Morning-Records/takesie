# Checks, forms, tests and dates

Takesie checks names before code runs. It also points out definite mistakes in literal values, wrong numbers of inputs to built-in commands, and invalid literal screen options. These are notes, not a promise that every possible mistake can be found in advance. A value that changes may still cause an error at run time. A `try` and `oops` can handle those errors.

## Forms

A `form:` groups fields and submit buttons. A field can be `required`, checked as an `email`, or have a yes-or-no `valid` expression. A `message` replaces the error text. A `submit` runs its own block only when the fields in its form are valid.

```takesie
takesie 1
address = ""
name = ""
saved = no

screen "Join":
  form:
    field "Email", address required email
    field "Name", name valid length(name) > 1 message "Enter a name"
    submit "Save": saved = yes
  if saved: text "Saved"
test "Join":
  fill "Email", "hello@example.com"
  fill "Name", "Juno"
  press "Save"
  expect saved is yes
```

The checks follow the values, including when a value is taken back. A regular `button` does not wait for a valid form. These are local checks; they don't prove an email address belongs to a visitor, send data, or replace server-side validation.

## Tests that press buttons

Put a `test "name":` at the left edge of a program. It doesn't change what the app does normally. Each test runs in a fresh copy, without reading or changing saved visitor data. In the browser editor choose **Run tests**.

- `press "One more"` taps the button or submit with that exact label.
- `fill "Name", "Juno"` changes the field with that label. It also works with a toggle, slider or choice when the value fits.
- `expect guests is 3` checks a top-level value or a simple expression. It must be yes to pass.

```takesie
takesie 1
guests = 2
screen "Table":
  title "Book a table"
  text "$guests guests"
  button "One more": guests + 1
  button "Undo": undo

test "Add and take back":
  press "One more"
  expect guests is 3
  press "Undo"
  expect guests is 2
```

A mistake gives the failing test and line. Tests don't wait for timers or answer prompts yet. Use unique labels on the current screen. Expect checks can read top-level values, their fields and simple comparisons; running commands inside a check is not supported yet.

## Real calendar dates

`date("2028-02-29")` makes a calendar date, not text. Add or subtract a whole number of days. Subtract one date from another to get a number of days. Compare dates with `is`, `<` and `>`, and sort lists of dates. `today()` is the visitor's local calendar date. Dates have `.year`, `.month`, `.day`, `.weekday` and `.text`.

```takesie
takesie 1
release = date("2028-02-28")
release + 1
say release, release 1 ago
say date("2028-03-01") - release
undo release
say release
```

It prints:

```text
2028-02-29 2028-02-28
1
2028-02-28
```

Dates can be kept and undone like other values. `date()` with no inputs still gives the existing group with the current local date and time. `daysUntil` accepts either a date or date text. Calendar dates represent days, not instants or time zones.
