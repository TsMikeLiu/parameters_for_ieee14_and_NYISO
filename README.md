# Final Case Input Packages

This directory contains the two final case input packages intended for GitHub
archival and reproduction:

- `ieee14/`: final IEEE-14 case-study inputs.
- `nyiso/`: final reduced NYISO case-study inputs.

## Common Format

Each case folder uses the same six canonical CSV files:

1. `system_param.csv`
2. `RES_param.csv`
3. `DC_param.csv`
4. `step1_param.csv`
5. `step2_param.csv`
6. `step3_param.csv`

The six files have identical column headers and column order in both case
folders. Case-specific fields are retained as shared optional columns; when a
field is not used by a case, the corresponding cells are left blank.

## Core File Roles

- `system_param.csv`: generators, branch limits, storage assets, system load
  profile, and optional bus-level load profile rows.
- `RES_param.csv`: renewable lower, upper, and nominal trajectories by
  generator and period.
- `DC_param.csv`: AIDC nodes, training clusters, checkpoint settings, and
  inference demand.
- `step1_param.csv`: Step 1 global parameters.
- `step2_param.csv`: Step 2 global parameters.
- `step3_param.csv`: Step 3 global parameters.

## Row Types

`system_param.csv` uses these row types:

- `generator`
- `branch_limit`
- `storage_asset`
- `load_profile`
- `load_profile_bus`

`DC_param.csv` uses these row types:

- `ai_node`
- `training_cluster`
- `inference_demand`

## Integrity

Each case folder includes `SHA256SUMS.txt` for the files in that folder.
