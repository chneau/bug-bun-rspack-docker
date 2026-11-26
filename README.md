# bug-bun-rspack-docker

Minimal reproduction of an rspack build that succeeds locally but fails inside Docker when CSS is imported.

## Steps

```bash
bun install
bun run build
bun run dockerize
```

`build` works; `dockerize` fails with a variable error.

Removing the CSS import from `src/index.ts` and running `bun run dockerize` produces a second, different failure. Both cases are kept in the repository so the report is reproducible.

## License

MIT
