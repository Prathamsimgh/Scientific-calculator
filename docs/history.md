# History

Every calculation you run with `=` is recorded in the History panel
below the keypad, so you can look back at what you just worked out.

## What gets recorded

Each entry is one line in the form `expression = result`, exactly as
it appeared on the display — for example `2 + 3 = 5`. Entries are
added in order, newest last. A failed evaluation shows `Error` on the
display and adds nothing to the history.

## Limits

- **Session only.** History lives in memory (`useState` in
  `src/components/Calculator.jsx`); it is not saved to localStorage or
  anywhere else. Reloading the page clears it.
- **No controls.** There is no button to clear, copy, or re-use an
  entry — to repeat a calculation, type it again.
