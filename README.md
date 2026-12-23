# ABM-Random-Forest
Contains the Random Forest sensitivity analysis workflow for VUA Lab biomaterial ABMs

## Overview
This workflow follows the same overall steps as the Random Forest (RF) sensitivity analysis procedure described in [Garg et al., 2019](https://pmc.ncbi.nlm.nih.gov/articles/PMC6675024/). The previous workflow can be found at [https://github.com/VF-ABM/RF-SPOTPY](https://github.com/VF-ABM/RF-SPOTPY).

Random Forest (RF) is a machine learning algorithm that optimizes weighted trees from input parameters. For each parameter, RF computes its mean decrease in impurity; i.e., how much splits on that parameter reduce prediction error across all trees (variance for regression, the Gini index for classification). Ranking parameters by this value shows which ones the ABM outputs depend on most.

### Requirements
Packages required for the Python scripts are listed in `requirements.txt`, which can be pip installed directly:
```
pip install -r requirements.txt
```
The RF workflow requires Python 3 and the packages numpy, pandas, scipy, matplotlib, seaborn, scikit-learn and openpyxl.

### ABM version
The results from this workflow were first generated with [IVDBM-ABM commit `b8a0ca6`](https://github.com/megmuni/IVDBM-ABM/commit/b8a0ca6). `simulation_config.template.json` in this repo is the template from that commit. It has the initial parameter set, without additional parameters in `biology.probability_terms` section added later during optimization.

For brand new runs, replace it with the [current template](https://github.com/megmuni/IVDBM-ABM/blob/main/configFiles/simulation_config.template.json) from the main repo. Part 1B varies every numeric line under `biology` that has a trailing `//` comment, in order, so `parameters.xlsx` (its rows and their order) and `n_par` in Part 1A must be updated to match the new template. Part 1B stops with a mismatch error if the counts differ.
<br>

## Step 1: Generate randomly sampled parameter sets as ABM input
### Part 1A: Sample parameters to use as ABM input (`1a_sample_generate.py`)
The following settings can be edited:
| Variable    | Default             | Description                                                                                                                                            |
|-------------|---------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| input_file  | `"parameters.xlsx"` | Input file listing all parameters, default/mean values, SD, lower and upper bounds, type of distribution to sample from, and whether or not to vary it |
| sheet_name  | `"Sheet1"` | Sheet of `input_file` to read |
| output_file | `"input_home.xlsx"` | Output file for matrix of sampled parameters                                                                                                           |
| n_iter      | `100`                | Number of parameter sets (samples) to generate                                                                                                                            |
| n_par       | `67`                | Number of parameters                                                                                                                                   |
| rng_seed    | `None`              | Set an int here for reproducibility, or leave None                                                                                                     |

### Part 1B: Turn sampled parameters into config files to use as ABM input (`1b_generate.py`)
The output from 1A (`input_home.xlsx`) is used as input for this script. It outputs a directory called `samples`, which contains `n_iter` config files (`sample1.json`, `sample2.json`, ...) following the structure of `simulation_config.template.json`.

<br>

## Step 2: Generate data with the ABM, using the sampled parameters, for RF to learn from
### Part 2A: Running the model on the cluster
1. If your sampled parameters (the folder "samples") are not in the ABM-Random-Forest repo by default, manually upload them to the cluster
   using the [Globus file manager](https://globus.alliancecan.ca).
1. Edit the `SBATCH` settings and other variables in the settings block to align with your file paths and names.
1. Run RF_ABM.sh (`sbatch RF_ABM.sh`). The script will copy executables over from your ABM directory, submit simulation jobs (in batches)
   for each of the sampled parameter sets, and collect the output into `output/output_home/` as `output_<N>.csv`.
1. Download the ABM outputs (`/output/output_home/`) and place the `output_home` folder next to `2b_process_output.py`.

### Part 2B: Preparing the output data (`2b_process_output.py`)
The following settings can be edited:
| Variable            | Default                      | Description                                                                                                                                            |
|---------------------|------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| n_samples           | `100`                         | Number of RF runs that were executed (matches n_iter in Part 1A)                                                                                       |
| output_dir          | `"output_home"`              | Where the output_<N>.csv files live (from the ABM in Part 2A)                                                                                          |
| input_home_file     | `"input_home.xlsx"`          | Produced by Part 1A                                                                                                                                    |
| filtered_input_file | `"input_home_filtered.xlsx"` | Will create a new (filtered) input_home file if necessary, if there are bad runs that need to be excluded from RF                                      |
| bad_samples_log     | `"bad_samples.txt"`          | Text log of excluded samples and the reason for each         |
| TIMEPOINT_ROWS      | day0, day1, day2, day3, day6, day7   | 0-based row of each timepoint in the ABM output. One tick is 30 minutes, so day *d* is row 48·*d*. Add or uncomment entries as needed         |
| min_file_size_bytes | `None`                       | Optional: treat output files smaller than this as failed runs                                                                                          |

Outputs:
- One `<key>.xlsx` file per `TIMEPOINT_ROWS` entry (e.g. `day3.xlsx`), with one row per good sample
- `input_home_filtered.xlsx`: sampled parameters for the good samples only
- `bad_samples.txt`: which samples were excluded and why

The first column of the timepoint files and of `input_home_filtered.xlsx` is `sample_num`, so rows can be matched between them. Steps 3 and 4 drop this column before running RF.

<br>

## Step 3: Perform RF sensitivity analysis (`3_randomforest.py`)
The following settings can be edited:
| Variable    | Default             | Description                                                                                                                               |
|-------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| random_seed | `1`                 | Random seed for reproducibility                                                                                                           |
| n_trees     | `500`               | Number of trees to use in Random Forest (n should be large enough to converge, but will take longer for very large n)                     |
| input_file  | `"input_home_filtered.xlsx"` | Cleaned/filtered input file                                                                                                      |
| day_files   | `{"day1": "day1.xlsx", ...}` | Labels (keys) and timepoint files (values) to run RF on; the files are the ones written by Part 2B                               |
| model_type  | `"regression"`      | "regression" for continuous outcomes; "classification" treats every value of Y as its own category (equivalent to factor() in R)         |
| top_n_plot | `10` | How many parameters to show in each bar chart |

1. Choose which days and which output(s) you want to run RF on (e.g., collagen, cell type, etc.) For example, if you select `day1.xlsx` and `day3.xlsx` in `day_files` and select `collagen` in `outcomes` in `main()`, the results are giving you the significance of each parameter to the amount of collagen in the model at Day 1 and 3. Indices of the biomarkers are 0-based NOT including the first column, the sample number
1. The script runs RF for every outcome × timepoint and makes:
- `correlation_heatmap.png`: parameter correlations
- `varimp_<outcome>_<day>.png`: one per outcome and day, showing the top `top_n_plot` parameters by mean decrease in impurity
- `importance_heatmap_<outcome>.png`: one per outcome, showing importance across timepoints (rows = days)

<br>

## Step 4: Create a summary sheet (`4_summary_sheet.py`)
This script produces rf_results_summary.xlsx with one sheet per timepoint of interest. In each sheet, parameters are ranked by importance for each biological outcome of interest. Each sheet also has a Top 10 block as well as parameters in common for two or three metrics.
The following settings can be edited:
| Variable     | Default                      | Description                                                                                       |
|--------------|------------------------------|---------------------------------------------------------------------------------------------------|
| random_seed  | `1`                          | Same as Step 3                                                                                    |
| n_trees      | `500`                        | Same as Step 3                                                                                    |
| model_type   | `"regression"`               | Same as Step 3                                                                                    |
| input_file   | `"input_home_filtered.xlsx"` | Cleaned/filtered input file                                                                       |
| summary_file | `"rf_results_summary.xlsx"`  | Name of the output workbook                                                                       |
| day_files    | `{"Day 3": "day3.xlsx", ...}` | Sheet names (keys) and timepoint files (values) to summarise; sheet order follows this order     |
| outcomes     | `{"aggrecan": 6, ...}`       | Which outputs you ran RF on and want to rank parameters by in the sheet (same 0-based indexing as Step 3) |
| top_n        | `10`                         | How many parameters for the Top "N" block in the sheet                                            |

<br>

## License
This project is licensed under the *[licence name]* license; see [LICENSE](LICENSE).
