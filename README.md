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
The experiments were run with Python 3.10.6, TensorFlow 2.9.1, graph-attention-student 0.11.0,
visual-graph-datasets 0.8.0 and pycomex 0.8.0. The exact versions of the other packages were not
recorded.

## Usage

1. Prepare a visual graph dataset (VGD): a folder of molecular graphs with their target values. See
   https://github.com/aimat-lab/megan_multitask and the `visual_graph_datasets` package for how to
   create one from a CSV file.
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

The data (16 of the 19 tasks) are available on Zenodo: https://doi.org/10.5281/zenodo.24731798.
The files contain the SMILES strings and target values; convert them to a visual graph dataset as
described under Usage. Since the three Reaxys-derived targets are not part of the public data,
remove `Reaxys_ethanol`, `Reaxys_Benzene` and `Reaxys_Acetone` from `SELECTED_TARGETS` in
`vgd_multitask_megan.py` for runs on the public data, and keep the order of the remaining targets
the same as the order of the columns in your dataset.
## License

MIT License, see `LICENSE`. Copyright (c) 2023 Jonas Teufel, (c) 2026 Payam Kalhor.
