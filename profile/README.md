# AGEL software

Open-source tools for the **AGEL** strong-lens survey: reducing the HST imaging, measuring redshifts and velocity dispersions from Keck/KCWI spectroscopy, and keeping every released data product consistently named and traceable.

| Repository | What it does | Docs |
|---|---|---|
| [**agel_hst_pipeline**](https://github.com/AGEL-Survey/agel_hst_pipeline) | HST imaging reduction: raw exposures to drizzled mosaics, aligned filters, lenstronomy-ready cutouts and postage stamps | [Read the Docs](https://agel-hst-pipeline.readthedocs.io/en/latest/) |
| [**AGEL_kcwi_fitter**](https://github.com/AGEL-Survey/AGEL_kcwi_fitter) (`kcwilensfit`) | Redshifts and stellar kinematics of lenses and lensed sources from Keck KCWI/KCRM cubes | [Read the Docs](https://agel-kcwi-fitter.readthedocs.io/en/latest/) |
| [**AGEL_data_compliance**](https://github.com/AGEL-Survey/AGEL_data_compliance) (`agel-data-compliance`) | Checks data-product file names against the AGEL Data Guidelines | [Read the Docs](https://agel-data-compliance.readthedocs.io/en/latest/) |


## Moving an existing repo into the organization

1. **Transfer it** on GitHub: repo → *Settings → General → Danger Zone → Transfer ownership* → `AGEL-Survey`. History, issues and settings come along, and the old URL redirects.
2. **Repoint your local clone** (VS Code's commit, push and pull then work as before):
   ```bash
   git remote set-url origin https://github.com/AGEL-Survey/<repo>.git
   git fetch origin && git status
   ```
3. **Check access**: you need org membership plus Write (or Admin) on the repo. A 403 on push usually means your token or SSH key needs authorizing for the org (SSO), or `main` is protected and needs a PR.
4. **Reconnect Read the Docs** to the repo at its new location.

## How the pieces fit together

```
  HST raw exposures                       Keck KCWI/KCRM cubes
         │                                         │
         ▼                                         ▼
  agel_hst_pipeline                          kcwi_lensfit
  (mosaics, cutouts, stamps)         (redshifts, σ, lens-geometry report)
         │                                         │
         └──────────────► file names ◄─────────────┘
                              │
                              ▼
                    AGEL_data_compliance
              (same rules the AGEL TOM enforces)
```

The two science pipelines are independent and can be used on their own. `AGEL_data_compliance` is the shared piece: the HST pipeline calls it at the end of every target to check its output names, and the AGEL TOM uses the same package, so all of them enforce exactly the same rules. It is optional for the pipeline; if it isn't installed, the name check is skipped with a note in the target README.

---

## agel_hst_pipeline

Reduction and products pipeline for the HST imaging of the AGEL sample. It takes raw WFC3/IR (`_flt`) and ACS / WFC3-UVIS (`_flc`) exposures through screening, drizzling, cross-filter astrometric alignment, cutouts and postage stamps. It runs one target at a time or as a resumable batch, from the command line or a small Tk GUI.

**Highlights**
- **Per-filter, multi-proposal mosaics.** All proposals' exposures of a filter are drizzled together. Every contributing proposal ID, the camera and a data-level flag (`L1`/`L2`/`L3`) go in the file name, e.g. `AGEL020613-011417A_F200LP_WFC3_16773-18479_drc_sci_L2.fits`.
- **Quality control.** Exposure screening, astrometric preflight and correction, DQ and shift-file checks, and N=2 cosmic-ray rejection.
- **Resumable batches.** `batch_runner.py` tracks each `(proposal, target)` as `pending` / `in_progress` / `complete` / `failed`.
- **Configuration in layers.** Package defaults sit in `config.py`. Your run-level `pipeline_settings.yaml` and the per-target `pipeline_config.yaml` live in your data directory, not in the repo. Each target gets a generated `README.md` recording its outputs and compliance result.
- **Products.** Reprojected and green images, lenstronomy-ready cutouts (`.h5`/`.fits`), offset fitting, colour and greyscale postage stamps.

**Requirements:** conda (drizzlepac from conda-forge is strongly recommended), macOS or Linux (WSL on Windows). A MAST token is only needed for proprietary data. No HST data is stored in the repo.

```bash
conda env create -f environment.yml && conda activate hst-pipeline
python -c "import astropy, astroquery, drizzlepac, photutils, astroscrappy, reproject, h5py, lenstronomy, aplpy, yaml; print('OK')"
cp pipeline_settings.example.yaml /path/to/data/pipeline_settings.yaml   # then edit
python batch_runner.py --help                                            # recommended entry point
```

See the repo README's *Getting Started* for the full walkthrough and `CONFIG_README.md` for every setting.

---

## kcwi_lensfit

End-to-end, compound-lens-aware pipeline for **Keck/KCWI (blue) + KCRM (red)** integral-field data. For every deflector and lensed source image it produces:

- a **secure / tentative / failed redshift** with statistical and systematic errors,
- the deflector's **stellar velocity dispersion**, with a systematic budget and a reliability flag,
- a **lensing-geometry consistency report**: is each source behind the lens, do all images of a source agree, and how many redshift planes does a compound lens have?

It runs through a tabbed GUI with every input pre-filled and documented, or headless from the same JSON config file.

```
1 Data & instrument → 2 Noise & sky → 3 Apertures → 4 Extraction → 5 Redshift & kinematics → 6 Output
```

**Highlights**
- Air vs vacuum wavelengths are tracked explicitly (using the wrong frame costs about 85 km/s).
- Noise is measured, not assumed. It comes from sky-box scatter or variance cubes and includes the covariance introduced by resampling.
- Spectral deblending of lens light, point-like images and arcs, with covariance-aware errors.
- Deflector fits use pPXF (joint blue and red), with bootstrap errors and systematic sweeps.
- Source redshifts come from a matched-filter line search with a competing-identification table for single-line detections.
- Multi-plane handling: once one plane's redshift is known, its lines are masked in the other planes' fits.
- Reproducible runs: `config_used.json` re-runs a target exactly, and *Restore previous session* resumes one.

```bash
conda env create -f environment.yml && conda activate kcwilensfit      # or: pip install -e .
kcwilensfit demo --run            # synthetic compound lens; checks the install end to end
kcwilensfit gui                   # or: kcwilensfit run my_config.json
```

Requires Python ≥ 3.9, numpy, scipy, astropy, matplotlib, [pPXF](https://pypi.org/project/ppxf/) and Tkinter (for the GUI). Stellar-template libraries download on first use.

**Limitations.** There is no telluric correction. Velocity dispersions need S/N ≳ 10 Å⁻¹ and an aperture free of contaminating arc light. Roles (deflector/source) are set by the user. The repo's `docs/limitations.md` and `docs/error_budget.md` cover the details.

**Please cite** pPXF (Cappellari & Emsellem 2004; Cappellari 2017, 2023), E-MILES (Vazdekis et al. 2016) if used, and Kinney et al. (1996) for the empirical templates.

---

## AGEL_data_compliance

Checks AGEL data-product **file names** against the AGEL Data Guidelines. It uses the standard library only and works from a shell or from Python. It reads only names, never file contents, and nothing is read from or sent to any database or server.

```bash
pip install git+https://github.com/AGEL-Survey/AGEL_data_compliance.git

agel-check path/to/AGEL000645-442950A/               # a directory (recursive) or files
agel-check data/ --target AGEL000645-442950A         # every file must belong to this target
agel-check data/ --strict                            # warnings fail too (for CI)
agel-check --list-categories                         # the naming rules
```

```python
from agel_data_compliance import check_filename
res = check_filename("AGEL000645-442950A_F200LP_WFC3_L2.fits", "agel_imaging",
                     target_name="AGEL000645-442950A")
res.verdict   # 'pass' | 'warn' | 'fail'
```

- **Categories:** `agel_imaging`, `agel_spectra`, `agel_model`, `agel_figure_table`.
- **Severity:** *block* means provenance is broken (no recognisable AGEL target, wrong target, disallowed format). *warn* is a policy ask that can't always be verified, such as a missing data-level flag like `_L2`.
- **Layout checks:** for HST pipeline trees, `check_hst_tree()` also warns if a product is in the wrong filter directory or a proposal ID has no matching raw directory.
- **Single source of truth:** `src/agel_data_compliance/rules.py`, transcribed from the AGEL Data Guidelines (snapshot of 2026-09-30). When the guidelines change, edit `rules.py`, add a test, bump the version, update the changelog and tag a release. Then bump the pin in the TOM and in the pipeline.

---

## Status and conventions

| | `agel_hst_pipeline` | `kcwi_lensfit` | `AGEL_data_compliance` |
|---|---|---|---|
| Version | see repo | 0.2.0 | 0.2.0 |
| Interface | CLI + Tk GUI | CLI + Tk GUI | CLI + Python API |
| Licence | MIT | MIT | MIT |

All three repos have Sphinx documentation hosted on Read the Docs and follow the AGEL data-product naming conventions.

## Getting help and contributing

Please open an issue in the relevant repo. For `kcwi_lensfit`, include your `config_used.json` and the log. Each repo's `tests/` (or `selftest.py` for the HST pipeline) should pass before a pull request.

## Acknowledgements

Maintained by Courtney Watson and the AGEL team.
