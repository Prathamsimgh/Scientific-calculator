# Limitations & Quirks

Things the calculator doesn't do (yet), and a few behaviours that can
surprise you. Everything here follows from how `src/components/Calculator.jsx`
is written.

## Input

- **No keyboard input.** There is no keydown handler — every digit,
  operator and function has to be clicked on screen.
- **No backspace key.** The only way to fix a mistyped expression is
  `C`, which clears the whole display back to `0`.

## Single-value keys only work on a single value

`±`, `%`, and the one-operand functions (`sin`, `sqrt`, `x²`, `ln`, …)
read the display with `Number(display)`. That works on a plain number
but not on a half-built expression: pressing `±` while the display
shows `2 + 3` gives `NaN`, because `Number("2 + 3")` is not a number.
Apply these keys before you start typing an operator, or finish the
expression with `=` first.

## History

- History lives in memory only — it resets when the page reloads.
- There is no button to clear history mid-session.

## Display

- Results show full floating-point precision, e.g. the `π` key inserts
  `3.141592653589793`.
- Anything that can't be evaluated shows `Error` on the display.

## Layout quirk

The `sin` / `cos` / `tan` keys appear twice on the keypad (rows 4 and
5). Both sets call the same handler and respect the `2ⁿᵈ` toggle, so
either one works — the duplicate is cosmetic.

## Memory

- `mc` / `m+` / `m−` / `mr` work as documented, but there is no on-screen
  indicator showing the value currently stored in memory.
