# AGENTS.md

Guidance for AI coding agents working in the `canonical/livepatch-docs` repository.
Keep this file accurate as the project evolves.

## What this project is

Source of the [Livepatch documentation](https://ubuntu.com/security/livepatch/docs/):
the Livepatch Client, the hosted service, and the on-prem Livepatch Server
(including air-gapped deployments and the CVE service).

- Sphinx project based on the Canonical Sphinx starter pack, `ulwazi` theme
- Markup: MyST Markdown only (no reST pages)
- Structure: [Diátaxis](https://diataxis.fr/)
- Hosting: Read the Docs (`.readthedocs.yaml`, `dirhtml` builder, warnings fail
  the build)
- License: Apache-2.0

## Layout

All commands and Sphinx configuration live in `docs/`; there is no root
Makefile.

- `docs/index.md` — landing page and root toctrees (Client, Server; then
  Release notes, Contribute, Support).
- `docs/client/` and `docs/server/` — one subtree per component. Each has
  `how-to-guides/`, `reference/`, and `explanation/`; `server/` also has
  `tutorial/`. Pages are grouped into topic subfolders (for example
  `how-to-guides/security/`), each with its own `index.md`.
- `docs/release-notes/client/`, `docs/release-notes/server/` — release notes.
- `docs/contribute/`, `docs/support/` — contribution and support pages.
- `docs/conf.py` — Sphinx configuration (extensions, linkcheck exceptions,
  redirects, theme).
- `docs/redirects.txt` — page redirects (see "Writing conventions").
- `docs/.custom_wordlist.txt` — project spelling exceptions for Vale.
- `docs/_static/` — images (`_static/images/`), CSS, and JS.
- `docs/_dev/` — starter-pack tooling and lint config (`.pymarkdown.json`,
  `pa11y.json`, `update_sp.py`, `get_vale_conf.py`).
- `docs/requirements.txt` — Python dependencies for the docs build.
- `CHANGELOG.md` — Keep a Changelog format, with an `[Unreleased]` section.

## Build and check docs

Run from `docs/`. The first run creates `docs/.venv` and installs
`requirements.txt`. The targets below are defined in `docs/Makefile`.

- `make html` — build with `--fail-on-warning` into `docs/_build` (`dirhtml`).
- `make run` — build, serve at `http://127.0.0.1:8000`, and rebuild on change.
- `make serve` — build, then serve `_build` without live reload.
- `make spelling` — Vale spelling check (`spellcheck` is a deprecated alias).
- `make woke` — Vale inclusive-language check.
- `make lint-md` — `pymarkdownlnt` using `_dev/.pymarkdown.json`.
- `make linkcheck` — check links (ignore list is in `conf.py`).
- `make vale` — Vale style-guide check on errors; narrow with
  `make vale CHECK_PATH=<path>`.
- `make pa11y` — accessibility check of generated HTML.
- `make clean-doc` / `make clean` — remove build output / also the venv and
  Vale files.
- `make pdf` and `make epub` also exist; `make pdf` needs system packages.

`spelling`, `woke`, and `vale` download the Canonical style guide on first run
(`_dev/get_vale_conf.py` clones `canonical/documentation-style-guide`). Most
targets, including `linkcheck`, need network access to install dependencies or
check links.

Before finishing a change, run `make html`, `make spelling`, `make woke`, and
`make lint-md`. Run `make linkcheck` when you add or change external links.

## Writing conventions

- Follow the Canonical documentation style guide (enforced by Vale): US English,
  sentence-case headings, short sentences.
- Place each page in the matching Diátaxis section (tutorial, how-to guide,
  reference, explanation) and in the matching component (`client` or `server`).
- Page names are lowercase, hyphenated `.md` files. Start pages with a MyST
  front matter block (`myst: html_meta: description: ...`) and a label such as
  `(client-how-to-guides-installation)=` above the `#` title.
- Navigation: every folder has an `index.md` with a hidden `toctree`
  (`:titlesonly:`, `:hidden:`) listing its children as `Title <file.md>`. Add
  new pages to the parent toctree and to the "In this section" list, or the
  build warns and fails.
- Link to other pages with root-relative paths
  (`[text](/client/how-to-guides/installation/index.md)`) or with
  `` {ref}`text <label>` ``. The home page links by label, so keep existing
  labels stable.
- Markdown lint rules: ATX headings, blank lines around headings, fences, and
  lists, no trailing punctuation in headings, no empty links, alt text on
  images, and the `commands-show-output` rule.
- Add new technical terms Vale flags to `docs/.custom_wordlist.txt`. Keep the
  trailing blank line, because the file is concatenated into the Vale
  vocabulary.
- Redirects: when you move, rename, or delete a page, add a line to
  `docs/redirects.txt` mapping the old source path to the new one, in the
  format `"<old path>" "<current path>"`. Paths are relative to `docs/`, the
  old path must not exist, and the new path must exist.
- Record user-facing changes in `CHANGELOG.md` under `[Unreleased]`.
- Release notes go under `docs/release-notes/`.
- `docs/contribute/index.md` sets an AI policy for this project: contributions
  that read as AI-generated are not accepted, and any AI assistance must be tied
  to an agreed issue and disclosed in the PR description. Keep changes minimal
  and in the existing voice.

## CI

On pull requests (GitHub Actions):

- Automatic doc checks (`docs/**` changes): the shared
  `canonical/documentation-workflows` workflow. Change its behavior through
  inputs, not local copies.
- Markdown style checks (`docs/**` changes): `make install`, then
  `make lint-md`.
- Check for removed URLs (PRs to `main`): builds the base and PR branch and
  fails if a page URL disappeared without a `redirects.txt` entry.
- CLA check (PRs to `main`).
- Sphinx python dependency build checks: `make install` with
  `PIPOPTS="--no-binary :all:"`.
- Test Sphinx Stack: `make html`, `woke`, `linkcheck`, `spelling`; `vale` and
  `pa11y` are allowed to fail.

Read the Docs also builds PRs that change `docs/` or `.readthedocs.yaml`, with
warnings treated as errors.

## Review guidance

- Do not hand-edit starter-pack files unless the task is a starter-pack update:
  `docs/Makefile` (its header says to put customizations in a separate
  `Makefile`), `docs/_dev/`, and the generic parts of `docs/conf.py`. Use
  `make update` (`_dev/update_sp.py`) for starter-pack updates.
- Do not edit generated or ignored paths: `docs/_build/`, `docs/.venv/`,
  `docs/_dev/styles/`, `docs/_dev/vale.ini`.
- `CONTRIBUTING.md` is inherited from the starter pack and describes Sphinx
  Stack development, not this docs project. `.github/workflows/test-sphinx-stack.yml`
  likewise comes from the starter pack.
- Check that changes pass `make html` (no warnings), spelling, and Markdown
  lint before suggesting them.
