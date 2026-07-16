# BEAMM-Dataset

This is the dataset for the ablation and physical tests conducted in conjunction with [BEAMM](https://github.com/beamm-map/beamm.git). The dataset is broken down into 3 folders with one of them being a submodule from the Abdul-Raouf et al. dataset.

## Data storage

All the data is stored in `csv` files. Each file has the data in columns that are named `x,y,z,Bx,By,Bz` where `x,y,z` is the positions and `Bx,By,Bz` is the magnetic field from the simulated or physical hardware. The only difference is in the gridded ground truth file `physical/ground_truth_grid.csv`. It includes a `scalar_mag` value in the 4th column, after which the magnetic field is included.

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
 ┣ 📂physical (**Physical hardware dataset**)
 ┃ ┣ 📜ground_truth_grid.csv
 ┃ ┗ 📜hardware_raw values.csv
```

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
