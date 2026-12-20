# qkit-research

> The four checks that decide whether a backtest means anything: lookahead, survivorship, label leakage, and how many strategies you tried before this one.

**Repository:** `5.0-Ai-Engineering-Toolkit` &middot; **Pillar:** Financial Stability

## Status

Working code, **42 passing tests**, a published package, and one measured run on
real market data.

`qkit-research` 0.1.0 is on [PyPI](https://pypi.org/project/qkit-research/)
(18 Nov 2026). No download count or user is claimed.

The reportable run uses the **Fama-French daily research factors**: 26,296 days,
1 Jul 1926 to 31 Jul 2026.

**The finding.** Look-ahead leaks planted in the real series were recovered at a
forward correlation of **1.000**, and no properly lagged feature was falsely
flagged. Of 199 moving-average rules tried, the best Sharpe ratio was 0.946.

**Limits.** Wider centred windows (9 days, for example) also leak and were
**missed**: a correlation threshold cannot see a wide enough window. Survivorship bias is not reported on
real data, because no free source lists delisted index members. The rules ignore
costs and are not a tradeable strategy.

Synthetic series with deliberate contamination remain as the default demo, for tests.

Last reportable run: `2026-09-07T00:09:53+00:00`

## Quick start

```bash
pip install -r requirements.txt
python -m pytest tests/ -q     # 42 tests
python -m data.fetch           # downloads the public source data
python -m src.demo --real      # the measured run -> results/latest-real.json
python -m src.demo             # demo on synthetic or authored data -> results/latest.json
```

## Layout

```
data/
  |-- README.md
  |-- __init__.py
  |-- datakit.py
  |-- fetch.py
  |-- load.py
  |-- manifests/
  |-- marketdata.py
  |-- sample/
docs/
  |-- DATA.md
  |-- METHOD.md
LICENSE
MANIFEST.in
PACKAGE_README.md
pyproject.toml
qkit/
  |-- __init__.py
  |-- cli.py
  |-- lookahead.py
  |-- statistics.py
  |-- universe.py
  |-- validation.py
README.md
RELEASE.md
requirements.txt
results/
  |-- README.md
  |-- latest-real.json
  |-- latest.json
src/
  |-- __init__.py
  |-- demo.py
  |-- site.py
  |-- sitekit.py
tests/
  |-- test_data_layer.py
  |-- test_qkit.py
website/
  |-- README.md
  |-- index.html
  |-- results.json
  |-- vercel.json
```

- `qkit/` &mdash; the package. `src/` &mdash; the demo and site builder.
- `tests/` &mdash; pytest suite. These guard behaviour, not just imports.
- `results/latest-real.json` &mdash; the measured run on real data. Every figure quoted
  on this page traces back to this file.
- `results/latest.json` &mdash; the demo run on synthetic or authored data, for tests.
- `website/` &mdash; a self-contained static site, deployable to Vercel by copying the
  folder into its own repository. See `website/README.md`.

## The website

`website/` has no build step. To deploy it independently:

```bash
cp -r website/ ../my-3-quant-productivity-toolkit-site && cd ../my-3-quant-productivity-toolkit-site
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
