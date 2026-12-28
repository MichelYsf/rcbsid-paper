# Stream assembly in streaming intrusion-detection benchmarks

**Current study** · [arXiv:2605.24696v3](https://arxiv.org/abs/2605.24696v3) · [Archived software 2.2.0](https://doi.org/10.5281/zenodo.22673735) · [Rebuild branch](https://github.com/MichelYsf/rcbsid-paper/tree/rebuild/honest-v1)

The corrected preprint is *Stream Assembly Is an Uncontrolled Treatment in Streaming Intrusion-Detection Benchmarks* by Michel A. Youssef. Section 10 explains which results from the earlier CALIBURN versions were reinterpreted, replaced or withdrawn. The [companion preprint](https://arxiv.org/abs/2510.09619v2) also includes a correction.

## Which files to use

- For the September 2026 study, use the [archived supplement](https://zenodo.org/records/22673735) and the [source tree referenced by the archive](https://github.com/MichelYsf/rcbsid-paper/tree/2bfb89674001f2718b2099de072c4a52ae7c9b89). The [development branch](https://github.com/MichelYsf/rcbsid-paper/tree/rebuild/honest-v1) can change.
- The default `main` branch retains the earlier SLO-aware implementation for historical inspection. Its scripts and results predate the rebuild. The historical instructions below apply only to this branch.

## Citation

Cite the [preprint](https://doi.org/10.48550/arXiv.2605.24696) and [software version 2.2.0](https://doi.org/10.5281/zenodo.22673735) separately. The [release citation file](https://github.com/MichelYsf/rcbsid-paper/blob/rebuild/honest-v1/CITATION.cff) describes the corrected software. For work on the historical branch, record the specific commit you used.

---

## Historical RCBSID package on main

**SLO-Aware Streaming Intrusion Detection: Risk-Calibrated Bayesian Changepoint Alerting with Burn-Rate Budgets**

### Scope of the earlier implementation

1. Main comparison now uses online streaming baselines: Kitsune/KitNET, HS-Trees, LODA, xStream, RRCF, and streaming Isolation Forest.
2. LOF, ECOD, and COPOD are kept only as batch-reference rows.
3. A third dataset, LITNET-2020, is added.
4. CICIDS2017 is specified as the Engelen-corrected version.
5. Chronological splits only, with fixed seeds.
6. Wilcoxon signed-rank tests and Holm-Bonferroni correction are specified.
7. Detection latency, calibration, false-alarm rate, and throughput are added.
8. The unsupported O(1) complexity claim is removed.
9. The corrected complexity is O(kd) per event with run-length truncation k and feature dimension d.
10. The contribution is reframed as SLO-aware IDS thresholding and burn-rate alerting.


### Earlier audit changes

The earlier package included the following implementation changes.

- updated the BOCPD scoring function and added synthetic sanity tests;
- added concrete wrappers for all six streaming baselines;
- rewrote the experiment runner so it actually iterates over datasets, seeds, streaming baselines, and batch references;
- fixed the River/SciPy and PySAD/PyOD dependency conflicts;
- added LITNET normalization, CSV-to-Parquet conversion, and smoke-test scripts;
- hardened native-baseline verification so publication runs cannot silently use fallback or constant-zero baselines;
- replaced upstream-broken PySAD LODA with a dependency-free native LODA implementation; xStream still uses `scalar_score` for PySAD output conversion.

Run local validation with:

```bash
python -m pytest -q
bash scripts/run_smoke_test.sh
```

Synthetic smoke tests check execution only.

### Running the earlier pipeline

After downloading datasets into `data/raw`, run:

```bash
bash scripts/reproduce_all.sh
```

### Dataset folders

```text
data/raw/unsw_nb15/
data/raw/cicids2017_engelen/
data/raw/litnet2020/
```

Keep raw datasets out of version control.

### Historical baseline configuration

`configs/experiment_full.yaml` sets `allow_fallback_baselines: false`. This is intentional: full paper experiments must fail if HS-Trees, KitNET, LODA, xStream, RRCF, or iForestASD cannot run natively. Smoke tests may use fallbacks, but reviewer-facing tables must not.

Before launching the full run, execute:

```bash
python scripts/verify_native_baselines.py
```

If this fails, install the missing dependency or native implementation first. In particular, native KitNET requires the `ymirsky/KitNET-py` implementation, or a compatible `KitNET` module, on `PYTHONPATH`.
