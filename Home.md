This Wiki captures experiments with the [Boltz-1 project](https://github.com/jwohlwend/boltz). From the Github project:

Note that we have recently implemented Boltz-2 as part of a project which received support from the [NNAIR mechanism](https://www.nsf.gov/focus-areas/ai/nairr#about-the-nairr-pilot-bcb)  which "is a proof-of-concept for the eventual full-scale NAIRR". In out case we applied for an received a NNAIR Startup allocation which provides for three months of access to generate preliminary data and fledgling pipelines for affinity ligand binding experiments. We intend to apply for a followup NNAIR Pilot project.

> Boltz-1 is the state-of-the-art open-source model that predicts the 3D structure of proteins, RNA, DNA, and small molecules; it handles modified residues, covalent ligands and glycans, as well as condition the generation on pocket residues.

While this is a recently released project there have been lots of changes to it all of which have been announced on the project Slack Channel which is quite active. I'm documenting most of the experimentation I have done as a reference for future work. Boltz-1 can be considered a competitor to Chai-1 as well as Alphafold so we'll need to pay attention to any improvements to those projects. This is a very fertile area of research so expect improvements to all related projects. 

# Environment 

The initial release of Boltz-1 made some assumptions about what kind of GPU you might need to experience success with the software. I tried running the examples on enterprise1 and the runs immediately failed. In communicating with the Boltz team they suggested using a GPU with at least 24 GiB though my runs still failed. I then used an AWS instance which had a GPU with 48GiB of GPU RAM. 

The team decided to implement a chunking mechanism which allows one to run examples on less equipped GPUs. I did pull in the new version on enterprise1 and they still failed but rather than troubleshoot that I then decided to focus on the larger memory GPUs. I'll circle back around to test lower mem GPUs at some point.

For a test environment I selected a g6e.2xlarge AWS instance running Ubuntu which has an NVIDIA L40S with 48 GiB of memory. I experienced few problems on this setup except when running examples with long amino acid strings. This is a problem with any deep learning based approach to structure prediction so it is not unique to Boltz-1.

Technically Boltz-1 can run on a CPU though it will likely be quite slow by comparison to running on a GPU.

# Goals

A main goal of Boltz-1 (and Alphafold and Chai-1) is, given a sequence(s), to predict a structure. Obviously, if this works well then it's quite an innovation. Even better is the idea that one can accomplish this prediction without needing to first align a query sequence to other sequences. That said, using alignments as part of the prediction will likely give a better result than if not using them.

The way Boltz-1 handles input sequences is to accept a form of FASTA files in which the header line can refer to a protein identifier and a pointer to a local alignment file in the boltz folder. This means of course that someone took the trouble of getting the alignment and converted over to a .a3m file type. 

They have also introduced a nice option called **--use_msa_server** that looks at the input sequences, aligns them using a **mmseqs2** web server, and returns a result usable by Boltz-1. The botoom line is that if an alignment is available it will be used.

Once the run is complete it will create a results folder (whose name you can influence at run time) that will contain a prediction folder among other things. There will be a .cif (or a PDB if you specify that output type) as well as a confidence file that presents key metrics. These will tell you how well you did.

# Getting Started

The default Boltz github project repo provides a number of examples which you can run to verify the installation. Note that you can refer to the [installation instructions](https://github.com/jwohlwend/boltz). It involves setting up a conda environment using Python 3.9 after which you can activate it and then do the installation via pip. 

Here is an example of how to do that. Note that you can install Boltz-1 on a non-GPU machine. It will run on a CPU but I didn't bother testing that since it is likely to be comparatively very slow. I suppose if your sequence isn't very long then it might not be.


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

```
├── docs
│   ├── boltz1_pred_figure.png
│   ├── prediction.md
│   └── training.md
├── examples
│   ├── ligand.fasta
│   ├── ligand.yaml
│   ├── msa
│   ├── multimer.yaml
│   ├── prot_custom_msa.yaml
│   ├── prot.fasta
│   ├── prot_no_msa.yaml
│   └── prot.yaml
├── LICENSE
├── pyproject.toml
├── README.md
├── scripts
│   └── train
├── src
│   └── boltz
└── tests
    ├── model
    ├── test_regression.py
    └── test_utils.py
```

Let's pick some examples to run. Let's look at one of the files in the examples folder:

```
$ cat examples/prot.fasta

>A|protein|./examples/msa/seq2.a3m
QLEDSEVEAVAKGLEEMYANGVTEDNFKNYVKNNFAQQEISSVEEELNVNISDSCVANKIKDEFFAMISISAIVKAAQKKAWKELAVTVLRFAKANGLKTNAIIVAGQLALWAVQCG%              
```

```
>CHAIN_ID|ENTITY_TYPE|MSA_PATH
SEQUENCE
```

Aha! So we see that this looks very much like a typical FASTA file. Notice that the nomenclature here starts with a single letter typically for a chain ID.

The rest of the first line has a field separator "|". Note that there is a specifier for the location of an alignment file in the a3m format. In my view this is a hint that you should probably be using alignments. More on this later. Let's just run the example. 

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

You can tell from this prediction that the confidence is okay (~0.78) but not necessarily great. The next step would be to compare the output structure file "prot_model_0.pdb" against a known structure to see how well it might align. 

# A Control Case

Let's look at a control case by using a known protein called [7wj3](https://www.rcsb.org/structure/7WJ3) 

![screenshot_799](https://github.com/user-attachments/assets/197e06f0-9f55-4255-8c5e-6c663aea2781)

The sequence for this protein has a few supporting sequences which can be found [here](https://www.rcsb.org/structure/7WJ3). There is also a [reference PDB structure file](https://files.rcsb.org/view/7WJ3.pdb) we can use to determine if the predicted structure is any good. We'll need to adjust the headers for the sequences.

```
>7WJ3_1|Chain A|MHC class I protein|Homo sapiens (9606)
AGSHSMRYFSTSVSRPGRGEPRFIAVGYVDDTQFVRFDSDAASPRGEPRAPWVEQEGPEYWDRETQKYKRQAQTDRVSLRNLRGYYNQSEAGSHTLQWMFGCDLGPDGRLLRGYDQSAYDGKDYIALNEDLRSWTAADTAAQITQRKWEAAREAEQRRAYLEGTCVEWLRRYLENGKETLQRAEHPKTHVTHHPVSDHEATLRCWALGFYPAEITLTWQWDGEDQTQDTELVETRPAGDGTFQKWAAVVVPSGEEQRYTCHVQHEGLPEPLTLRWEP
>7WJ3_2|Chain B|Beta-2-microglobulin|Homo sapiens (9606)
AIQRTPKIQVYSRHPAENGKSNFLNCYVSGFHPSDIEVDLLKNGERIEKVEHSDLSFSKDWSFYLLYYTEFTPTEKDEYACRVNHVTLSQPKIVKWDRDM
>7WJ3_3|Chain C|4-mer lipopeptide|synthetic construct (32630)
GAAL

```

Make the following changes. Call the file something like *7wj3.fasta* and put it into the examples folder. Notice that unlike the previous example there are no pointers to an alignment file which will cause trouble because Boltz, without using a different format, wants a reference alignment. 

When you try to make a prediction using this file, it will bug you to use the **--use_msa_server** option that will conveniently use the online **mmseqs2** server to do alignments after which it will store them (one for each sequence) in .a3m files for use by Boltz. Very nice. Now if we wanted to do the prediction without any alignment files we could but that's to be considered later. 

```
>A|protein
AGSHSMRYFSTSVSRPGRGEPRFIAVGYVDDTQFVRFDSDAASPRGEPRAPWVEQEGPEYWDRETQKYKRQAQTDRVSLRNLRGYYNQSEAGSHTLQWMFGCDLGPDGRLLRGYDQSAYDGKDYIALNEDLRSWTAADTAAQITQRKWEAAREAEQRRAYLEGTCVEWLRRYLENGKETLQRAEHPKTHVTHHPVSDHEATLRCWALGFYPAEITLTWQWDGEDQTQDTELVETRPAGDGTFQKWAAVVVPSGEEQRYTCHVQHEGLPEPLTLRWEP
>B|protein
AIQRTPKIQVYSRHPAENGKSNFLNCYVSGFHPSDIEVDLLKNGERIEKVEHSDLSFSKDWSFYLLYYTEFTPTEKDEYACRVNHVTLSQPKIVKWDRDM
>C|protein
GAAL
```

Kick off the prediction


```
boltz predict examples/7wj3.fasta --output_format="pdb" --use_msa_server
```

And after it finishes, please check out the resulting confidence scores which are in a file named 

```
boltz_results_7wj3/predictions/7wj3/confidence_7wj3_model_0.json
```

Note that by convention the botlz results file will embed the name of the fasta file. If we look at the confidence file we see that we have a very high confidence result.

```
$ cat confidence_7wj3_model_0.json
{
    "confidence_score": 0.9708291292190552,
    "ptm": 0.9685191512107849,
    "iptm": 0.9710959792137146,
    "ligand_iptm": 0.0,
    "protein_iptm": 0.9710959792137146,
    "complex_plddt": 0.9707623720169067,
    "complex_iplddt": 0.9668031930923462,
    "complex_pde": 0.2885251045227051,
    "complex_ipde": 0.5972462296485901,
    "chains_ptm": {
        "0": 0.9647408723831177,
        "1": 0.9896025061607361,
        "2": 0.9732969403266907
    },
    "pair_chains_iptm": {
        "0": {
            "0": 0.9647408723831177,
            "1": 0.9643089771270752,
            "2": 0.7100814580917358
        },
        "1": {
            "0": 0.9753797054290771,
            "1": 0.9896025061607361,
            "2": 0.649968683719635
        },
        "2": {
            "0": 0.9237735867500305,
            "1": 0.898132860660553,
            "2": 0.9732969403266907
        }
    }
}
```

The next step would be to align the [known 7wj3 PDB structure file](https://files.rcsb.org/view/7WJ3.pdb) to the predicted structure and look at the RMSD value. The predicted structure will be located at:

```
boltz_results_7wj3/predictions/7wj3/7wj3_model_0.pdb
```

You can use something like PyMol to load the two structures and align them which is what I have done here. The computed RMSD is quite impressive. There should be little surprise here since we used all the sequences associated with the 7wj3 protein. 

```
Executive: RMSD =    1.261 (2727 to 2727 atoms)
```

Note that this is not always the case. Sometimes the confidence can be average at best but with a good RMSD - or vice versa.

![7wj3_and_7wj3_model](https://github.com/user-attachments/assets/0c5118d2-1ddd-41a0-b87a-e59da3eaa045)

A better test might be to use only one of those sequences to better mimic the protein design process. But this example serves as a conformation that Boltz did a good job here both in terms of confidence metrics and the RMSD. 


# Single Sequence Mode - 7wj3

So what happens if we use only the first sequence in the 7wj3 protein? Will the resulting predicted structure still be 
confidently predicted? Will the resulting predicted structure align well with the known reference structure. To test this I created
a new file called 7wj3_oneseq.fasta with just the first sequence. 

```
$ cat 7wj3_oneseq.fasta 

>A|protein
AGSHSMRYFSTSVSRPGRGEPRFIAVGYVDDTQFVRFDSDAASPRGEPRAPWVEQEGPEYWDRETQKYKRQAQTDRVSLRNLRGYYNQSEAGSHTLQWMFGCDLGPDGRLLRGYDQSAYDGKDYIALNEDLRSWTAADTAAQITQRKWEAAREAEQRRAYLEGTCVEWLRRYLENGKETLQRAEHPKTHVTHHPVSDHEATLRCWALGFYPAEITLTWQWDGEDQTQDTELVETRPAGDGTFQKWAAVVVPSGEEQRYTCHVQHEGLPEPLTLRWEP
```

Then I ran the prediction

```
$ boltz predict examples/7wj3_oneseq.fasta --output_format="pdb" --use_msa_server

```

The resulting Pymol alignment produces a RMSD of 1.148

```
PyMOL>align 7wj3, 7wj3_oneseq_model_0
 Match: read scoring matrix.
 Match: assigning 625 x 277 pairwise scores.
 MatchAlign: aligning residues (625 vs 277)...
 MatchAlign: score 1515.000
 ExecutiveAlign: 2251 atoms aligned.
 ExecutiveRMS: 88 atoms rejected during cycle 1 (RMSD=1.77).
 ExecutiveRMS: 75 atoms rejected during cycle 2 (RMSD=1.43).
 ExecutiveRMS: 59 atoms rejected during cycle 3 (RMSD=1.33).
 ExecutiveRMS: 46 atoms rejected during cycle 4 (RMSD=1.26).
 ExecutiveRMS: 52 atoms rejected during cycle 5 (RMSD=1.21).
 Executive: RMSD =    1.148 (1931 to 1931 atoms)
```

The resulting confidence estimates are lower but still remain solid (0.92 vs 0.97 from before).

```
cat confidence_7wj3_oneseq_model_0.json 
{
    "confidence_score": 0.9178860783576965,
    "ptm": 0.7670555114746094,
    "iptm": 0.0,
    "ligand_iptm": 0.0,
    "protein_iptm": 0.0,
    "complex_plddt": 0.9555937051773071,
    "complex_iplddt": 0.0,
    "complex_pde": 0.34046047925949097,
    "complex_ipde": 0.0,
    "chains_ptm": {
        "0": 0.7670555114746094
    },
    "pair_chains_iptm": {
        "0": {
            "0": 0.7670555114746094
        }
    }
}                            
```

Another question relates to what a prediction might look like if you do not provide an alignment or do NOT choose to use the **--use_msa_alignment** option? 

One would generally expect the metrics to be lower. To do this we'll also have to use the .yaml format of the sequence which though slightly more complicated provides more flexibility. I have created a file called **7wj3_oneseq_no_msa.yaml** with the following contents:

```
more 7wj3_oneseq_no_msa.yaml 
version: 1  # Optional, defaults to 1
sequences:
  - protein:
      id: A
      sequence: AGSHSMRYFSTSVSRPGRGEPRFIAVGYVDDTQFVRFDSDAASPRGEPRAPWVEQEGPEYWDRETQKYKRQAQTDRVSLRNLRGYYNQSEAGSHTLQWMFGCDLGPDGRLLRGYDQSAYDGKDYIALNEDLRSWTAADTAAQITQRKWEAAREAEQRRAYLEGTCVEWLRRYLENGKETLQRAEHPKTHVTHHPVSDHEATLRCWALGFYPAEITLTWQWDGEDQTQDTELVETRPAGDGTFQKWAAVVVPSGEEQRYTCHVQHEGLPEPLTLRWEP 
      msa: empty
```

Let's use this to make a prediction. Right from the beginning we get a message to expect a suboptimal result.

```
$ boltz predict examples/7wj3_oneseq_no_msa.yaml --output_format="pdb"

Checking input data.
Running predictions for 1 structure
Processing input data.
  0%| | 0/1 [00:00<?, ?it/s]
Found explicit empty MSA for some proteins, will run these in single sequence mode. Keep in mind that the model predictions will be suboptimal without an MSA.
100%|██████████████████████████████████████████████████████████████████| 1/1 [00:00<00:00, 21.72it/s]
GPU available: False, used: False
TPU available: False, using: 0 TPU cores
HPU available: False, using: 0 HPUs
/Users/tico/opt/anaconda3/envs/boltz/lib/python3.9/site-packages/pytorch_lightning/trainer/connectors/logger_connector/logger_connector.py:75: Starting from v1.9.0, `tensorboardX` has been removed as a dependency of the `pytorch_lightning` package, due to potential conflicts with other packages in the ML ecosystem. For this reason, `logger=True` will use `CSVLogger` as the default logger, unless the `tensorboard` or `tensorboardX` packages are found. Please `pip install lightning[extra]` or one of them to enable TensorBoard support by default
/Users/tico/opt/anaconda3/envs/boltz/lib/python3.9/site-packages/pytorch_lightning/trainer/connectors/data_connector.py:419: Consider setting `persistent_workers=True` in 'predict_dataloader' to speed up the dataloader worker initialization.
Predicting DataLoader 0: 100%|█████████████████████████████████████████| 1/1 [06:10<00:00,  0.00it/s]Number of failed examples: 0
Predicting DataLoader 0: 100%|█████████████████████████████████████████| 1/1 [06:10<00:00,  0.00it/s]
```

Let's see the confidence scores and RMSD:

```
$ cat confidence_7wj3_oneseq_no_msa_model_0.json 
{
    "confidence_score": 0.8251129388809204,
    "ptm": 0.6068431735038757,
    "iptm": 0.0,
    "ligand_iptm": 0.0,
    "protein_iptm": 0.0,
    "complex_plddt": 0.8796803951263428,
    "complex_iplddt": 0.0,
    "complex_pde": 0.7393447756767273,
    "complex_ipde": 0.0,
    "chains_ptm": {
        "0": 0.6068431735038757
    },
    "pair_chains_iptm": {
        "0": {
            "0": 0.6068431735038757
        }
    }
}
```

That's not too bad for not using an alignment. It went down to .85 from .92. What about RMSD?

```
align 7wj3, 7wj3_oneseq_no_msa_model_0
 Match: read scoring matrix.
 Match: assigning 625 x 277 pairwise scores.
 MatchAlign: aligning residues (625 vs 277)...
 MatchAlign: score 1515.000
 ExecutiveAlign: 2251 atoms aligned.
 ExecutiveRMS: 76 atoms rejected during cycle 1 (RMSD=7.42).
 ExecutiveRMS: 95 atoms rejected during cycle 2 (RMSD=6.85).
 ExecutiveRMS: 98 atoms rejected during cycle 3 (RMSD=6.24).
 ExecutiveRMS: 110 atoms rejected during cycle 4 (RMSD=5.61).
 ExecutiveRMS: 126 atoms rejected during cycle 5 (RMSD=4.87).
 Executive: RMSD =    3.958 (1746 to 1746 atoms)
```
![screenshot_800](https://github.com/user-attachments/assets/7c390a0a-7a50-4f93-b799-fc62e3b4e79a)


# Hap Proteins

In progress. These are the Fab9_H1 and Fab20_H5 proteins I got from the Ortlund lab. Let's start out with the following. We'll call it *fab20_H5.fasta *.

```
>A|protein
VQLQESGPGLVKPPGTLSLTCAVSGDSISSSNWWSWVRQPPGKGLEWIGEIYHSGSTNYNPSLKSRVTISVDKSKNQFSLKLSSVTAADTAVYYCARDSRLYCSGGSCYQKTPNFDSWG
>B|protein
SDIQMTQSPSSLSASVGDRVTITCRASQSISS
YLNWYQQKPGKAPKLLIYAASSLQSGVPSRFSGSGSGTDFTLTISSLQPE
DFATYYCQQSYSTRPITFGQGTRLEIK
>C|protein
DILEKTHNGKLCDLNGVKPLILKDCSVAGWLLGNPMCDEFIRVPEWSYIVERANPANDLCYPGSLNDYEELKHMLSRINHFEKIQYAYKIVKKGDSTIMKSGVEYGHCNTKCQTPVGAINSSMPFHNIHPLTIGECPKYVKSNKLVF
```

There is an associated structure with it so we can compare against the generated PDB file from the model.

```
boltz predict examples/fab20_H5.fasta --output_format="pdb" --override --use_msa_server --out_dir=~/results/fab20_full_result

```

Here is the confidence file results

```
{
    "confidence_score": 0.7809105515480042,
    "ptm": 0.640510082244873,
    "iptm": 0.5003253817558289,
    "ligand_iptm": 0.0,
    "protein_iptm": 0.5003253817558289,
    "complex_plddt": 0.8510568141937256,
    "complex_iplddt": 0.742305338382721,
    "complex_pde": 1.023943543434143,
    "complex_ipde": 8.814315795898438,
    "chains_ptm": {
        "0": 0.9496440887451172,
        "1": 0.9832311272621155,
        "2": 0.9269335269927979
    },
    "pair_chains_iptm": {
        "0": {
            "0": 0.9496440887451172,
            "1": 0.9240279793739319,
            "2": 0.09610895067453384
        },
        "1": {
            "0": 0.9547415971755981,
            "1": 0.9832311272621155,
            "2": 0.09093964099884033
        },
        "2": {
            "0": 0.159917950630188,
            "1": 0.16285595297813416,
            "2": 0.9269335269927979
        }
    }
}

```

So the supplied PDB is called "interface_Model.pdb" and the generated model is called fab20_H5_model_0.pdb. Loading them into Pymol and aligning them yields a computed RMSD =  1.114 (858 to 858 atoms). So while the confidence metrics aren't good the RMSD isn't bad.


![screenshot_824](https://github.com/user-attachments/assets/66080454-6d75-47c1-b33b-81da2a53d4f9)


Let's look at Fab9_H1. we'll need to rework the headers

```
Full_Length_Sequence
>HA_GA_H1
MKAILVVMLYTFTTANADTLCIGYHANNSTDTVDTVLEKNVTVTHSVNLLEDKHNGKLCKLRGVAPLHLGQCNIAGWILGNPECESLSTARSWSYIVETSNSDNGTCFPGDFINYEELREQLSSVSSFERFEIFPKTSSWPNHDSDNGVTAACSHAGARSFYKNLIWLVKKGKSYPKINQTYINDKGKEVLVLWGIHHPPTITDQESLYQNADAYVFVGTSRYSKKFKPEIATRPKVRDQAGRMNYYWTLVEPGDKITFEATGNLVAPRYAFTMEKEAGSGIIISDTPVHDCNATCQTPEGAINTSLPFQNVHPITIGKCPKYVRSTKLRLATGLRNVPSIQSRGLFGAIAGFIEGGWTGMVDGWYGYHHQNDQGSGYAADLKSTQNAIDKITNKVNSVIEKMNTQFTAVGKEFNHLEKRIENLNKKVDDGFLDVWTYNAELLVLLENERTLDYHDSNVKNLYEKVRHQLKNNAKEIGNGCFEFYHKCDNTCMESVKNGTYDYPKYSEEAKLNREKIDGVKLDSTRIYQGYIPEAPRDGQAYVRKDGEWVLLSTFLGSGGKPIPNPLLGLDSTRTG

>FLU21_511_D29_2A04 light (Fab9)
MAWTPLWLTLLTLCIGSVVSSELTQDPAVSVALGQTVRMTCQGDSLRRYYASWYQQKPGQAPVVVMYGKHNRPSGIPDRFSGSSSGNTASLTITGAQAEDEADYYCTSRDSSANHWLFGGGTKLTVLRQPKAAPSVTLFPPSSEELQANKATLVCLISDFYPGAVTVAWKADSSPVKAGVETTTPSKQSNNKYAASSYLSLTPEQWKSHRSYSCQVTHEGSTVEKTVAPTECS

>FLU21_511_D29_2A04 Heavy (Fab9)
MDILCSTLLLLTVPSWVSSQVTLRESGPALVKPTQTLTLTCTFSGFSLSTSGMCVSWIRQPPGKALEWLALVDWDGEEYYRTSLKTRLTISKDTSKNQVVLTMTNMDPVDTATYYCVRSYYDNSASYYFDFWGQGTLVTVSSASTKGPSVFPLAPSSKSTSGGTAALGCLVKDYFPEPVTVSWNSGALTSGVHTFPAVLQSSGLYSLSSVVTVPSSSLGTQTYICNVNHKPSN


Interface_Sequence
>HA_GA_H1
DKHNGKLCKLRGVAPLHLGQCNIAGWILGNPECESLSTARSWSYIVETSNSDNGSSFERFECSHAGARSFYKNAGSGIIISDTPVHDCNATCQTPEGAIV


>FLU21_511_D29_2A04 light (Fab9)
SSELTQDPAVSVALGQTVRMTCQGDSLRRYYASWYQQKPGQAPVVVMYGKHNRPSGIPDRFSGSSSGNTASLTITGAQAEDEADYYCTSRDSSANHWLFGGGTKLTVLRQ

>FLU21_511_D29_2A04 Heavy (Fab9)
QVTLRESGPALVKPTQTLTLTCTFSGFSLSTSGMCVSWIRQPPGKALEWLALVDWDGEEYYRTSLKTRLTISKDTSKNQVVLTMTNMDPVDTATYYCVRSYYDNSASYYFDFWGQGTLVTVSS
```

Make them palatable for Boltz

```
>A|protein
MKAILVVMLYTFTTANADTLCIGYHANNSTDTVDTVLEKNVTVTHSVNLLEDKHNGKLCKLRGVAPLHLGQCNIAGWILGNPECESLSTARSWSYIVETSNSDNGTCFPGDFINYEELREQLSSVSSFERFEIFPKTSSWPNHDSDNGVTAACSHAGARSFYKNLIWLVKKGKSYPKINQTYINDKGKEVLVLWGIHHPPTITDQESLYQNADAYVFVGTSRYSKKFKPEIATRPKVRDQAGRMNYYWTLVEPGDKITFEATGNLVAPRYAFTMEKEAGSGIIISDTPVHDCNATCQTPEGAINTSLPFQNVHPITIGKCPKYVRSTKLRLATGLRNVPSIQSRGLFGAIAGFIEGGWTGMVDGWYGYHHQNDQGSGYAADLKSTQNAIDKITNKVNSVIEKMNTQFTAVGKEFNHLEKRIENLNKKVDDGFLDVWTYNAELLVLLENERTLDYHDSNVKNLYEKVRHQLKNNAKEIGNGCFEFYHKCDNTCMESVKNGTYDYPKYSEEAKLNREKIDGVKLDSTRIYQGYIPEAPRDGQAYVRKDGEWVLLSTFLGSGGKPIPNPLLGLDSTRTG
>B|protein
MAWTPLWLTLLTLCIGSVVSSELTQDPAVSVALGQTVRMTCQGDSLRRYYASWYQQKPGQAPVVVMYGKHNRPSGIPDRFSGSSSGNTASLTITGAQAEDEADYYCTSRDSSANHWLFGGGTKLTVLRQPKAAPSVTLFPPSSEELQANKATLVCLISDFYPGAVTVAWKADSSPVKAGVETTTPSKQSNNKYAASSYLSLTPEQWKSHRSYSCQVTHEGSTVEKTVAPTECS
>C|protein
MDILCSTLLLLTVPSWVSSQVTLRESGPALVKPTQTLTLTCTFSGFSLSTSGMCVSWIRQPPGKALEWLALVDWDGEEYYRTSLKTRLTISKDTSKNQVVLTMTNMDPVDTATYYCVRSYYDNSASYYFDFWGQGTLVTVSSASTKGPSVFPLAPSSKSTSGGTAALGCLVKDYFPEPVTVSWNSGALTSGVHTFPAVLQSSGLYSLSSVVTVPSSSLGTQTYICNVNHKPSN
>D|protein
DKHNGKLCKLRGVAPLHLGQCNIAGWILGNPECESLSTARSWSYIVETSNSDNGSSFERFECSHAGARSFYKNAGSGIIISDTPVHDCNATCQTPEGAIV
>E|protein
SSELTQDPAVSVALGQTVRMTCQGDSLRRYYASWYQQKPGQAPVVVMYGKHNRPSGIPDRFSGSSSGNTASLTITGAQAEDEADYYCTSRDSSANHWLFGGGTKLTVLRQ
>F|protein
QVTLRESGPALVKPTQTLTLTCTFSGFSLSTSGMCVSWIRQPPGKALEWLALVDWDGEEYYRTSLKTRLTISKDTSKNQVVLTMTNMDPVDTATYYCVRSYYDNSASYYFDFWGQGTLVTVSS
```

Now run this prediction. This will take a while because it will engage the MSA server for each sequence.

```
boltz predict examples/fab9_H1_full.fasta --output_format="pdb" --override --use_msa_server --out_dir=~/results/fab9_H1_full
```

```
more ~/results/fab9_H1_full/boltz_results_fab9_H1_full/predictions/fab9_H1_full/confidence_fab9_H1_full_model_0.json 
{
    "confidence_score": 0.7446733713150024,
    "ptm": 0.5502250790596008,
    "iptm": 0.4536948502063751,
    "ligand_iptm": 0.0,
    "protein_iptm": 0.4536948502063751,
    "complex_plddt": 0.8174179792404175,
    "complex_iplddt": 0.829441249370575,
    "complex_pde": 1.7866802215576172,
    "complex_ipde": 15.994755744934082,
    "chains_ptm": {
        "0": 0.7623424530029297,
        "1": 0.8326964378356934,
        "2": 0.8272334933280945,
        "3": 0.9317331910133362,
        "4": 0.9911593198776245,
        "5": 0.9919071793556213
    },
    "pair_chains_iptm": {
        "0": {
            "0": 0.7623424530029297,
            "1": 0.40000274777412415,
            "2": 0.3825724422931671,
            "3": 0.14204226434230804,
            "4": 0.3250024914741516,
            "5": 0.3329189121723175
        },
        "1": {
            "0": 0.45984068512916565,
            "1": 0.8326964378356934,
            "2": 0.7946140170097351,
            "3": 0.30881181359291077,
            "4": 0.27752724289894104,
            "5": 0.36911603808403015
        },
        "2": {
            "0": 0.4295606315135956,
            "1": 0.7616667151451111,
            "2": 0.8272334933280945,
            "3": 0.3125621974468231,
            "4": 0.3487243950366974,
            "5": 0.2942517101764679
        },
        "3": {
            "0": 0.1435062140226364,
            "1": 0.35389217734336853,
            "2": 0.3656890094280243,
            "3": 0.9317331910133362,
            "4": 0.3892790675163269,
            "5": 0.36735638976097107
        },
        "4": {
            "0": 0.43488988280296326,
            "1": 0.2903176248073578,
            "2": 0.41131532192230225,
            "3": 0.36211395263671875,
            "4": 0.9911593198776245,
            "5": 0.6746476292610168
        },
        "5": {
            "0": 0.4340364634990692,
            "1": 0.4321899116039276,
            "2": 0.3069722652435303,
            "3": 0.35053277015686035,
            "4": 0.6693217158317566,
            "5": 0.9919071793556213
        }
    }
}

```

```
pymol -c -q -d "load Whole_complex_Model.pdb, ref; load fab9_H1_full_model_0.pdb, mov; align mov, ref; rms_cur mov, ref" 
Executive: RMSD =   36.535 (7803 to 7803 atoms)

```

# Partial Alignments

In progress. How to take a prediction from a single sequence prediction and build it up to a confidently rated structure.

# Doing your own alignments locally

In progress. So Boltz-1 can take your sequences and create MSAs / a3m for you by using an online **mmseqs2** server. This is very convenient though it does not necessarily guarantee a great results. It's probably better than what you would get if you don't use ANY alignment. 

It is possible to install mmseqs2 locally along with a number of databases to create alignments which can be referred to on your local machine. The advantage here is that you can get a more comprehensive alignment (I think) that would improve your prediction. The tradeoff is that you will need to host the alignment pipeline and make sure the translation over to a3m happens in a way that is palatable to Boltz-1. 

# Boltz-2

Boltz-2 was provided as an update with various features over Boltz-1 - Please go to the [home page](https://boltz.bio/boltz2) for the project to see what those are. I think [this blog](https://www.rowansci.com/blog/boltz2-faq) also has information on improvements and optimizations. For now I'm simply updating this Wiki to show how I installed it. This isn't the only way to do it but I got it to work using the following approach. Note that this example relates specifically to Affinity Binding and is one supplied in the github source for the Boltz project. Boltz can provide other capabilities (see above).

```
# Create a conda environment

$ conda create --name boltz2 python=3.12
$ conda activate boltz2

(boltz2) (yourid) $ pip install boltz -U

(boltz2) (yourid) $ pip show boltz
Name: boltz
Version: 2.1.1

# Clone the github to get the example files

(boltz2) (yourid) $ git clone https://github.com/jwohlwend/boltz.git

# See the various options

(boltz2) (yourid) $ cd boltz

(boltz2) (yourid) $ boltz predict examples/affinity.yaml --use_msa_server
```

Depending on where you run this you will see various messages about dependencies and libraries being present (or not). As long as you don't get error messages then let it rip. In terms of analyzing information look at the above information for Boltz-1. Obviously if you are learning things about Boltz-2 and wish to share them then this is the place to do it so feel free to edit the Wiki.

The above example will dump results into ~/boltz/boltz_results_affinity Of course you can use arguments to redirect output to specific folders as you prefer.