# Reset behaviour

What the `C` key clears, what it leaves alone, and what a page
reload resets. This follows from the state in
`src/components/Calculator.jsx` and `src/App.jsx`.

## Pressing `C`

`C` resets the current entry only:

| State | After `C` |
|-------|-----------|
| Display | Back to `0` |
| Open-parenthesis count | Back to `0` |
| Pending `xʸ` exponent | Cancelled |
| Pending `ʸ√x` root | Cancelled |

## What `C` does not touch

- **Memory** — the value stored with `m+` / `m−` survives `C`;
  use `mc` to clear it.
- **History** — past `expression = result` entries stay listed.
- **Angle mode** — `Rad` / `Deg` stays as selected.
- **`2ⁿᵈ` toggle** — the hyperbolic key labels stay as they are.
- **Theme** — light/dark is unaffected.

So `C` is safe to press mid-session when an expression goes
wrong: it never wipes memory or history.

## Reloading the page

All state lives in React `useState`, so a reload is a full
reset: display `0`, memory `0`, empty history, `Rad` mode,
`2ⁿᵈ` off, and the light theme. Nothing is persisted to
local storage.
