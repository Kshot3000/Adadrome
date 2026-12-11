# Contributing

Thanks for building in the open. Issues and pull requests are welcome.

## Issues

- Search existing issues first, then open one with what you expected, what
  happened, and the smallest steps or command that reproduce it.
- Ideas and feature requests are fine as issues too.

## Pull requests

- Keep each PR to one change, and say in the description what it does and how
  you verified it.
- Run the tests before opening the PR: `node tests/smoke.test.mjs`. Add or update tests when you
  change behavior, and quote only results you actually observed.
- Match the style of the file you are editing; no build step or new
  dependency without saying why in the PR.

## Hard rules

- **No secrets, ever** — no API keys, tokens, seeds, mnemonics, private keys,
  or personal information in code, commits, issues, or PR descriptions.
  Read credentials from the environment or the user's own browser storage.
- **Testnet / demo first** — no mainnet funds, real-value transactions, or
  production defaults in a PR. Anything that could move real funds needs a
  maintainer decision first, in an issue.
- Only contribute code you have the right to license. If you vendor a
  third-party component, keep its license header and add it to `NOTICE`.

## License

By contributing, you agree your contributions are licensed under the
Apache License, Version 2.0 (see [LICENSE](LICENSE)).
