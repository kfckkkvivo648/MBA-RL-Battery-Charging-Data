# MBA-RL battery charging data

This dataset contains **8,467 measured discharge samples** from three lithium-ion cells, the corresponding model fits, and **540 simulated charging evaluations**. Two additional simulations provide current and state-of-charge (SOC) time series. All CSV files use UTF-8, a header row and a decimal point. SOC values are fractions between 0 and 1 unless a column specifies percentages.

Start with [the summary by method](charging/summary.csv) for aggregate results or [the individual evaluations](charging/evaluations.csv) for paired comparisons.

## Data files

| File | Rows | What each row represents |
| --- | ---: | --- |
| [cells/discharge.csv](cells/discharge.csv) | 8,467 | One discharge sample with measured and predicted voltage (V) and temperature (°C) |
| [cells/fit_summary.csv](cells/fit_summary.csv) | 3 | One cell, its cycling history, sample counts and root mean square errors |
| [cells/parameters.csv](cells/parameters.csv) | 24 | One physical parameter per cell, with its unit and fitted or fixed status |
| [charging/conditions.csv](charging/conditions.csv) | 16 | Initial SOC of each cell and ambient temperature for one validation or test condition |
| [charging/evaluations.csv](charging/evaluations.csv) | 540 | One method, training seed and test condition |
| [charging/by_seed.csv](charging/by_seed.csv) | 45 | One method and seed, averaged over 12 test conditions |
| [charging/by_condition.csv](charging/by_condition.csv) | 108 | One method and test condition, averaged over five seeds |
| [charging/summary.csv](charging/summary.csv) | 9 | One configuration, summarized across five training runs |
| [charging/paired_endpoints.csv](charging/paired_endpoints.csv) | 2 | Final cell SOCs for two configurations evaluated with the same seed and condition |
| [examples/soc.csv](examples/soc.csv) | 4,682 | Cell SOCs and their population standard deviation for a single sample (1 Hz) |
| [examples/current.csv](examples/current.csv) | 52 | Currents applied to the three cells during one 90 s interval |
| [examples/events.csv](examples/events.csv) | 2 | First balance, end of charging and zero-current hold for each example |

## Discharge measurements and calibration

The three Samsung 40T 21700 cells have a nominal capacity of 4 Ah. Cell 1 is the reference. Its prior cycle count is unspecified, so the field is blank. Cells 2 and 3 had undergone 140 and 260 cycles, respectively. The subscripts 1, 2 and 3 identify the same cells throughout the dataset.

Calibration used a single-particle model with electrolyte and a lumped thermal model. The time axis assumes one second per sample, and the fit assumes a discharge current of 5 A. The available instrument metadata did not independently confirm these assumptions.

Use rows with `covered = 1` to calculate the root mean square error for each signal and cell. The final measurement for cell 1 has no matching prediction. Its measured values are preserved and both prediction fields are blank. The fit therefore covers 8,466 samples.

## Charging evaluations

Each configuration has five training seeds (7, 17, 27, 37 and 47) and the same 12 test conditions. Four additional conditions were reserved for validation. Join the evaluations to the initial states by `condition_id`. Match methods by both `seed` and `condition_id`.

| Comparison | Rows to select in the method column |
| --- | --- |
| Six learning controllers | MBA-RL, Base QMIX, Shared IQL, Centralized DQN, Discrete MAPPO, Continuous MAPPO |
| Incremental ablation | Base QMIX, QMIX + Ref., MBA-RL |
| Base QMIX component tests | Base QMIX, Shared IQL, No parameter sharing, No balancing reward |

Each evaluation appears once. The configuration without a mixer uses the same records as Shared IQL. The label **QMIX + Ref.** identifies the variant with the shared reference alone. For the paired endpoints, use seed 7 and condition `E3_test_001`.

### Conditions and metrics

The simulated ambient temperature was 25 °C. Current limits were 0 to 7.5 A per cell, with 0.5 A increments for discrete controllers. Every 90 s, the controller checked whether all three cells had reached at least 0.90 SOC with a population standard deviation of at most 0.02. When both conditions held, a 270 s hold at zero current tested whether they persisted. The upper limits were 4.2 V, 35.85 °C and 0.95 SOC per cell.

- **time_score_s** is the time to the qualifying decision point for a completed test. Unsuccessful tests receive 5,400 s.
- **imbalance_soc_s** is the integral of the population standard deviation of the three SOC fractions over the recorded charge, sampled at 1 Hz. It includes periods below the balance threshold. Both time and imbalance exclude the hold.
- **mean_soc_sd_pp** is 100 times the integral divided by the completed charging duration. It is expressed in percentage points and left blank for unsuccessful tests.
- **completed** and **within_limits** are separate binary indicators in the evaluation file. A value of 1 means the criterion was met. The aggregate files report counts. **completion_pct** uses all 60 tests per configuration.

To reproduce the summary, average the time score and accumulated imbalance over the 12 conditions for each seed, then calculate the mean and sample standard deviation of the five seed means. The 540 rows include all 26 unsuccessful evaluations. Use the seed as the unit of replication for comparisons across training runs.

## Two additional charging examples

Examples A and B use the MBA-RL policy from the first training run (seed 7). They are separate from the 12 test conditions. Match each SOC sample to its example and time. Current intervals include their start and exclude their end. Positive current denotes charging.

The first balance time is the first one-second sample with SOC standard deviation at most 0.02. The end of charging is the first decision point satisfying both the balance and minimum SOC criteria. The SOC file includes the boundary sample in the charge phase, followed by 270 samples during the hold. The events file reports the minimum SOC and maximum SOC standard deviation across the hold, including the boundary.
