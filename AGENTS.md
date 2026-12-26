# Working on umd-util

The ESM entry point `index.mjs` exports the asynchronous wrapper and its `.sync` variant. Keep their output consistent. Check dependency mapping for AMD, CommonJS and browser globals when changing template data.

`templar.mjs` renders templates from `templates/`. The default is `returnExports.js`. Check generated filenames and namespace defaults against the input basename.

## Verification

Use Node 24 for local checks. From the repository root, run `npm ci`, then `npm run lint` and `npm test`. Mocha runs `test.mjs` against files in `fixture/`. Add a case for both entry points when changing file generation. There is no separate build script.
