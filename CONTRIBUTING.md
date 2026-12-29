# Contributing

## Conventional Commits

This repository enforces [Conventional Commits](https://www.conventionalcommits.org/) in two places:

- The pull request title
- Every commit in the pull request

Use one of these types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.

Examples:

```text
feat: add health check endpoint
fix(parser): reject empty input
docs: explain template setup
ci: run clippy on all targets
chore(deps): bump clap
```

A scope is optional. Breaking changes use `!` after the type or scope, or a `BREAKING CHANGE:` footer.

Cocogitto reads [`cog.toml`](cog.toml). Locally you can install it with `cargo install cocogitto --locked` and run:

```bash
cog verify "feat: example message"
cog check
```

Enable the required status checks `Validate PR title` and `Validate commit messages` in branch protection so non-conforming pull requests cannot merge.

Release Please uses these Conventional Commits to open release pull requests and update `CHANGELOG.md`. Cocogitto is used only to enforce commit and pull request title format.

## Checks to run locally

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-targets --all-features
```
