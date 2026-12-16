# Housing Price Regression

The dashboard breaks a linear housing estimate into individual feature contributions. The hosted model uses synthetic teaching data. A separate Python experiment lets you evaluate California Housing data when it is available.

**By Solanki Om Narendra · [SOLANKYYY](https://github.com/SOLANKYYY)**

**[Open Housing Regression and explore a housing estimate](https://homelens-housing-lab.vercel.app/)** · [Dataset notes](DATASET.md) · [Validation](VALIDATION.md) · [Source history](research/SOURCE.md)

## Try the experiment

1. Change a feature and see how it moves the estimate.
2. Compare the size and direction of the feature contributions.
3. Use the saved evaluation to check the synthetic model’s error on its test set.

## Run locally

Open `OPEN-housing-price-regression.html` for a self-contained version. To browse the full site, run the following command from the repository root and open [the local website](http://localhost:8000/docs/).

```sh
python -m http.server 8000
```

## Evidence and evaluation

Included SYNTHETIC run: 600 generated records, 480 train / 120 test, MAE 0.1858 target units and R² 0.9400. These are not California Housing results. The real dataset download timed out in the build environment.

The [saved evaluation](research/evaluation.json) records the scikit-learn run used for these results.

## Tools and architecture

Python, NumPy, scikit-learn LinearRegression. Original plotting: matplotlib and seaborn.

Website: semantic HTML, responsive CSS, vanilla JavaScript and inline SVG. Inference and calculations run inside the browser. User inputs are not stored or uploaded by this code. The hosting provider may retain ordinary access logs.

## Reproduce

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements-showcase.txt
.\.venv\Scripts\python scripts/export_model.py
python scripts/build_standalone.py
```

To replace the synthetic model with California Housing (internet required):

```powershell
.\.venv\Scripts\python scripts/export_model.py --california
python scripts/build_standalone.py
```

The exporter updates the website dataset label, metrics and model. Update any README descriptions that still describe the included synthetic run.

Optional verification (Node.js required):

```powershell
node tests/test.cjs .
```

After editing HTML, CSS, JavaScript or model data, regenerate the one-file preview with `python scripts/build_standalone.py`.

## Project structure

| Path | Purpose |
| --- | --- |
| `docs/` | Deployable website |
| `docs/logic.js` | Pure calculation functions |
| `docs/data.js` | Model coefficients and input settings for the teaching dataset |
| `scripts/` | Reproduction and standalone-page builder |
| `research/original/` | Original code/data snapshots |
| `research/` | Provenance and evaluation notes |
| `tests/` | Numeric parity and interaction checks |
| `OPEN-housing-price-regression.html` | Self-contained main-page preview |

Open [the research archive](research/original/) for the original experiment. The [export script](scripts/export_model.py) builds the teaching model and records its evaluation.

## Interpretation and limitations

### Can I value a home with this?

No. The included data is synthetic. Even the original California dataset represents 1990 block-group medians, not current individual home valuations.

### How do I use the real California dataset?

Run python scripts/export_model.py --california, then python scripts/build_standalone.py. This downloads the dataset, trains the model and updates the site data and evaluation report.

### Why can a linear model give a negative value?

OLS is unconstrained and can extrapolate implausibly. The interface keeps the raw result visible instead of silently clamping it. Correlated inputs also limit coefficient interpretation.

## Hosting

The hosted site serves the static files in [docs](docs/). The [deployment guide](DEPLOYMENT.md) explains how to publish your own copy.

## Attribution and licensing

Original project: SOLANKYYY. Existing code and dataset licenses, where present, continue to apply. This kit does not assign a new license to third-party data or imply that undocumented data is unrestricted. Review upstream provenance before redistributing data independently.
