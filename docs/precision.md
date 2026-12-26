# Precision & Display

How results are shown, and why some of them look longer than expected.
Everything here follows from `src/components/Calculator.jsx`: results go
to the display with `String(result)` — there is no rounding or
formatting step anywhere.

## Full floating-point precision

The calculator shows the raw JavaScript number, so familiar
floating-point artefacts show up as-is:

- `0.1 + 0.2` → `0.30000000000000004`
- `1 / 3` → `0.3333333333333333`
- `π` inserts `3.141592653589793` and `e` inserts `2.718281828459045`
  (the full `Math.PI` / `Math.E` values, not a shortened constant).

This is the stored value, not a display bug: chaining another operation
onto the result uses the same full-precision number.

## Very large and very small results

`String(...)` switches to exponent notation at the extremes, so a big
power or a tiny quotient can come back like:

- `1e+21` for results of 10²¹ and above
- `1e-7` for results below 0.000001

The `EE` key builds the same notation by hand (`5`, `EE`, `6` → `5e6`),
so an exponent result can be fed straight into the next expression.

## What is not rounded

- `%` divides the displayed value by 100 and shows the result as-is.
- `±` negates the displayed value without touching its digits.
- Memory (`m+` / `m−` / `mr`) stores and recalls the full number, even
  though there is no on-screen indicator of what is stored.

## Reading a long result

If a result has a long tail of digits, the first 10–12 digits are the
meaningful part for everyday use; the rest is binary floating-point
representation. For an exact answer (money, counts), redo the last step
with integers where possible — e.g. work in paise/cents instead of
rupees/dollars — so no fraction is ever stored.
