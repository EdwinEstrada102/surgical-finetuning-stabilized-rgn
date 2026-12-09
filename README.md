# Stabilizing Relative Gradient Norm Learning Rates for Surgical Fine-Tuning under Frost Corruption

This repo provides starter code for the Stabilized RGN solution for the following paper published at ICLR 2023: 
> [Surgical Fine-Tuning Improves Adaptation to Distribution Shifts](https://openreview.net/pdf?id=APuPRxjHvZ).

The purpose of this repo is to provide a sample implementation of Stabilized RGN. Here I provide some sample code for running on CIFAR-C datasets.
The fine-tuning pipeline is all in `main.py` with argument configs for the datasets in `config/`.

## Environment

Create an environment with the following command:
```
conda env create -f conda_env.yml
```

Before running the following, download the data ([CIFAR-10C](https://zenodo.org/record/2535967)) and update the paths in the configs accordingly.

## Running Auto-RGN on Windows
```
python main.py --config-name=cifar-10c args.train_n=1000 args.seed=0 data.corruption_types=[frost]  wandb.use=False args.auto_tune=RGN args.epochs=15

```

## Running Stabilized RGN on Windows
```
python main.py --config-name=cifar-10c args.train_n=1000 args.seed=0 data.corruption_types=[frost]  wandb.use=False args.auto_tune=stabilized_rgn args.epochs=15

```

