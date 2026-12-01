# MT-ST-MEGAN

Code accompanying the preprint **Multitask Neural Networks for Multi-Solvent Solubility
Prediction: Joint Learning with Lipophilicity, Melting Point, and Hydration Free Energy**
(P. Kalhor, 2026).
Preprint: https://doi.org/10.26434/chemrxiv.15012822/v1
This repository contains the script used to train multitask (MT) and single-task (ST)
[MEGAN](https://arxiv.org/abs/2211.13236) graph neural network models on solubility (LogS),
LogP, melting point and hydration free energy datasets.
## Citation

```bibtex
@misc{kalhor2026multitask,
  author    = {Kalhor, Payam},
  title     = {Multitask Neural Networks for Multi-Solvent Solubility Prediction: Joint Learning with Lipophilicity, Melting Point, and Hydration Free Energy},
  year      = {2026},
  publisher = {ChemRxiv},
  doi       = {10.26434/chemrxiv.15012822/v1},
  url       = {https://doi.org/10.26434/chemrxiv.15012822/v1},
  note      = {Preprint}
}
```
## Related repositories

This repository is part of a set of repositories accompanying the preprint
(https://doi.org/10.26434/chemrxiv.15012822/v1):

- [MT-DNN](https://github.com/payamkalhor/MT-DNN): multitask DNN with multi-objective Bayesian optimisation for the 19 tasks.
- [MT-ST-MEGAN](https://github.com/payamkalhor/MT-ST-MEGAN): multitask and single-task MEGAN model.
- [ST-GATv2](https://github.com/payamkalhor/ST-GATv2): single-task GATv2 models.
- [ST-Models](https://github.com/payamkalhor/ST-Models): single-task RF, GPR, SVR and DNN (hyperparameters taken from selected MT-DNN) baselines.
- [ST-DNN-Full](https://github.com/payamkalhor/ST-DNN-Full): single-task DNN model with the hyperparameters optimized fully with multi-objective Bayesian optimisation.
## Attribution

The training script is based on the MEGAN multitask code by Jonas Teufel
([aimat-lab/megan_multitask](https://github.com/aimat-lab/megan_multitask), MIT License) and
uses the [graph_attention_student](https://github.com/aimat-lab/graph_attention_student)
package. It was modified here for the MT vs. ST study. The original copyright notice is
kept in `LICENSE` and in the script header.

If you use this code, please also cite the MEGAN paper:

J. Teufel, L. Torresi, P. Reiser, P. Friederich, *MEGAN: Multi-Explanation Graph Attention Network*, arXiv:2211.13236.

## Requirements

Python packages: `graph-attention-student`, `visual_graph_datasets`, `pycomex`, `kgcnn`,
`tensorflow`, `scikit-learn`, `matplotlib`, `numpy`.

## Usage

1. Prepare the dataset in the Visual Graph Dataset (VGD) format. A VGD is a folder in which every
   molecule is stored as a graph (a JSON file) together with an image. It is created from a CSV file
   with one column of SMILES strings and one or more columns of target values (empty cells for
   missing values), using the dataset generation tools described in the README of
   https://github.com/aimat-lab/megan_multitask and the `visual_graph_datasets` package. For a
   single-task run, use one target column; for the multitask run, use all target columns of the study.
   2. Set `VISUAL_GRAPH_DATASET_PATH` and the target settings (`TARGET_NAMES`,
   `REGRESSION_REFERENCE`, `REGRESSION_LIMITS`, `NUM_TARGETS`) at the top of
   `vgd_multitask_megan.py`.
3. Run `python vgd_multitask_megan.py`.

Results (metrics, plots, a LaTeX table) are written to `results/vgd_multitask_megan/`.

## Data
This repository does **not** include the datasets. The 19 tasks are 16 solubility (LogS)
datasets, LogP, melting point and hydration free energy. The original source and citation of
every dataset are given in the preprint (see Citation above), in the section describing the
data (Table 1). Each dataset has to be obtained from its original source
under that source's licence and converted into the Visual Graph Dataset format (see the
`visual_graph_datasets` package).

Data from Reaxys (the `Reaxys_Acetone`, `Reaxys_Benzene` and `Reaxys_Ethanol` tasks) are
proprietary and are not redistributed. Users with a Reaxys licence can retrieve them from Reaxys.

The task names used in the script (for example `FreeSolv`, `delaney`, `MP`, `LogP`) are
listed in `TARGET_SETTINGS` in `vgd_multitask_megan.py`.
## License

MIT License, see `LICENSE`. Copyright (c) 2023 Jonas Teufel, (c) 2026 Payam Kalhor.
