# Final IEEE-14 Case Inputs

This folder contains the final IEEE-14 input package used for the paper case study.

Source case folder:

`python_matlab_aligned/experiments/case14_4dc_checkpoint_stress_params/input_case_tr1_load2_wind250_200_pmin90`

## Case Summary

- Network: IEEE-14, DCOPF formulation in `python_DCOPF`.
- Horizon: 96 periods, 15 minutes per period.
- Branch limit baseline: 180 MW.
- Explicit 180 MW branch-limit rows: 1-2, 7-8, 7-9, 6-13, 9-14, 13-14.
- No `bus_load_adjustment` row is included in the final case.
- Renewable units: wind at gen2/bus 3 with 250 MW capacity, wind at gen4/bus 8 with 200 MW capacity.
- Thermal Pmin stress setting: gen1 = 90 MW, gen3 = 90 MW.
- AIDC sites: TR1 at bus 9, INF5 at bus 6, INF6 at bus 13.
- TR1 capacity: 300 MW facility-side, PUE = 1.15.
- INF5/INF6 capacity: 50 MW facility-side each, PUE = 1.15.
- TR1 pre-training clusters: PT1-PT4, each 65.217391 MW GPU-side nominal power.
- Checkpoint uncertainty only is used in the final Step3 validation; renewable uncertainty is ignored for the reported checkpoint-only experiments.

## Files

- `system_param.csv`: canonical system table using the shared final-case schema.
- `RES_param.csv`: canonical renewable trajectory table using the shared final-case schema.
- `DC_param.csv`: canonical AIDC table using the shared final-case schema.
- `step1_param.csv`: canonical Step1 global parameters using the shared final-case schema.
- `step2_param.csv`: canonical Step2 global parameters using the shared final-case schema.
- `step3_param.csv`: canonical Step3 global parameters using the shared final-case schema.
- `dvfs_sweep.csv`: DVFS power/performance sweep table used by Step2.
- `pv_wind_profile_reference_hourly.csv`: hourly renewable profile reference.
- `case_modification_notes.csv`: concise provenance and case-edit notes.
- `case_modification_wind250_200_pmin90.csv`: stress-case modifications relative to the earlier case.
- `stress_parameter_summary.csv`: human-readable summary of final stress settings.
- `SHA256SUMS.txt`: SHA-256 checksums for the files in this folder.

## Notes

The canonical numerical inputs are the CSV files in this folder. The IEEE-14 base network topology is loaded from PYPOWER `case14`; this folder stores the experiment-specific parameter overlays used by the workflow.
