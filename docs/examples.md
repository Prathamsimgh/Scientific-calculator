# Worked Examples

Key-by-key examples for the behaviours that aren't obvious from the
keypad. Each row is the exact sequence to press, starting from a
cleared display (`C`).

## Expressions

| Press | Display | Why |
|-------|---------|-----|
| `2` `+` `3` `×` `4` `=` | `14` | Normal operator precedence (mathjs), not left-to-right |
| `(` `2` `+` `3` `=` | `5` | `=` auto-closes the unclosed `(` |
| `(` `2` `+` `3` `)` `×` `4` `=` | `20` | Close the bracket yourself to multiply the group |

## Powers and roots

| Press | Display | Why |
|-------|---------|-----|
| `2` `xʸ` `1` `0` `=` | `1024` | `xʸ` appends `^`, so this is `2^10` |
| `2` `7` `ʸ√x` `3` `=` | `3` | nth root goes in reverse: number first, then the degree |
| `9` `²√x` | `3` | One-operand keys act on the displayed value immediately |
| `5` `x!` | `120` | Factorial of the displayed value |

## Notation and percent

| Press | Display | Why |
|-------|---------|-----|
| `5` `EE` `6` `=` | `5000000` | `EE` appends `e`, so this is `5e6` |
| `5` `0` `%` | `0.5` | `%` divides the current value by 100 |
| `5` `±` | `-5` | `±` flips the sign of the current value |

## Memory

1. Press `4` `2`, then `m+` — 42 is added to memory.
2. Press `C` to clear the display.
3. Press `mr` — the display shows `42` again.
4. Press `mc` to zero the memory.

There is no on-screen indicator for the stored value, so `mr` is the
only way to check what is in memory.

## One-operand keys need a plain number

`±`, `%` and the one-operand functions (`²√x`, `x!`, `ln`, …) read the
display as a single number. Finish the expression with `=` first, or
apply them before pressing an operator — pressing `±` while the display
shows `2 + 3` gives `NaN`. See
[Limitations & quirks](limitations.md) for the full list.
