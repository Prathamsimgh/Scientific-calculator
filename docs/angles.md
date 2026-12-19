# Angles: Rad, Deg, and Hyperbolic

How the trig keys interpret the number on the display, and how to
tell which mode you are in before you press one.

## The mode button shows the current mode

The calculator starts in **radians**. The toggle button is labelled
with the mode that is active right now — `Rad` or `Deg` — not the
mode you would switch to. Pressing it flips the mode and the label.

Check the label before a trig key: `sin` of `90` is `1` in Deg mode,
but about `0.8939966636005579` in Rad mode (90 radians is not a
right angle).

## What each mode does

| Mode | `sin` key computes | Example |
|------|--------------------|---------|
| `Rad` (default) | `Math.sin(x)` — x is already in radians | `π` `÷` `2` `=` then `sin` → `1` |
| `Deg` | `Math.sin(x * π / 180)` — x is converted from degrees first | `9` `0` then `sin` → `1` |

`cos` and `tan` follow the same rule. In Deg mode `tan` of `90`
does not show `Error`: it evaluates `Math.tan(π / 2)`, which is a
very large finite number (about `1.633123935319537e+16`) because
floating-point π/2 is not exactly the asymptote.

## Hyperbolic keys ignore the mode

With `2ⁿᵈ` on, `sin`/`cos`/`tan` become `sinh`/`cosh`/`tanh`. These
call `Math.sinh(x)` / `Math.cosh(x)` / `Math.tanh(x)` directly, with
no degree conversion in either mode — the Rad/Deg setting has no
effect on them.

## Converting by hand

- Degrees → radians: multiply by `π / 180`. On the keypad:
  `1` `8` `0` `×` `π` `÷` `1` `8` `0` `=` gives `π`.
- Radians → degrees: multiply by `180 / π`.

## Trig keys need a plain number

Like the other one-operand keys, `sin`/`cos`/`tan` read the display
as a single number. Finish a half-built expression with `=` first,
or apply the trig key before pressing an operator — see
[Limitations & quirks](limitations.md).
