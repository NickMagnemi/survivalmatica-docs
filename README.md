# Survivalmatica wiki

The source of the Survivalmatica wiki: Markdown pages in `docs/`, built with
[MkDocs Material](https://squidfunk.github.io/mkdocs-material/) and published to GitHub Pages on every push to
`main`.

- Pages live in `docs/`; the sidebar order is `nav` in `mkdocs.yml`.
- Screenshots live in `docs/images/`.
- `includes/config.yml` is the plugin's default `config.yml`, shown in full on the Configuration page. Copy it
  again from the plugin when the defaults change.

To preview locally: `pip install mkdocs-material`, then `mkdocs serve`.
