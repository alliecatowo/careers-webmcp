# Contributing

Thanks for wanting to help. Here is the short version.

1. **Open an issue first.** Describe the bug or idea so we can agree on the approach before you spend time on code.
2. **Keep pull requests small.** One change per PR is easier to review and faster to merge.
3. **Use conventional commits.** For example `fix: handle empty input` or `feat: add dark mode`. PR titles should follow the same style.
4. **Run the project's checks** (tests, lint, type checks) before you push. See [Development](#development) below.
5. **Be kind.** Everyone here follows the [Code of Conduct](CODE_OF_CONDUCT.md).

Found a security problem? Please do not open a public issue. See [SECURITY.md](SECURITY.md).

## Development

This is a Next.js app using pnpm (the version is pinned in `package.json`). `.env` sets `NEXT_PUBLIC_USE_MOCK=true`, so no backend or credentials are needed.

```bash
pnpm install
pnpm dev          # http://localhost:3000/careers/open-positions
```

Checks (CI runs `typecheck`, `test:unit` and `test:e2e`):

```bash
pnpm lint
pnpm typecheck
pnpm test:unit                         # Vitest
pnpm exec playwright install chromium  # first time only
pnpm test:e2e                          # Playwright
pnpm build
```

## License

By contributing, you agree that your contribution is licensed under the same license as the repository (MIT). Code imported from the upstream Baalvion Jobs Portal keeps its original MIT notice; see [NOTICE](NOTICE).
