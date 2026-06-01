# Final NYISO Case Parameters

This folder contains the final NYISO test-case input parameters used for the
paper case-study experiments.

Source snapshot:

`python_DCOPF_caseNYISO/input_case`

Files:

- `nyiso_v2_mpc.mat`: MATPOWER/PYPOWER network case.
- `system_param.csv`: canonical system table using the shared final-case schema.
- `RES_param.csv`: canonical renewable trajectory table using the shared final-case schema.
- `DC_param.csv`: canonical AIDC table using the shared final-case schema.
- `step1_param.csv`: canonical Step 1 global parameters using the shared final-case schema.
- `step2_param.csv`: canonical Step 2 global parameters using the shared final-case schema.
- `step3_param.csv`: canonical Step 3 global parameters using the shared final-case schema.
- `SHA256SUMS.txt`: SHA-256 checksums for the files in this folder.

Key final settings:

- Horizon: 96 periods, 15 minutes per period.
- Network: modified NYISO case with 11 buses and 12 branches in the reduced
  MATPOWER case used by the workflow.
- Generator set: 39 thermal generators and 8 renewable generators.
- Storage set: 6 storage assets.
- Branch 4-5 transfer limit: 300 MW.
- Step 3 load-shedding penalty: 10000 $/MWh.
- Step 3 renewable curtailment penalty: 200 $/MWh.
- Redispatch cost factor: 0.12 times generator energy cost, with a 1.0
  minimum energy-cost base.
- System reserve requirements: 1500 MW up reserve and 1500 MW down reserve in
  each period.
- Renewable uncertainty budget: 0. The NYISO validation isolates checkpoint
  timing uncertainty.
- Checkpoint injection duration: 2 periods.

Bus 4 final resources:

- Gas generator `gen19`: Pmin 400 MW, Pmax 1000 MW, 15-minute ramp 100 MW.
- Hydro generator `gen20`: Pmin 0 MW, Pmax 800 MW, 15-minute ramp 200 MW.
- Nuclear generator `gen33`: fixed 1000 MW output, ramp 0 MW.
- Wind generator `gen42`: Pmax 1200 MW; nominal profile ranges from 800 MW to
  1150 MW.
- Storage `ESS_B4`: 200 MW charge/discharge power, 120-480 MWh SOC range,
  initial SOC 300 MWh, charge/discharge cost 1 $/MWh.

Bus 4 AIDC checkpoint setup:

- 9 training AIDCs at bus 4, each with one pre-training cluster.
- Each bus-4 training AIDC has 215 MW facility nominal power and 186.9565 MW
  GPU-side capacity under PUE 1.15.
- First checkpoint periods: 1, 3, 9, 10, 15, 7, 8, 6, 12.
- Checkpoint interval: 16 periods.
- Checkpoint duration: 2 periods.
- Timing tolerance: 1 period.
- Retained power ratio during checkpoint: 0.18.

The folder is intended to be self-contained as the final parameter package for
GitHub archival and reproduction of the NYISO case setup.
