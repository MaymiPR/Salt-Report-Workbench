# CLAUDE.md: instructions for working in Salt-Report-Workbench

A Python server and a single-file web page for SALT reports. Read this page
first, then [CONTRIBUTING.md](CONTRIBUTING.md) (setup, workflow, style, tests)
and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## The check

```text
make check
```

It runs ruff, the Python and JavaScript tests and the build: most of what CI
runs (not the smoke tests of the built server and of the release on Windows).
Without `make`, run the commands CONTRIBUTING.md lists under Workflow. Run it
before every push.

## Where things are

- `src/`: the page: `index.html`, `styles.css`, `core/` (pure logic) and
  `app/` (the DOM layer, ordered scripts).
- `server/`: `salt_sync_server.py` and the Windows launcher.
- `scripts/`: `build.py` (`src/` to `dist/`), `bump.py`, `pack.py`,
  `release.py`.
- `tests/`: the Python tests, `js/` (Node) and `test_browser.py` (Playwright).
- `docs/`: `ARCHITECTURE.md`, `INSTALL.md`, `OPERATIONS.md`, screenshots.

## Rules for a change

- Branch as `feat/`, `fix/`, `docs/` or `chore/`; squash-merged and deleted.
- Commit messages and pull request titles follow Conventional Commits;
  `pr-title.yml` checks the title.
- No runtime dependencies: the server runs on a stock Python 3.11.8, and
  nothing newer than 3.11 is used in the server or scripts.
- The page works offline from `dist/index.html`, or degrades clearly.
- `dist/` is generated: edit `src/` and `server/`, never `dist/`.
- Logic that needs no DOM goes in `src/core/` and is tested in `tests/js/`.
- A change a user can see updates the in-app manual in `src/index.html` and
  adds an entry under Unreleased in CHANGELOG.md.
- The version is set by `make release VERSION=X.Y.Z`, never by hand.

## Never

- Never commit report data, `Auto Backups/` or `.dev-data/`.
- Never add a CDN, a framework or a runtime package.
- Never push a tag or publish a release without the owner's request.
