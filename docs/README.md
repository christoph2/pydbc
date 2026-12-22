# pyDBC Docs (GFM)

This folder contains the GitHub‑Flavored Markdown documentation for pyDBC.

## Building the documentation

The documentation toolchain requires Python 3.13 or newer. On Python 3.10–3.12,
the `docs` extra does not install its dependencies.

From the repository root, using a Python 3.13+ environment:

```bash
python -m pip install -r docs/requirements.txt
make -C docs html
```

The HTML output is in `docs/_build/html/`. The Docutils minimum is 0.23.2;
`poetry.lock` currently selects 0.23.2. Installing with pip from
`docs/requirements.txt` or the `docs` extra does not use the lockfile.

## Contents

- INDEX.md — Documentation home
- getting-started.md — Installation and quickstarts
- tutorial.md — Step‑by‑step walkthrough
- how-to.md — Task‑oriented guides
- examples.md — Ready‑to‑run examples
- api-reference.md — API reference
