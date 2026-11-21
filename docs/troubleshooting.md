# Troubleshooting

Common snags when running the calculator locally, and how to fix them.

## The dev server URL in the README doesn't load

`npm run dev` starts Vite, which serves on port **5173** by default —
there is no port set in `vite.config.js`, so the `http://localhost:3000`
URL in the README is stale. Open the URL Vite prints in the terminal
instead (usually `http://localhost:5173`).

## `Error` on the display

The expression couldn't be evaluated — for example division by zero,
the square root of a negative number, or a malformed expression. Press
`C` to clear back to `0` and retype it.

## Blank page after building

Don't open `dist/index.html` directly from the file system — the build
expects to be served over HTTP. Use `npm run preview` to serve the
production build locally instead.

## `npm run dev` fails with missing modules

`node_modules` isn't in the repo. Run `npm install` first, then
`npm run dev`.

## Lint errors

Run `npm run lint` to see them; the config is in `eslint.config.js`.
