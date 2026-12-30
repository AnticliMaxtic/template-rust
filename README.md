# Rust project template

Secure-by-default GitHub template for a new Rust binary crate. It is intentionally generic: nothing here is tied to a single organization, product, or repository name.

Use **Use this template** on GitHub to create a new repository from these files.

## What you get

- A minimal Rust 2024 binary crate (`app`) with an example unit test
- Stable toolchain pinned through `rust-toolchain.toml` (`rustfmt` and `clippy` included)
- `rustfmt.toml`, a release profile, and a Rust `.gitignore`
- CI on Ubuntu, macOS, and Windows: `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, and `cargo test`
- Conventional Commits checks for pull request titles and pull request commits (Cocogitto)
- CodeQL advanced setup for `rust` (`build-mode: none`) and `actions`
- Dependency Review on pull requests (fails on high severity)
- `cargo-audit` and `cargo-deny` on push, pull request, and a weekly schedule
- Dependabot for Cargo and GitHub Actions
- Release Please (`googleapis/release-please-action`) with manifest config, `release-type: rust`, and baseline `0.1.0`
- Least-privilege workflow permissions, `persist-credentials: false` on checkout, and third-party actions pinned to full commit SHAs

## After you create a repository

Rename the crate and replace the placeholder metadata:

1. In `Cargo.toml`, change `name = "app"` to your crate name. Update `description`, `authors`, and `license` if needed.
2. Search the repository for the binary name `app` if you rename it (`src/main.rs` uses the package as the default binary).
3. Update this README for the new project.
4. If you publish to crates.io, set `publish = true` (or remove `publish = false`) and add `repository`, `homepage`, and `documentation` as appropriate.
5. Keep `Cargo.lock` committed for binary crates.
6. If you rename the crate, Release Please will pick up the new name from `Cargo.toml` on the next release pull request.

If your default branch is not `main`, update the `branches` filter in `.github/workflows/release-please.yml`.

## Settings templates do not copy

GitHub copies files from a template. It does **not** copy repository settings. After creating a repository, turn these on yourself (or with organization rulesets):

- **Template repository** is only for the source template; generated repositories should stay regular repositories
- **Branch protection** or rulesets on the default branch, including required status checks:
  - `Test (ubuntu-latest)`, `Test (macos-latest)`, `Test (windows-latest)`
  - `Validate PR title`, `Validate commit messages`
  - `Analyze (rust)`, `Analyze (actions)`
  - `Dependency Review`
  - `cargo-audit`, `cargo-deny`
- **Code scanning**: leave CodeQL default setup **off** and keep the advanced workflow in `.github/workflows/codeql.yml`
- **Private vulnerability reporting**
- **Dependency graph** (required for Dependency Review; enable it under **Settings → Advanced Security**)
- **Dependabot alerts** and **Dependabot security updates**
- **Secret scanning** and **secret scanning push protection**
- **Actions permissions**: prefer read-only `GITHUB_TOKEN` by default
- **Allow GitHub Actions to create and approve pull requests** if you use the default `GITHUB_TOKEN` fallback for Release Please (`Settings → Actions → General → Workflow permissions`)
- Optional repository secrets **`RELEASE_APP_ID`** and **`RELEASE_APP_PRIVATE_KEY`** (see [Releases](#releases))
- Repository **secrets**, **variables**, and **environments**
- Merge settings you want (squash merge with the pull request title is a good match for Conventional Commits)
- Automatically delete head branches after merge

Organization-owned repositories also need GitHub Code Security (or equivalent) for CodeQL and Dependency Review.

## Conventional Commits

Pull request titles and commits in a pull request must follow [Conventional Commits](https://www.conventionalcommits.org/), for example:

```text
feat: add configuration loader
fix(cli): handle missing input file
ci: pin checkout action
chore(deps): bump serde
```

See [CONTRIBUTING.md](CONTRIBUTING.md). Cocogitto enforces this on pull request titles and commits. Release Please uses the same commits to bump the crate version and write `CHANGELOG.md`.

## Releases

Release Please runs from `.github/workflows/release-please.yml` on push to `main`:

- `release-please-config.json` — `release-type: rust`, changelog at `CHANGELOG.md`
- `.release-please-manifest.json` — baseline version `0.1.0`
- tags include a `v` prefix (`v0.1.0`)

On each push to `main`, the workflow opens or updates a release pull request. Merging that pull request tags the release and publishes a GitHub Release. When a release is created, the same workflow builds binaries for Ubuntu, macOS, and Windows and uploads them to that release. Those artifact jobs run on `release_created` because a release created with the default `GITHUB_TOKEN` does not trigger `release: published` workflows.

Token options:

1. **Preferred:** create a GitHub App with permission to write contents, pull requests, and issues. Install it on the account or organization, grant it this repository, and store the app ID and private key as the repository secrets `RELEASE_APP_ID` and `RELEASE_APP_PRIVATE_KEY`. The workflow mints an installation token with `actions/create-github-app-token` and uses that token for Release Please, so release pull requests trigger CI.
2. **Fallback:** if those secrets are absent, the workflow uses the default `GITHUB_TOKEN`. In that case you must enable **Allow GitHub Actions to create and approve pull requests**. Release pull requests opened with `GITHUB_TOKEN` do not trigger other workflows, including CI.

The Release Please job is the only workflow job with `contents: write`, `pull-requests: write`, and `issues: write`. Artifact upload jobs use `contents: write` only.

## Security

See [SECURITY.md](SECURITY.md). Report vulnerabilities privately through GitHub private vulnerability reporting on the repository. Do not open a public issue.

## License

Licensed under the [MIT License](LICENSE).
