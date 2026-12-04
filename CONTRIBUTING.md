# Contributing to Laudro

Thank you for helping. This guide is for every public repo in the `laudro` organization.

## Before you start

- For a bug, open an issue in the repo of that part. Say what you did, what you expected and what happened.
- For a new feature or a large change, open an issue first. We agree on the idea before you write the code.
- For a small fix (a typo, a broken link, a clear bug with a test), send a pull request.
- A problem with the Laudro API, the staff console or your account is not for these repos. Use the contact on [developers.laudro.app](https://developers.laudro.app).
- A security problem is never a public issue. See [SECURITY.md](SECURITY.md).

## Pull requests

1. Fork the repo and make a branch from `main`.
2. Read the repo's `README.md` and `AGENTS.md`. They say how to install, test and check the code.
3. Write a test for the change. A bug fix comes with a test that fails without it.
4. Run all checks of that repo. They must pass.
5. In a package that ships to npm, add a changeset: `pnpm changeset`.
6. Keep one change per pull request. Explain what changed and why.

A maintainer reviews every pull request. We may ask for changes before we merge.

## License

Each repo has a `LICENSE` file. When you send a pull request, you agree that your work is shared under that license. There is no contributor license agreement.

## Conduct

Everyone in these repos follows our [Code of Conduct](CODE_OF_CONDUCT.md).
