This Wiki captures experiments with the [Boltz-1 project](https://github.com/jwohlwend/boltz). From the Github project:

> Boltz-1 is the state-of-the-art open-source model that predicts the 3D structure of proteins, RNA, DNA, and small molecules; it handles modified residues, covalent ligands and glycans, as well as condition the generation on pocket residues.

While this is a recently released project there have been lots of changes to it all of which have been announced on the project Slack Channel which is quite active. I'm documenting in part most of the experimentation I have done as a reference for future work. Boltz-1 could be considered a competitor to Chai-1 as well as Alphafold so we'll need to pay attention to any improvements to those projects. This is a very fertile area of research so expert improvements to all related projects.

# Environment 

The initial release of Boltz-1 made some assumptions about what kind of GPU you might need to experience success with the software. I tried running the examples on enterprise1 and the runs immediately failed. In communicating with the Boltz team they suggested using a GPU with at least 24 GiB though my runs still failed. I then used an AWS instance which had a GPU with 48GiB of GPU RAM. 

The team decided to implement a chunking mechanism which allows one to run examples on less equipped GPUs. I did pull in the new version on enterprise1 and they still failed but rather than troubleshoot that I then decided to focus on the larger memory GPUs.

To this end, I selected a g6e.2xlarge AWS instance which has an NVIDIA L40S with 48 GiB of memory. I experienced few problems on this setup except when running examples with long amino acid strings. 

# Goals

One of the main goals of Boltz-1 as well as Alphafold and Chai-1 is to predict a structure given a sequence. Obviously, if this works well then it's quite an innovation. Even better is the idea that one can accomplish this prediction without needing to first align a query sequence to other sequences. I can say that this is a mixed bag in terms of performance. So what happens is you give it one or more sequences in a .fasta file (or a .YAML file for more flexibility) and run a prediction on it.

By default no effort is made to perform any alignment. Once the run is complete it will create a results folder (whose name you can influence at run time) that will contain a prediction folder among other things. There will be a .cif (or a PDB if you specify that output type) as well as a confidence file that presents key metrics. These will tell you how well you did.


# Getting Started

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

Aha! So we see that this looks very much like a typical FASTA file though in reality it isn't. Notice that the nomenclature here starts with a single letter though as far as I know, a more descriptive label could be used. The rest of the first line has a field separator "|". Note that there is a specifier for the location of an alignment file in the a3m format. In my view this is a hint that you should probably be using alignments. More on this later. Let's just run the example though

```

```