# spanlineage

> Span-level provenance that survives arithmetic: a derived number keeps the characters it came from, across every transformation and every document.

**Repository:** `5.0-Ai-Engineering-Toolkit` &middot; **Pillar:** Financial Stability

## Status

Working code, **33 passing tests**, a published package, and one measured run on
real filed values.

`spanlineage` 0.1.0 is on [PyPI](https://pypi.org/project/spanlineage/)
(18 Nov 2026). No download count or user is claimed.

The reportable run builds derived figures (gross profit, gross margin, R&D
intensity) from values companies filed with the SEC, read through the **EDGAR XBRL
company-concept API**.

**The finding.** For AAPL and MSFT every cited span verified, and editing the
source document was detected.

**Limits.** Three companies were attempted and two completed. KO failed because no
usable revenue concept was found, and that failure is recorded rather than filled in.

Two authored filing extracts remain as the default demo, for tests.

Last reportable run: `2026-09-06T23:58:59+00:00`

## Quick start

```bash
pip install -r requirements.txt
python -m pytest tests/ -q     # 33 tests
DATAKIT_UA="Your Name you@example.com" python -m data.fetch   # SEC EDGAR asks for a contact
python -m src.demo --real      # the measured run -> results/latest-real.json
python -m src.demo             # demo on synthetic or authored data -> results/latest.json
```

## Layout

```
data/
  |-- README.md
  |-- __init__.py
  |-- datakit.py
  |-- edgar_api.py
  |-- fetch.py
  |-- load.py
  |-- manifests/
  |-- sample/
docs/
  |-- DATA.md
  |-- METHOD.md
LICENSE
MANIFEST.in
PACKAGE_README.md
pyproject.toml
README.md
RELEASE.md
requirements.txt
results/
  |-- README.md
  |-- latest-real.json
  |-- latest.json
spanlineage/
  |-- __init__.py
  |-- cli.py
  |-- core.py
  |-- graph.py
  |-- verify.py
src/
  |-- __init__.py
  |-- demo.py
  |-- site.py
  |-- sitekit.py
tests/
  |-- test_data_layer.py
  |-- test_lineage.py
website/
  |-- README.md
  |-- index.html
  |-- results.json
  |-- vercel.json
```

- `spanlineage/` &mdash; the package. `src/` &mdash; the demo and site builder.
- `tests/` &mdash; pytest suite. These guard behaviour, not just imports.
- `results/latest-real.json` &mdash; the measured run on real data. Every figure quoted
  on this page traces back to this file.
- `results/latest.json` &mdash; the demo run on synthetic or authored data, for tests.
- `website/` &mdash; a self-contained static site, deployable to Vercel by copying the
  folder into its own repository. See `website/README.md`.

## The website

`website/` has no build step. To deploy it independently:

```bash
cp -r website/ ../my-1-data-provenance-library-site && cd ../my-1-data-provenance-library-site
git init && git add -A && git commit -m "site"
vercel deploy --prod
```

The page is regenerated from `results.json` by every `src.demo` run (the committed page
uses the `--real` run), so the
figures on the site and the figures the code produces cannot drift apart. Do not edit
numbers on the page by hand.

## Honesty note

Every figure quoted on this page comes from `results/latest-real.json`, a dated run
on real public data, and is explained in [`results/README.md`](results/README.md).
`results/latest.json` holds the demo run on synthetic or authored data; it is for
tests and is not a measured result. What the project does not establish is listed
under **Limits** above.
