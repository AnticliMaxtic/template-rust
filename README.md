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
- Release Please manifest config (`release-type: rust`, baseline `0.1.0`) for version bumps and `CHANGELOG.md`
- Least-privilege workflow permissions, `persist-credentials: false` on checkout, and third-party actions pinned to full commit SHAs

## After you create a repository

Rename the crate and replace the placeholder metadata:

1. In `Cargo.toml`, change `name = "app"` to your crate name. Update `description`, `authors`, and `license` if needed.
2. Search the repository for the binary name `app` if you rename it (`src/main.rs` uses the package as the default binary).
3. Update this README for the new project.
4. If you publish to crates.io, set `publish = true` (or remove `publish = false`) and add `repository`, `homepage`, and `documentation` as appropriate.
5. Keep `Cargo.lock` committed for binary crates.
6. If you rename the crate, Release Please will pick up the new name from `Cargo.toml` on the next release pull request.

If your default branch is not `main`, update `primaryBranch` in `.github/release-please.yml`.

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
- **Release Please GitHub App**: install the app on the account or organization and grant it this repository (see [Releases](#releases))
- Repository **secrets**, **variables**, and **environments**
- Merge settings you want (squash merge with the pull request title is a good match for Conventional Commits)
- Automatically delete head branches after merge

Organization-owned repositories also need GitHub Code Security (or equivalent) for CodeQL and Dependency Review.

GitHub App installations are not copied by templates. Install Release Please on each account or organization that will own generated repositories.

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

Release Please is configured for the Release Please GitHub App:

- `.github/release-please.yml` — manifest mode, `primaryBranch: main`, `handleGHRelease: true`
- `release-please-config.json` — `release-type: rust`, changelog at `CHANGELOG.md`
- `.release-please-manifest.json` — baseline version `0.1.0`

Install the [Release Please](https://github.com/apps/release-please) app on the account or organization and grant it this repository. The app opens release pull requests and creates GitHub releases itself. You do **not** need to enable "Allow GitHub Actions to create and approve pull requests", and you do **not** need a personal access token or GitHub App token secret for releases.

Because the app opens the release pull request, CI runs on that pull request. Because the app publishes the GitHub release, workflows triggered by `release: published` will fire. If you add release artifact builds, trigger them on `release: published` and keep those jobs least-privilege.

## Security

See [SECURITY.md](SECURITY.md). Report vulnerabilities privately through GitHub private vulnerability reporting on the repository. Do not open a public issue.

## License

Licensed under the [MIT License](LICENSE).
