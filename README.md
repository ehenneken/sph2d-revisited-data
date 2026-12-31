# sph2d-revisited-data

Data for the paper **"SPH faces Emery's jump, revisited: the Mach 3 step reproduced, and artificial viscosity and Godunov-SPH tested against Eulerian references"** (E. A. Henneken; manuscript in preparation, https://github.com/ehenneken/sph2d-revisited-paper).

The repository holds three kinds of data:

1. **`tables/`**: the derived tables (CSV) behind the paper's tables and figures,
2. **`figure_inputs/`**: the pre-processed inputs of individual figures (measurements, cached fields, reference solutions),
3. **`raw/`**: the raw simulation output (particle snapshots and grid fields) from which they were derived.

The code that produced and uses the data is in the companion repository **https://github.com/ehenneken/sph2d-revisited-code**. With both repositories cloned side by side, `figures/fig_*.py` in the code repository regenerates every figure of the paper from this data.

License: MIT (see `LICENSE`). Size: about 270 MB, the largest file is 26 MB (GitHub rejects files over 100 MB). `SHA256SUMS` lists a checksum for every file (`sha256sum -c SHA256SUMS`).

## Conventions

- Lengths, times, densities and pressures are dimensionless (Mach 3 step: free stream density 1.4, pressure 1, velocity 3, gamma = 1.4, step at x > 0.6 below y = 0.2, domain 3 x 1). The blast and Sedov tests use the units described in Sec. 8 of the paper (`H` is the density scale height of the blast atmosphere). Angles in degrees.
- CSV files are plain comma-separated with a header row.
- `.npz` files are NumPy archives (`numpy.load`). They are stored compressed; the compression is lossless, the arrays are bit-identical to the original run output.
- `.pkl` files in `figure_inputs/` are Python pickles written by the author's analysis code. **Only unpickle files from a source you trust**; loading a pickle can run code. Their contents are plain dictionaries, lists, pandas objects and NumPy arrays.
- Snapshot index `k` in file names counts output times from 0.

## `tables/`: derived tables

Where a file is used in the paper (by table or figure label, from the table captions and the figure scripts) is given in the last column.

| File | Contents | Used for |
|---|---|---|
| `three_shock_closure_table.csv` | Three-shock closure measured on the step runs (variant C, 1993 AV scheme, N_Y = 13, 17, 21; t = 2.695, 3.0, 4.0): median, minimum and maximum over the smoothing-window combinations of beta_1, shock angles, slip-line angle and three-shock predictions | Table `closure_av`; Fig. `stem_tilt` |
| `closure_roe_k248.csv`, `closure_roe_k248_summary.csv` | The same measurements on the Roe reference at 240x80, 480x160 and 960x320 (per window combination; median and range) | Table `closure_all` |
| `closure_roe.csv`, `closure_roe_summary.csv`, `closure_roe_k12.csv`, `closure_roe_k12_summary.csv` | Earlier Roe closure measurements (coarser grids, other windows) | context |
| `closure_G2_NY13.csv`, `closure_G2_NY13_summary.csv`, `closure_G2_NY17.csv`, `closure_G2_NY17_summary.csv` | Closure measurements on Godunov-SPH (order 2) step runs, N_Y = 13 and 17 | Table `closure_all` |
| `closure_NY21_t3.csv`, `closure_NY21_t3_summary.csv`, `tilt_NY21_t3.csv` | Closure and stem-tilt measurements of the N_Y = 21 run at t = 3 | Table `closure_av` |
| `threeshock_sweep.csv`, `smallsigma_profiles.csv`, `smallsigma_rows.csv` | Closure sweeps over smoothing width and measurement window; small-sigma profiles | Sec. 4, Fig. `three_shock_closure` |
| `closure_calibration.csv`, `closure_injection.csv`, `closure_synth_nested.csv`, `closure_synth_stem89.csv` | Calibration of the closure diagnostic on exact three-shock fields: bias of theta3 - theta4 against smoothing width, ring window, shock curvature, stem length and stem angle; recovery of an injected flow-direction gap | Sec. 4.5, Fig. `closure_calibration_fig` |
| `closure_roe_nested.csv`, `closure_roe_extrap.csv`, `closure_sph21_nested.csv`, `closure_sph_other_nested.csv`, `closure_extra_times.csv` | Closure measurements on the stored Roe and SPH snapshots at nested distances d = 0.03 to 0.12 from the triple point (extra snapshot times t = 2.5, 4.0 for the triple-point velocity) | Sec. 4.5 |
| `closure_paired_bias.csv`, `closure_nested_paired.csv`, `closure_calibrated_summary.csv`, `table11_sources.csv` | Measured gaps paired with the exact-field bias, the verdict at d = 0.10, and the rows of Table `closure_all` | Tables `closure_calib`, `closure_all` |
| `closure_frame_uncertainty.csv`, `closure_frame_sensitivity.csv`, `closure_slip_alignment.csv`, `closure_rh_residuals.csv`, `closure_rh_residuals_fittedV.csv` | Triple-point velocity (bootstrap and systematic shifts), gap in the triple-point frame, slip-line alignment, Rankine-Hugoniot jump residuals | Sec. 4.5 |
| `stems_roe.csv` | Mach-stem length of the Roe runs by grid and time, with the ratio to the PPM reference | Fig. `stem_roe_vs_sph`; Table `stem_gsph` |
| `stem_t2_seeds.csv`, `stem_t2_remeasure_sph.csv`, `stem_t2_remeasure_roe.csv` | Stem length at t = 2 against smoothing width and tolerance (seeds, re-measured SPH and Roe runs) | Table `stem_t2` |
| `tgv_baselines_t3.csv` | Taylor-Green RMS velocity error at t = 3 for the AV baselines and variants by h/dx and N | Tables `tgv`, `tgv_h09` |
| `tgv_gate.csv` | Taylor-Green error against N for AV, G1 and G2 at two smoothing ratios | Fig. `tgv_convergence` |
| `tgv_long_alpha0.csv`, `tgv_boost_long.csv` | Long-time Taylor-Green runs (kinetic-energy fraction, nearest-neighbour distance) | Table `tgv_long`; Fig. `tgv_long_time` |
| `tgv__evolution.csv`, `tgv__final_set.csv`, `tgv__variants.csv`, `tgv__force_error.csv`, `tgv__diagnosis2.csv` | Taylor-Green diagnosis runs: force consistency and short evolutions for the SPH force variants | Sec. 5 |
| `sod_convergence.csv` | Shock tube: L1 errors of density, pressure and velocity and plateau errors against N for AV, G1, G2 | Table `tube`; Fig. `sod_tube` |
| `front_radii_t08.csv` | Blast front radii (up, side, down) at t* = 0.8 for Roe and the SPH runs | Table `blast` |
| `blast_ensemble_fronts.csv`, `blast_ensemble_summary_shifted.csv` | Lattice-offset ensemble: front radii of all 30 runs; mean, standard deviation and range over the four shifted lattices | Sec. 8, "lattice on the axis" |
| `sedov_front_table.csv` | Uniform-medium Sedov test: exact radius, SPH and Roe front measures | Table `sedov`; Fig. `sedov` |

## `figure_inputs/`: inputs of individual figures

| File | Contents | Used by (code repository, `figures/`) |
|---|---|---|
| `measurements.pkl`, `C_measurements.pkl` | Mach-stem length and position against time for the inflow variants A, B (N = 10 647) and C | `fig_stem_buffered_inflow.py` |
| `convergence_measurements.pkl`, `NY21_t3_measurements.pkl` | Stem measurements of variant C for N_Y = 9 to 21 | `fig_stem_convergence.py` |
| `stem_traces.pkl`, `stem_tilt.pkl`, `tilt_NY21_t3.pkl` | Stem traces and straight-line stem angles | `fig_stem_tilt.py` |
| `threeshock_summary.pkl` | Closure measurement summaries over smoothing widths | `fig_three_shock_closure.py` |
| `threeshock_sweep.pkl` | Full closure sweep (pickle form of `tables/threeshock_sweep.csv`) | not read by a figure script |
| `stem_fig_data.pkl` | Stem length of the Godunov-SPH runs and the Roe reference | `fig_stem_godunov_vs_av.py` |
| `step_fields_t2695.pkl` | Fields on regular grids at t = 2.695 (AV and G2 at N_Y = 17, Roe 480x160) with triple-point geometry | `fig_step_density_full.py`, `fig_step_zoom_triple_point.py`; rebuilt by `figures/make_inputs/make_step_fields.py` |
| `tgv_fields_t3.npz` | Final particle fields of the Taylor-Green runs (AV, G1, G2) | `fig_tgv_error_maps.py`; rebuilt by `figures/make_inputs/make_tgv_fields.py` |
| `sod_results.pkl` | Shock-tube results (profiles and errors) for N = 64 to 512 | `fig_sod_tube.py`; written by `sph_step/sod/run_sod.py` |
| `front_radii.npy`, `t_snap.npy` | Blast front radii against time (pickled dictionary; keys such as `'AV 0.05'` map to arrays of shape (7, 3) holding up, side, down) and the snapshot times of the blast runs | `fig_blast_front_radii.py`, `fig_blast_maps.py` |
| `lattice_measurements.pkl`, `n5103_measurements.pkl`, `seed_measurements.pkl` | Stem measurements of the lattice, N = 5103 and seed-variation runs | Sec. 3 (Table `stem_t2` and text) |
| `tube_results.pkl` | Earlier Godunov-SPH shock-tube gate results | not used for a paper result |

`front_radii.npy` is a pickled Python dictionary: load it with `numpy.load(path, allow_pickle=True).item()`.

## `raw/`: raw run output

| Directory | Files | Contents |
|---|---|---|
| `raw/blast/` | `{av,g1,g2}_D{D}_{k}.npz` | Planar blast in the stratified atmosphere, SPH, lattice with a particle column on the axis; D = 0.1, 0.05 (some also 0.025); k = 0-6 (not every k is present for D = 0.025) |
| | `half_{scheme}_D{D}_{k}.npz` | The same with the lattice shifted by half a spacing (D = 0.1, 0.05, 0.025; the paper's blast table and maps use these) |
| | `ens_{scheme}_D{D}_x{XOFF}_{k}.npz` | The 30-run lattice-offset ensemble: scheme av, g1, g2; D = 0.1, 0.05; XOFF = 0, 0.125, 0.25, 0.375, 0.5 (shift of the lattice in units of D) |
| | `roe_dx{dx}_{k}.npz` | Roe solver on a grid of cell size dx = 0.05, 0.025, 0.0125 |
| `raw/sedov/` | `{av,g1,g2}_D{D}_{k}.npz`, `roe_dx{dx}_{k}.npz` | Uniform-medium Sedov test: SPH with D = 0.1, 0.05, 0.025 and Roe with dx = 0.05, 0.025 |
| `raw/roe/` | `final_k{1,2,4,8}.npz` | Roe step runs at 120x40, 240x80, 480x160 and 960x320 (grid fields rho, u, v, p and a solid mask at t = 2.0, 2.5, 2.695, 3.0, 4.0) |
| `raw/variants/` | `A_*`, `B_*`, `C_*`, `Aprime_*`, `L13_*`, `F_NY21_t2695.npz` and `.log` files | 1993-scheme step runs with the inflow variants: A (recycling), B (random injection at the nominal flux), C (lattice injection with an inlet buffer; `C_NY9/17/21`, `C_NY21_t3`, seeds), with the run logs. `F_NY21_t2695.npz` is not a snapshot file: it holds fields on a regular grid (`rho`, `p`, `vx`, `vy`, `s`, `cs`, `M`, `xs`, `ys`) |
| `raw/godunov_sph/` | `G1_NY*.npz`, `G2_NY*.npz`, `fs_NY9_o{1,2}.npz` | Godunov-SPH step runs (order 1 and 2) |

**Blast and Sedov files.** `x`, `z` (positions), `vx`, `vz`, `rho`, `p`, `e` (specific internal energy), `h` (smoothing length), `m` (particle mass), `t` (time), `cyc` (number of cycles). The snapshot times are in `figure_inputs/t_snap.npy` (k = 6 is t* = 0.8, t = 2.815). Roe files hold the grid fields `rho`, `u`, `v`, `p` with the coordinate vectors `x`, `z` and `t`.

**Step files** (`raw/variants`, `raw/godunov_sph`). Arrays with a leading snapshot axis: `x`, `y`, `vx`, `vy`, `rho`, `p`, `e`, snapshot times `t`, cycle numbers `n` and step sizes `dt`, the run parameters (`MODE`, `NY`, `h`, `MPART`, `COUR`, `ALPHA`, `BETA`, `ETA`, `GAMMA`, and `ORDER` for Godunov-SPH) and `trace` (stem trace). The runs of variant C and the Godunov-SPH runs to t = 4 hold t = 2.0, 2.5, 2.695, 3.0, 4.0; other runs hold their own times (see `t`).

**Roe step files** (`raw/roe/final_k*.npz`). Keys `rho_<t>`, `u_<t>`, `v_<t>`, `p_<t>`, `solid_<t>` for t = 2.0, 2.5, 2.695, 3.0, 4.0 (arrays of shape (ny, nx), cell centres at (i + 1/2) * 3/nx and (j + 1/2) / ny).

## Provenance and reproducibility

- The two cached inputs `step_fields_t2695.pkl` and `tgv_fields_t3.npz` are rebuilt bit-identically by the generators in `sph2d-revisited-code/figures/make_inputs/`.
- `sod_results.pkl` is written by `sph_step/sod/run_sod.py`; the ensemble tables by `sph_step/blast/analyze_ensemble.py` from `raw/blast/ens_*`.
- The stem and closure measurement pickles and the CSV tables in `tables/` were produced with the measurement modules in `sph_step/analysis/` and `sph_step/roe/grid_closure.py` from the snapshots in `raw/`, in interactive sessions; stand-alone scripts that rebuild each of them are not part of this release, except for the calibration tables of Sec. 4.5 (`closure_calibration*.csv`, `closure_*nested*.csv`, `closure_frame_*`, `closure_rh_*`, `closure_slip_alignment.csv`, `closure_injection.csv`, `closure_synth_*`, `closure_paired_bias.csv`, `closure_roe_extrap.csv`, `closure_extra_times.csv`, `table11_sources.csv`), which `sph_step/analysis/run_closure_calibration.py` of the code repository rebuilds.
- All 20 figures of the paper are regenerated pixel-identically from this repository and the code repository (check described in the code repository's README).

## Not included

- Dipole-mode (Sec. outlook) exploratory runs, which the paper leaves as future work.
- Superseded runs: earlier Roe grids and checkpoints, the early shock-tube gate runs with fixed smoothing lengths whose anomalies could not be reproduced with the final code (see the paper, Sec. 7), and scratch and test runs.
- The digitized PPM stem-length reference (Woodward & Colella 1984) is not a separate file: its values are written into the figure scripts of the code repository.

## Citation

If you use these data, please cite the paper (reference to be added when published) and this repository (Zenodo DOI to be added).

## License

MIT License, copyright (c) 2026 Edwin A. Henneken. See `LICENSE`.
