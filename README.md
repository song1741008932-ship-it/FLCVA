



This public edition contains seven runnable methods: FedAvg, Benign Update
Aggregation (BUA), FLTrust, FLAME, RFA, DeepSight  and FLCVA.

## Installation and usage

Install the dependencies with `python -m pip install -r requirements.txt`.
Run these commands from the project root:


`--params` is required. Specify the method with `--method` or set
`method: <name>` at the top level of the YAML file.
`--method` takes precedence. Available values are
`fedavg`, `bua`, `fltrust`, `flame`, `rfa`, and `deepsight`.



## DeepSight reproduction

We did not find a public reference implementation released by the original authors. We independently reimplemented DeepSight for the E-MNIST ECBA experiments in [methods/deepsight.py](methods/deepsight.py) based on the method described by Rieger et al. [DeepSight: Mitigating Backdoor Attacks in Federated Learning Through Deep Model Inspection (NDSS 2022)](https://www.ndss-symposium.org/wp-content/uploads/2022-156-paper.pdf)
