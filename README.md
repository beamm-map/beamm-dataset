# BEAMM-Dataset

This is the dataset for the ablation and physical tests conducted in conjunction with [BEAMM](https://github.com/beamm-map/beamm.git). The dataset is broken down into 3 folders with one of them being a submodule from the Abdul-Raouf et al. dataset.

## Data storage

All the data is stored in `csv` files. Each file has the data in columns that are named `x,y,z,Bx,By,Bz` where `x,y,z` is the positions (m) and `Bx,By,Bz` is the magnetic field (uT) from the simulated or physical hardware. The only difference is in the gridded ground truth file `physical/ground_truth_grid.csv`. It includes a `scalar_mag` value in the 4th column, after which the magnetic field is included. The files in `hardware/` are copied as recorded on the robot, see below.

## Organization

The dataset is organized as follows:

``` md
📦beamm-dataset
 ┣ 📂curl_free (**Ablation Dataset used for validating physics constraint**) 
 ┃ ┣ 📜curl_free_test.csv
 ┃ ┗ 📜curl_free_train.csv
 ┣ 📂large-scale-magnetic-mapping
 ┃ ┣ 📂corridor (**UNUSED**)
 ┃ ┣ 📂simu1D2D3D (**SoTA head-head comparison**)
 ┃ ┃ ┣ 📜simu1D_training.csv
 ┃ ┃ ┣ 📜simu2D_training.csv
 ┃ ┃ ┣ 📜simu3D_training.csv
 ┃ ┃ ┗ 📜simu_test.csv
 ┣ 📂simulated (**Noise-seeded simulations for the ablation and continual results**)
 ┃ ┣ 📂dipole_spiral, dipole_lawnmower, dipole_revisit, dipole_tileserp
 ┃ ┣ 📂simu3d_slabs
 ┃ ┗ 📂simu3d_batch
 ┣ 📂physical (**Physical hardware survey**)
 ┃ ┣ 📜ground_truth_grid.csv
 ┃ ┗ 📜hardware_raw values.csv
 ┗ 📂hardware (**Hardware trials, 3 paths x 5 runs**)
   ┣ 📜plan.csv, trial_log.csv, hardware_constants.env
   ┣ 📂paths
   ┗ 📂trials
```

## Simulated data (`simulated/`)

These are the sets behind the batch (ablation) and continual tables. The field, the dipole placement and the paths are fixed. Only the measurement noise is redrawn, once per noise seed `k` in 0 to 9, so a run with seed `k` should use `seed_k/train.csv` and torch seed `k`. Each set has

| File | Content |
|---|---|
| `meta.json` | noise level, the units to give BEAMM (`norm_length_m`, `norm_field_scale_uT`, `noise_var_uT2`), and for the dipole sets the dipole positions and moments |
| `seed_k/train.csv` | training samples in acquisition order with the noise of seed `k` |
| `train_batch.csv` | the update (batch) each training row belongs to, the same for every seed |
| `test.csv` | noise-free field on the test grid, the same for every seed |
| `test_region.csv` | the region (earliest batch) of each test point, `-1` for points far from the path |

The dipole sets (`dipole_spiral`, `dipole_lawnmower`, `dipole_revisit`, `dipole_tileserp`) are 12 dipoles on a uniform background, with a noise standard deviation of 0.2 uT (variance 0.04 uT^2), scored on a 41 x 41 grid at z = 0. `dipole_revisit` is a spiral (16 batches) followed by a lawnmower (16 batches) over the same area. `dipole_tileserp` is a single-pass serpentine used for the tile-boundary test. `simu3d_slabs` is the Simu3D training set (1000 rows, noise standard deviation 0.1 uT) sorted along x into 5 slabs, with the 21 x 21 x 21 Simu3D test grid. `simu3d_batch` holds the 1000 Simu3D training rows in file order for the batch (ablation) protocol, and its `meta.json` gives the 80/20 split. The test field is the Simu3D test grid in `simu3d_batch/test.csv`.

## Hardware data (`hardware/`)

15 valid trials of a TurtleBot4 with a QUSpin QTFM magnetometer in a motion capture volume: 5 runs of each of 3 paths (spiral, lawnmower, random walk), at 5 Hz with a speed of 0.1 m/s. Each folder `trials/trial_NN_<path>` contains the output of the mapping node on the robot:

| File | Content |
|---|---|
| `raw_data.csv` | the samples in acquisition order, columns `x,y,z,Bx,By,Bz` (m, uT, no header), position from motion capture |
| `sample_stamps.csv` | the time of each sample (Unix s) |
| `bounds.csv` | lower and upper corner `x,y` of the mapped area (m) |
| `mean_map.csv`, `std_map.csv` | the final map of the robot on a 100 x 100 grid over the bounds, `[ix, iy]` with y fastest, columns `Bx,By,Bz` (uT) |
| `coverage_area.json`, `history.json`, `updates.jsonl` | the area covered and the timing and sampler records of each update |
| `node_params.json`, `trial.json`, `follower.json` | the settings of the mapper and the path follower |

`plan.csv` gives the path and mapper seed of each trial, `trial_log.csv` the log of the campaign and `hardware_constants.env` the constants chosen before the first trial (the noise variance 0.005 uT^2, the length 0.5 m and the field scale 27 uT). The three path files are in `paths/`. Trials 10 and 15 were run twice. The first runs were excluded because the magnetometer stream stopped before the end of the run (`FAILED` in `trial_log.csv`), and `trials/trial_10_random_walk` and `trials/trial_15_random_walk` are the repeats. Every trial has 4 to 6 % of its samples stale, from magnetometer dropouts of up to 13 s. The ROS bags, the calibration and pilot runs are not included. The lab and user names in the recorded paths and the operator column were replaced by `user`.

## Citation

If you use parts of the dataset in your own work please cite

``` bibtex
@article{Pending Acceptance}
```

``` bibtex
@InProceedings{abdul-raouf_large_2024,
  title =   {Large Scale Mapping of Indoor Magnetic Field by Local and Sparse Gaussian Processes},
  author =       {Abdul-Raouf, Iad and Gay-Bellile, Vincent and Joly, Cyril and Bourgeois, Steve and Paljic, Alexis},
  booktitle =   CORL,
  pages =   {2104--2119},
  year =   {2024},
  volume =   {270},
  series =   {Proceedings of Machine Learning Research},
  publisher =    {PMLR},
  url =   {https://proceedings.mlr.press/v270/abdul-raouf25a.html},
  abstract =   {Magnetometer-based indoor navigation uses variations in the magnetic field to determine the robot’s location. For that, a magnetic map of the environment has to be built beforehand from a collection of localized magnetic measurements. Existing solutions built on sparse Gaussian Process (GP) regression do not scale well to large environments, being either slow or resulting in discontinuous prediction. In this paper, we propose to model the magnetic field of large environments based on GP regression. We first modify a deterministic training conditional sparse GP by accounting for magnetic field physics to map small environments efficiently. We then scale the model on larger scenes by introducing a local expert aggregation framework. It splits the scene into subdomains, fits a local expert on each, and then aggregates expert predictions in a differentiable and probabilistic way. We evaluate our model on real and simulated data and show that we can smoothly map a three-story building in a few hundred milliseconds.}
}
```
