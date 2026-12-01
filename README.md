# E-MNIST ECBA baseline experiments

[简体中文](README.zh-CN.md)

This public edition contains six runnable methods: FedAvg, Benign Update
Aggregation (BUA), FLTrust, FLAME, RFA, and DeepSight.
The FLCVA module includes update preparation, norm clipping, and weighted
aggregation. Comments outline the reserved clustering, validation, and
selection steps. The CLI reports that these steps are unavailable when FLCVA
is selected.

## Installation and usage

Install the dependencies with `python -m pip install -r requirements.txt`.
Run these commands from the project root:


`--params` is required. Specify the method with `--method` or set
`method: <name>` at the top level of the YAML file.
`--method` takes precedence. Available values are
`fedavg`, `bua`, `fltrust`, `flame`, `rfa`, and `deepsight`.

The IID and Non-IID presets load the corresponding clean round-35 checkpoint
and run rounds 36 through 250. Outputs are saved under
`results/<split>/<method>/run_001/` and subsequent numbered directories.

The project bundles the EMNIST digits data, ARDIS data, and both clean
checkpoints. For GitHub, install Git LFS before staging these files or
cloning the repository. The CUDA card is selected by the zero-based
`gpu` setting. Client training uses the configured positive number of
parallel workers.

`params/pretraining/iid.yaml` and `params/pretraining/noniid.yaml`
record how the bundled clean checkpoints were trained. The runner uses
them to verify the checkpoint metadata. Use `params/iid.yaml` or
`params/noniid.yaml` with `--params` to run the ECBA experiment.

`test_result.csv` records clean accuracy and `poison_test_result.csv`
records attack success by round.

## DeepSight reproduction

We did not find a public reference implementation released by the original authors. We independently reimplemented DeepSight for the E-MNIST ECBA experiments in [methods/deepsight.py](methods/deepsight.py) based on the method described by Rieger et al. [DeepSight: Mitigating Backdoor Attacks in Federated Learning Through Deep Model Inspection (NDSS 2022)](https://www.ndss-symposium.org/wp-content/uploads/2022-156-paper.pdf)
