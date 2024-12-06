The default github project provides a number of examples which you can run to verify the installation. Note that you can refer to the [installation instructions](https://github.com/jwohlwend/boltz). It involves setting up a conda environment using Python 3.9 after which you can activate it and then do the installation via pip. Here is an example of how to do that. Note that you can install Boltz-1 on a non-GPU machine. It will run on a CPU but I didn't bother testing that since it is likely to be comparatively very slow. I suppose if your sequence isn't very long then it might not be.


```
# Create a conda environment

$ conda create --name boltz python=3.9
$ conda activate boltz

# Get the software

$ git clone https://github.com/jwohlwend/boltz.git
$ cd boltz; pip install -e .

# See the various options

$ boltz predict --help

Usage: boltz predict [OPTIONS] DATA

  Run predictions with Boltz-1.

Options:
  --out_dir PATH               The path where to save the predictions.
  --cache PATH                 The directory where to download the data and
                               model. Default is ~/.boltz.
  --checkpoint PATH            An optional checkpoint, will use the provided
                               Boltz-1 model by default.
  --devices INTEGER            The number of devices to use for prediction.
                               Default is 1.
  --accelerator [gpu|cpu|tpu]  The accelerator to use for prediction. Default
                               is gpu.
  --recycling_steps INTEGER    The number of recycling steps to use for
                               prediction. Default is 3.
  --sampling_steps INTEGER     The number of sampling steps to use for
                               prediction. Default is 200.
  --diffusion_samples INTEGER  The number of diffusion samples to use for
                               prediction. Default is 1.
  --write_full_pae             Whether to dump the pae into a npz file.
                               Default is True.
  --write_full_pde             Whether to dump the pde into a npz file.
                               Default is False.
  --output_format [pdb|mmcif]  The output format to use for the predictions.
                               Default is mmcif.
  --num_workers INTEGER        The number of dataloader workers to use for
                               prediction. Default is 2.
  --override                   Whether to override existing found predictions.
                               Default is False.
  --seed INTEGER               Seed to use for random number generator.
                               Default is None (no seeding).
  --use_msa_server             Whether to use the MMSeqs2 server for MSA
                               generation. Default is False.
  --msa_server_url TEXT        MSA server url. Used only if --use_msa_server
                               is set.
  --msa_pairing_strategy TEXT  Pairing strategy to use. Used only if
                               --use_msa_server is set. Options are 'greedy'
                               and 'complete'
  --help                       Show this message and exit.

```

So if you are in the folder resulting from the above procedure guide you will be in the "boltz" folder which contains the following files:

```
$ ls
LICENSE		docs		pyproject.toml	src
README.md	examples	scripts		tests
```

Let's pick some examples to run. Let's look at one of the files in the examples folder:

```
$cat examples/prot.fasta

>A|protein|./examples/msa/seq2.a3m
QLEDSEVEAVAKGLEEMYANGVTEDNFKNYVKNNFAQQEISSVEEELNVNISDSCVANKIKDEFFAMISISAIVKAAQKKAWKELAVTVLRFAKANGLKTNAIIVAGQLALWAVQCG%              
```

Aha! So we see that this looks very much like a typical FASTA file though in reality it isn't. Notice that the nomenclature here starts with a single letter though as far as I know, a more descriptive label could be used. The rest of the first line has a field separator "|". Note that there is a specifier for the location of an alignment file in the a3m format. In my view this is a hint that you should probably be using alignments. More on this later. Let's just run the example. 

```
$ boltz predict examples/prot.fasta --output_format="pdb"


Downloading the CCD dictionary to /Users/tico/.boltz/ccd.pkl. You may change the cache directory with the --cache flag.
Downloading the model weights to /Users/tico/.boltz/boltz1_conf.ckpt. You may change the cache directory with the --cache flag.
Checking input data.
Running predictions for 1 structure
Processing input data.
100%|██████████████████████████████████████████████████████████████████| 1/1 [00:00<00:00, 16.02it/s]
GPU available: False, used: False
TPU available: False, using: 0 TPU cores
HPU available: False, using: 0 HPUs
/Users/tico/opt/anaconda3/envs/boltz/lib/python3.9/site-packages/pytorch_lightning/trainer/connectors/logger_connector/logger_connector.py:75: Starting from v1.9.0, `tensorboardX` has been removed as a dependency of the `pytorch_lightning` package, due to potential conflicts with other packages in the ML ecosystem. For this reason, `logger=True` will use `CSVLogger` as the default logger, unless the `tensorboard` or `tensorboardX` packages are found. Please `pip install lightning[extra]` or one of them to enable TensorBoard support by default
/Users/tico/opt/anaconda3/envs/boltz/lib/python3.9/site-packages/pytorch_lightning/trainer/connectors/data_connector.py:419: Consider setting `persistent_workers=True` in 'predict_dataloader' to speed up the dataloader worker initialization.
Predicting DataLoader 0: 100%|█████████████████████████████████████████| 1/1 [01:24<00:00,  0.01it/s]Number of failed examples: 0
Predicting DataLoader 0: 100%|█████████████████████████████████████████| 1/1 [01:24<00:00,  0.01it/s]
```

The model weights will be downloaded the first time and stored in a cache folder for subsequent runs. So let's see what results look like. By default it will create a folder called **boltz_results_prot** so named because the input sequence was **prot.fasta**. Okay what do we have there. 

```
# in the boltz folder

$ ls boltz_results_prot
lightning_logs	msa		predictions	processed

$ ls boltz_results_prot/predictions/prot/
confidence_prot_model_0.json	prot_model_0.cif
plddt_prot_model_0.npz		prot_model_0.pdb

$ cat boltz_results_prot/predictions/prot/confidence_prot_model_0.json
(boltz) tico@ticos-mbp boltz % cat boltz_results_prot/predictions/prot/confidence_prot_model_0.json
{
    "confidence_score": 0.7742378115653992,
    "ptm": 0.6947495341300964,
    "iptm": 0.0,
    "ligand_iptm": 0.0,
    "protein_iptm": 0.0,
    "complex_plddt": 0.7941098809242249,
    "complex_iplddt": 0.0,
    "complex_pde": 0.6917294859886169,
    "complex_ipde": 0.0,
    "chains_ptm": {
        "0": 0.6947495341300964
    },
    "pair_chains_iptm": {
        "0": {
            "0": 0.6947495341300964
        }
    }
}
```

You can tell from this prediction that the confidence is okay but not necessarily great. Still, the next step would be to compare the output structure file "prot_model_0.pdb" against a known structure to see how well it might align. 