# Changelog

All notable changes to eventhub-otlp-mapper will be documented here.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [1.1.15] - 2026-12-06

### Changed

Dependency and CI updates merged since v1.1.14, each with green checks:

- ci(dependabot): monatlich und gruppiert (#67)
- chore(ci): bump the actions group across 1 directory with 5 updates (#53)
- chore(deps): bump the python group across 1 directory with 22 updates (#66)

---

## [1.1.14] - 2026-12-05

### Changed

Dependency and CI updates merged since v1.1.13, each with green checks:

- security(deps): verwundbare Pakete anheben (#64)

---

## [1.1.13] - 2026-10-12

### Changed

Dependency and CI updates merged since v1.1.12, each with green checks:

- chore(ci): bump the actions group with 4 updates
- chore(deps): bump the python group with 24 updates

---

## [1.1.12] - 2026-10-11

### Security

- Updated `oauthlib` to 4.0.0 in the CI requirements, which fixes PYSEC-2026-4114 reported by `pip-audit`.

### Fixed

- The OpenSSF Scorecard badge in the README showed a broken image on GitHub. The live badge is fetched through GitHub's image proxy, which gives up after four seconds, and the Scorecard lookup behind it often takes longer. The badge is now a small image stored in `docs/badges/` with the score of the last release, so it always loads.

---

## [1.1.11] - 2026-09-27

### Security

- The editable install in CI now runs with `--no-build-isolation`, so the build backend pinned in `requirements/ci.txt` builds it. Before, pip fetched a fresh, unpinned backend into an isolated environment for that one step, which undercut the hash-pinned installs from v1.1.10.
- Workflows call `python -m pip` rather than `pip`, because `pip.exe` cannot replace itself on Windows when the lock pins a newer pip.

---

## [1.1.10] - 2026-09-27

### Security

- Every package the CI and the release build install now comes from `requirements/ci.txt` with its hash checked (`pip install --require-hashes`). Before, the workflows took whatever version the package index served at that moment, which OpenSSF Scorecard marks down under pinned dependencies. The project itself is installed with `--no-deps`, and wheels are built with `--no-isolation` so the build backend is the pinned one rather than a fresh download.
- CI checks that `requirements/ci.txt` still matches `pyproject.toml`, starting from the committed pins, so a changed dependency cannot slip past the lock. Dependabot keeps the pins current.
- CI now runs `pip-audit` against the installed dependencies on every push and pull request; before, no step checked them for known vulnerabilities.

---

## [1.1.9] - 2026-09-27

### Changed

Dependency and CI updates merged since v1.1.8, each with green checks:

- chore(ci): bump the actions group with 3 updates (#36)
- chore(deps): bump ruff from 0.16.1 to 0.16.8 in the python group (#35)

---

## [1.1.8] - 2026-09-27

### Security

- `SECURITY.md` links GitHub's private advisory form in full. The link was missing or relative, so OpenSSF Scorecard found no reporting channel and scored the policy 4 of 10.
- The supported-versions table named a version line that is no longer current; it now says that the latest release gets security fixes.

### Fixed

- The version was out of step: `pyproject.toml` said 1.1.6 and `__version__` 0.1.0 while the latest release was 1.1.7. Both now say 1.1.8.

### Changed

Dependency updates merged since v1.1.7:

- chore(deps): bump ruff from 0.16.0 to 0.16.1 in the python group (#33)
- chore(ci): bump the actions group with 3 updates (#34)

---

## [1.1.7] - 2026-08-04

### Fixed

- The release workflow no longer fails when the release for a tag already exists. It called `gh release create` unconditionally and aborted with `a release with the same tag name already exists` whenever the release had come about some other way. The build had succeeded by then; only the step after it went red. In repositories that attach binaries the release was left with nothing to download, which is the same failure wearing a friendlier face.

---

## [1.1.6] - 2026-07-31

### Fixed

- The supported-versions table in `SECURITY.md` still listed `0.1.x`, a release line that no longer exists. Somebody reporting a vulnerability reads that table first, and it told them the current release was out of scope. It lists `1.1.x`.

---

## [1.1.5] - 2026-07-31

### Changed

- Both READMEs now open with the gap the mapper fills, which is that the hand-written consumer between EventHub and your dashboards has to be maintained forever, rather than restating the conversion it performs. A YAML excerpt shows what configuring it looks like, and a short paragraph says that services able to emit OTLP themselves should be instrumented directly instead.

---

## [1.1.4] - 2026-07-29

### Security

- The release workflow no longer grants `contents: write` for its whole run. The permission moves to the one job that publishes the release, and everything else runs with `contents: read`. OpenSSF Scorecard scores the Token-Permissions check 0 out of 10 whenever any workflow holds a top-level write permission, regardless of how little of the run needs it, so this single line was what held the check at zero.

---

## [1.1.3] - 2026-07-29

### Changed

Dependency and workflow updates merged since 1.1.2:

- chore(ci): bump the actions group across 1 directory with 4 updates

---

## [1.1.2] - 2026-07-28

### Changed

- CodeQL moved from GitHub's default setup to an advanced setup with a committed `.github/workflows/codeql.yml`. The default setup skips pull requests that touch no code of a given language, so a dependency pull request changing only a lock file reported `skipping` on the required `Analyze (...)` checks forever and could never be merged. The workflow runs on every pull request regardless of what changed and uses the `security-extended` query suite, which the default setup does not allow choosing. Required checks are unchanged.
- The CodeQL job requests only `security-events: write` beyond the workflow-level `contents: read`. Repeating read grants at job level is what OpenSSF Scorecard counts as excessive token permissions, and it costs the full `Token-Permissions` score.
- Dependabot now groups only minor and patch updates per ecosystem; majors arrive as individual pull requests. The previous grouping bundled breaking changes with urgently needed security patches into one unreviewable diff. Actions stay grouped wholesale. Follows `engineering-standards` v0.11.0.

## [1.1.1] - 2026-07-28

### Added

- `.github/dependabot.yml`, with grouped weekly updates. The file was missing, and without it there are no version updates at all: repository security alerts only fire for disclosed vulnerabilities, which is how action pins across this portfolio quietly went stale. Follows `engineering-standards` v0.10.0.

### Fixed

- 4 action references used a mutable version tag rather than a commit SHA. A tag can be moved to point at different code after the fact without the workflow file changing; a SHA cannot. All are now pinned, with the version in the comment, per `standards/ci-cd.md` section 2. Pinned at the version that was actually running rather than upgraded, so any major bump arrives as its own reviewable Dependabot PR.
- `actions/checkout` pins now carry the full version in the comment instead of a bare major, and all workflows use the same SHA.

## [1.1.0] - 2026-07-28

### Added

- `ruff format --check` in CI, which did not exist. Formatting was therefore never enforced. Enabling it reformatted 4 files, all cosmetic; 20 tests pass unchanged.

### Changed

- `ruff` is pinned to 0.16.0 instead of `>=0.4`. The format check just added would otherwise be able to turn red on unchanged source whenever a new ruff changes what it considers formatted, per `engineering-standards` v0.7.0.

Note on the lint scope: CI runs `--select E9,F821,F822,F823` and `pyproject.toml` configures exactly the same set, so unlike some sibling repositories the configuration here describes what actually runs. The narrow set is a deliberate choice, not an oversight, and is left as is.

## [1.0.1] - 2026-07-20

### Changed

- OpenSSF Scorecard workflow and badge.
- `copilot-instructions.md` for consistent AI-assisted contributions.
- Unified the EN/DE language-switch link format.
- Coverage reporting in CI (pytest-cov).
- Split the README's security/CI badges onto their own line, separate from the platform/tech/AI badges (they were rendering as a single merged line).

## [1.0.0] - 2026-07-17

First stable release: a real release pipeline now builds a real wheel/sdist
and attaches it to every GitHub Release, the prerequisite for a 1.0 release
per this portfolio's own SemVer discipline.

### Added
- Release workflow (`release.yml`) that builds a wheel and sdist on every `v*` tag push and attaches them to a GitHub Release. Previously there was no packaged distribution; users had to install from source.

## [0.1.6] - 2026-07-17

### Changed
- CI: added an explicit `permissions: contents: read` block to the workflow(s) that were missing one (CodeQL `actions/missing-workflow-permissions`), narrowing the default GITHUB_TOKEN scope.

## [0.1.5] - 2026-07-12

### Added

- README/README.de.md: "How it runs" callout, "In practice" paragraph, and "Uninstall/Cleanup" section, which this repo was missing entirely in both languages. Added a "Roadmap" section to README.de.md to match README.md.

### Fixed

- Removed em-dashes/en-dashes from LICENSE and GETTING_STARTED.md (Swiss German orthography rule).
- Removed ASCII-substituted umlauts from README.de.md ("Unterstuetzt"/"Unterstuetzung" to "Unterstützt"/"Unterstützung", "faehige" to "fähige", "fuer" to "für").

## [0.1.4] - 2026-07-11

### Added

- Documented Dual-Licensing assessment (Community-only) in ROADMAP.md.

## [0.1.3] - 2026-07-11

### Fixed

- Updated actions/checkout and actions/setup-python to their latest major versions in CI, since GitHub is deprecating the Node.js 20 runtime and older action versions were being forced onto Node 24 and crashing during post-run cleanup.

## [0.1.2] - 2026-07-10

### Fixed

- Changed the language-switch link from a blockquote to plain text
