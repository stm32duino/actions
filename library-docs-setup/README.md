# STM32duino library-docs-setup action

Installs the tools required to build a library documentation: Python 3, Doxygen, Graphviz, MkDocs Material and mike.

The tools versions are pinned in [action.yml](action.yml), so every library uses the same ones.

## Shared documentation assets

The action also provides the files used by the Doxygen HTML output, in [assets](assets):

* `html-header.html`: Doxygen header with the link to the STM32duino documentation and the version selector.
* `version-selector.js`: fills the version selector from the `versions.json` published by mike. The library name is taken from the site URL (`/<Library>/<version>/`), so the file is the same for every library.

The action exports their directory in the `STM32DUINO_DOCS_ASSETS` environment variable. The reusable workflows append the following to the library `Doxyfile` when running Doxygen, so libraries must **not** store these files nor set `HTML_HEADER` / `HTML_EXTRA_FILES` themselves:

```text
HTML_HEADER = $STM32DUINO_DOCS_ASSETS/html-header.html
HTML_EXTRA_FILES += $STM32DUINO_DOCS_ASSETS/version-selector.js
```

A local `doxygen Doxyfile` therefore uses the default Doxygen header (no version selector), which is enough to preview the API pages.

The header follows the structure of Doxygen 1.9.x, the version installed by `apt` on Ubuntu 24.04. The reusable workflows therefore run on `ubuntu-24.04` instead of `ubuntu-latest` (Ubuntu 26.04 installs Doxygen 1.15, which needs a different header). Moving to a newer runner requires regenerating `assets/html-header.html` with `doxygen -w html` for that Doxygen version.

## Inputs

None.

## Example usage

```yaml
steps:
  - uses: actions/checkout@v7
  - uses: stm32duino/actions/library-docs-setup@main
  - run: |
      {
        cat Doxyfile
        printf '\nHTML_HEADER = %s/html-header.html\n' "$STM32DUINO_DOCS_ASSETS"
        printf 'HTML_EXTRA_FILES += %s/version-selector.js\n' "$STM32DUINO_DOCS_ASSETS"
      } | doxygen -
  - run: mkdocs build --strict
```

## Reusable workflows

Libraries do not need to call this action directly. The following reusable workflows, using it, are available in [.github/workflows](../.github/workflows):

* `check-library-docs.yml`: builds the documentation with `mkdocs build --strict`.
* `publish-library-docs.yml`: publishes the versioned documentation with mike.

Both accept the `doxyfile` input (default `Doxyfile`).

```yaml
jobs:
  build:
    uses: stm32duino/actions/.github/workflows/check-library-docs.yml@main
```

`publish-library-docs.yml` pushes to the `gh-pages` branch, the caller must grant `contents: write`:

```yaml
permissions:
  contents: write

jobs:
  publish:
    uses: stm32duino/actions/.github/workflows/publish-library-docs.yml@main
```
