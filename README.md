# TS-OOP — TypeScript object-oriented programming

TypeScript OOP exercises with a strict `tsconfig.json` (target ESNext, NodeNext,
strict mode, declarations/source maps) and compiled output in `dist/`.

## What's here

- `src/` — TypeScript source (two entry modules)
- `dist/` — compiled output (committed; should be ignored/regenerated)
- `tsconfig.json` — strict compiler configuration
- `Blank diagram.jpeg` — design diagram

## Building

There is no `package.json`; use the TypeScript compiler directly:

```bash
npx tsc
```

Or install TypeScript locally/global and run `tsc -p tsconfig.json`.

## Status

Coursework exercises. `dist/` is tracked; prefer building from source. No tests
or CI.
