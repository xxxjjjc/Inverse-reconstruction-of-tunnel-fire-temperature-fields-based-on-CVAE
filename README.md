# Inverse-reconstruction-of-tunnel-fire-temperature-fields-based-on-CVAE
Source code of paper “Inverse reconstruction of tunnel fire temperature fields from sparse ceiling measurements using a CVAE-based latent data prior”

# Reproduction notes

This repository is organized as a Python package named cvae_pdev3.

Recommended directory layout:

  repo_root/
  ├── cvae_pdev3/
  │   ├── data/
  │   ├── models/
  │   ├── losses/
  │   ├── scripts/
  │   ├── bash/
  │   └── indexes/
  ├── README.md
  ├── README_REPRODUCE.md
  └── requirements.txt

Set environment variables before running scripts:

  cd /path/to/repo_root

  export PYTHONPATH=/path/to/repo_root
  export PROJ=/path/to/repo_root/cvae_pdev3
  export DATA_DIR=/path/to/pdata

Raw FDS .npy files are not included.

Large *.pkl index files are also not included. Please rebuild them using:

  python -m cvae_pdev3.data.build_index \
    --data_dir /path/to/pdata \
    --out_dir /path/to/repo_root/cvae_pdev3/indexes

The main sensor configurations used in the paper are:

  stride4   -> 121 ceiling sensors
  stride8   -> 61 ceiling sensors
  stride16  -> 31 ceiling sensors
  stride24  -> 21 ceiling sensors
  stride48  -> 11 ceiling sensors

The main compared models are:

  Baseline U-Net
  CVAE-no-PDE
  CVAE-PDE003
  CVAE-PDEv3

Important note:

Some scripts may still contain absolute paths from the original server environment.

Before running on a new machine, search for the following strings:

  <CODE_ROOT>
  <CODE_ROOT>

Then replace them with your own paths, or modify the scripts to use environment variables.

