# unwrap-fits

> **The fits the notebooks pin now live in [jgraving/unwrap-fits-slim](https://github.com/jgraving/unwrap-fits-slim)**
> (byte-identical copies, about 2.2 GB; jgraving/unwrap#549). `unwrap.pinned` fetches from there first.
> This repository stays as it is, so every existing pin keeps working. It also holds the fits left out of the slim set:
> superseded fits, the R thinning refits (`hac_r_*`), the zebra k-nearest-neighbor sweep and the zebra sensitivity fits.
> New snapshots go to unwrap-fits-slim.

Model fit snapshots for [jgraving/unwrap](https://github.com/jgraving/unwrap): the paper's brms/PyMC fits (`.nc` and `.rds`, with their `.meta.json` sidecars), plus the `fit_cache/data_rows/` input tables.

## Provenance

These files were split out of [jgraving/unwrap-data](https://github.com/jgraving/unwrap-data) at commit
`f80b86fbf4acb61a1348c9fa1e96720b7fea70c1`. They are byte-identical to the files there, at the same `fit_cache/` paths
(`SHA256SUMS` lists a checksum for each one; run `sha256sum -c SHA256SUMS` to check them).
Older snapshots remain in unwrap-data's history at the revisions the unwrap figure scripts pin.

The raw study data stays in [jgraving/unwrap-data](https://github.com/jgraving/unwrap-data).

Tracking issue: https://github.com/jgraving/unwrap/issues/467

## `fit_cache/` — pinned model fits

The fits the notebooks and paper figures load instead of refitting, so results
reproduce without hours of sampling:

- `*.nc` — Python fits (ArviZ InferenceData), with a `*.meta.json` recording
  the formula, sampler settings, seed and the SHA-256 fingerprint of the data
  table (`data_sha256`) the fit was made on.
- `*.rds` — the matching R (brms/CmdStan) fits, where a study has one.
- `data_rows/<sha256>.json.gz` — the rows of the pinned study tables, named by
  the fingerprint their fits record, so a fit's input can be checked exactly.
- File names start with the study: `beetles_*`, `locust_*` (direction choice
  and density/order), `zebra_*`, `bats_*`, `periwinkles_*`, `periodic_*` and
  `circular_regression_*`. The zebra fits in use are `zebra_masked5m_k3_*`
  (group predictors from the 3 nearest neighbors).
  `zebra_masked5m_k3_log_*` are the same five models with own speed and
  neighbor distance standardized on the log scale (not log1p) and neighbor
  speed a shifted geometric mean over the 3 nearest neighbors,
  `exp(mean(log((d + 0.05 m) / dt)))` (jgraving/unwrap#485).
  Sensitivity fits, not pinned by the notebooks: `zebra_masked5m_k3_log_L0..L2`
  ("Self", "+ others' motion" and "+ neighbor alignment" with own speed as
  a straight line, no `SpeedSq`) and `zebra_masked5m_k3_log_shift0p1_M2`
  ("+ neighbor alignment" with a 0.1 m neighbor-displacement shift).
  `zebra_masked5m_k3_log_lin_M0..M4` are the models in use: the same log-scale
  predictors with own speed as a straight line (no `SpeedSq`), which
  leave-one-zebra-out prefers on the log scale. Their sensitivity fits are
  `zebra_masked5m_k3_log_lin_Q0..Q2` (own speed as a quadratic again) and
  `zebra_masked5m_k3_log_lin_shift0p1_M2` (0.1 m neighbor shift).

## `fit_cache/hac_*` — refits on thinned steps (serial-dependence appendix)

The trajectory models refitted to every second step of each animal's path
(density–order final fit on both halves, the locust direction-choice
bimodal mixture, the bat vMU and the zebra "+ neighbor alignment" model) and
the five density–order candidates refitted to every third step. Each uses the
specification, sampler settings and seed of the study's own pinned fit; the
thinned tables come from `notebooks/correlated_steps/data.py` in
`jgraving/unwrap`. The locust mixture is the exception: with the study's
1,000 draws per chain it missed the gates on one locust (R-hat 1.030, bulk
ESS 158), so it is sampled with 3,000 (R-hat 1.006, ESS 840). The bat snapshot leaves out the per-step `mu`, `kappa`
and `p_goal`, which are rebuilt from the stored draws on load.

The zebra model now takes its group predictors from the 3 nearest neighbors
(`zebra_masked5m_k3_*`). `hac_zebra_masked5m_k3_M2_every2` is its "+ neighbor
alignment" model refitted to every second 5 m step, and
`hac_zebra_masked2m_k3_M2` the same model fitted to all steps of the zebra
table rediscretized at 2 m (15,548 steps; predictors standardized within the
2 m table) for the step-length section of the appendix. Both use the study's
sampler settings and seed 42. `hac_zebra_masked5m_M2_every2` is the
all-neighbor refit it replaces.
`hac_zebra_masked5m_k3_log_M2_every2` and `hac_zebra_masked2m_k3_log_M2` are
the same two refits of the log-scale `zebra_masked5m_k3_log_M2`
(jgraving/unwrap#485). `hac_zebra_masked5m_k3_log_lin_M2_every2` and
`hac_zebra_masked2m_k3_log_lin_M2` are those of the linear-speed model in use.

New fits are added to jgraving/unwrap-fits-slim, not here or to unwrap-data. Keep each file under GitHub's 100 MB limit.

## `fit_cache/beetles_loio_*` — LOIO exact refits

`beetles_loio_refit_light_without_7.nc`: the beetle light model refitted
without beetle 7, whose PSIS LOIO estimate had Pareto k̂ 0.74. Same priors,
sampler settings and seed as `beetles_fit` (4 chains × 2000 draws, seed 42;
0 divergences, max R-hat 1.003). Its held-out score and the LOIO tables are in
[jgraving/unwrap-data](https://github.com/jgraving/unwrap-data) `loio/beetle_light/`;
made by `notebooks/beetle_light_pollution/exact_loio.py` in jgraving/unwrap.

## How to cite

See [`CITATION.bib`](CITATION.bib):

> Graving, J. M., Sayin, S., Costelloe, B. R., Goldshtein, A., and Foster,
> J. J. unwrap-fits: model fits for *Unwrapping Circular Statistics with
> Bayesian Multilevel Models*. <https://github.com/jgraving/unwrap-fits>

Also cite the study and data deposit of each dataset a fit uses
(<https://circularstats.org/unwrap/datasets/>).

## License

See `LICENSE` (copied from unwrap-data at the same commit).

## `fit_cache/bats_vmu_h2_{pooled,null}` — bat treatment codings for LOIO

Two refits of the bat vMU (`bats_vmu_h2`) that differ only in their treatment
terms, used for the LOIO comparison of treatment codings (per-individual
results in unwrap-data `loio/bat_treatment/`):

- `bats_vmu_h2_pooled.nc`: one eye-cover indicator (Eye cover, + Magnet and
  + Anosmia against Control) in place of the three group contrasts in `mu`,
  `kappa` and the directed weight.
- `bats_vmu_h2_null.nc`: no treatment terms.

Same priors, sampler settings and seed as `bats_vmu_h2` (4 chains, tune 2000,
draws 4000, target_accept 0.9, seed 123), fitted with
`notebooks/bat_homing/loio/fit.py` in
`jgraving/unwrap`. Gates (`*.gate.json`): pooled R-hat 1.006, bulk ESS 1018,
tail ESS 1794, 0 divergences; null R-hat 1.004, bulk ESS 1337, tail ESS 2124,
0 divergences. Moved here from unwrap-data, byte-identical.

### Zebra all-neighbor and k-neighbor sweep fits, log-scale, linear speed (jgraving/unwrap#485)

All fits used seed 42, 4 × 2,000 draws, tune 2,000, target_accept 0.95 and PyMC NUTS, and were sampled concurrently on 161.

- `zebra_masked5m_log_lin_M0..M4`: the five ladder models on the all-neighbor table (`UNWRAP_ZEBRA_NEIGHBOR_K=all`; rows `data_rows/d5522be3…`). All have 0 divergences, max R-hat ≤ 1.0048 and min bulk ESS ≥ 1,619.
- `zebra_knn_log_lin_<k>`: the final model refit on each `knn_sweep.py` table (k = 2, 3, 4, 6, 8, 12 and all, plus the head3 and conc3 hybrids), each with its gate in `.gate.json`. These are not pinned. k = 6 has 1 divergence; every other fit has 0. All have max R-hat ≤ 1.0038 and min bulk ESS ≥ 1,277.
