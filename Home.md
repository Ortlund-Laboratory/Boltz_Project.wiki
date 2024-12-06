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

The default github project provides a number of examples which you can run to verify the installation. Note that you can refer to the [installation instructions](https://github.com/jwohlwend/boltz). It involves setting up a conda environment using Python 3.9 after which you can activate it and then do the installation via pip. Here is an example of how to do that. Note that you can install Boltz-1 on a non-GPU machine. It will run on a CPU but I didn't bother testing that.


```
# Create a conda environment
$ conda create --name boltz python=3.9
$ conda activate boltz

# Get the software
$ git clone https://github.com/jwohlwend/boltz.git
$ cd boltz; pip install -e .

$ boltz predict examples/ligand.fasta
```

For you trouble you will get the following structure in your home folder. Of course you can influence where the output files get written but for simplicity jsut accept the defaults. 

