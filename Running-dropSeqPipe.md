Context
-----------------------
The pipeline is supposed to be cloned for one experiment. It can contain multiple runs (aka batches) as you can easily add new samples when recieving new data and run the same commands. This will simply run the pipeline on the newly added data and recreate reports as well as plots containing all the samples.

Example: You run 2 biological conditions with 2 replicates. This makes up for 4 samples. Assume a simple dropseq protocol with only human cells.
* 0: You sequence the data and recieve the 8 files (two files per sample) and set up the pipeline
* 1: You run the pipeline with the command: `snakemake --use-conda --cores N` (N being the number of cores available)
* 2: You see that there is an issue with the protocol and you modify it
* 3: You create a new set of libraries and sequence them (same 2x2 design)
* 4: You add the new files in the data folder and edit the samples.csv to add missing samples.
* 5: You run the pipeline as you did the first time. `snakemake --use-conda --cores N`
* 6: This will run the new samples only and recreate the reports as well as the BC_drop and yield plots.
* 7: It is now easy to compare the impact of your change in the procotol

Data
----------------
The raw data from the sequencer should be stored in the data folder like this:
```
data/sample1_R1.fastq.gz
data/sample1_R2.fastq.gz
data/sample2_R1.fastq.gz
data/sample2_R2.fastq.gz
```
*Note: In DropSeq or ScrbSeq you expect a paired sequencing. R1 will hold the information of your barcode and UMI, R2 will hold the 3' end of the captured mRNA.*


Once everything is in place, you can run the pipeline using the normal snakemake commands.

Activating the conda env
---------------------------
Before running the pipeline we have to activate the environment we created earlier:

`source activate dropSeqPipe`

When you are done you can deactivate the environment with  `source deactivate`

Running the pipeline (TLDR version)
----------------------------

For a simple single cell run you only need to run: `snakemake --cores X --use-conda`
This will run the whole pipeline and use the X number of cores you gave to it.


Running the pipeline
---------------------------------

I highly recommend to take a [look at the options](http://snakemake.readthedocs.io/en/latest/) that are available since I won't cover everything here.


Modes
------------------------------
You have two main ways to run the pipeline.

You can either just run `snakemake --use-conda` in the root folder containing your experiment and it will run everything without stopping.

You can also run each step separately. The main advantage of the second way is that you are able to fine tune your parameters based on the results of fastqc, filtering, mapping quality, etc...
I would suggest using the second approach when you work on a new protocol and the first one when you are confident of your parameters.

There are seven different modes available and to run one specifically you need to call the mode.

Example: To run the `qc` mode: `snakemake --cores 8 qc --use-conda`
You can also run multiple modes at the same time if you want: `snakemake --cores 8 qc filter --use-conda`

### Single species:
* `meta`: Generates all the subsequent references files and STAR index needed to run the pipeline. You can run this alone if you just want to create the meta-data file before running a new set of data.
* `qc`: Creates fastqc reports of your data.    
* `filter`: Go from sample_R1.fastq.gz to sample_filtered.fastq.gz ready to be mapped to the genome.  This step filters out your data for low quality reads and trims adapter you provided in the FILTER section.
* `map`: Go from sample_filtered.fastq.gz to the sample_final.bam read to extract the expression data. This maps the data to the genom.
* `extract`: Extract the expression data. You'll get a umi and a count expression matrix from your whole experiment.

### Mixed species
The next two step are only necessary for mixed experiment. Note that you can't just run `snakemake` for a mixed experiment but you have to run `snakemake extract-species` instead.
* `split-species`: Poduces the species plot and the species specific barcode list for extract-species.
* `extract-species`: Extract the expression data. You'll get a umi and a count expression matrix from your whole experiment/specie in the summary folder.

If you want all the plots for mixed experiment, you have to call all the modes:  `snakemake --cores 8 qc filter map split_species extract_species --use-conda`

Barcode whitelist
---------------------
In protocols such as SCRBseq, you know the expected barcodes sequences. This pipeline also does allow the use of known barcodes instread of a number of expected cells.
In order to use this functionnality you just need to add a `barcodes.csv` file at the root of the experiment folder and run the pipeline as usual.

Advanced options
-------------------
If you have some specific adapters that are not present by default in the ones in the `templates` folder, you can add whatever adapters you want to trim (as many as you need) following the fasta syntax in any fasta files proposed. Be sure to specify it properly in the config.yaml at `FILTER:IlluminaClip`

Further options
---------------------
* `--cores X` Use this argument to use X amunt of cores available.
* `--notemp` Use this to not delete all the temporary files. Without this option, only files between steps are kept. Use this option if you are troobleshooting the pipeline or you want to analyze in between files yourself.
* `--dryrun` Use this to check out what is going to run if you run your command. This is nice to check for potential missing files.


Running on clusters
----------------------------------
There is a file in the `templates` called `cluster.yaml`. This can be used to modify ressources needed for your data. I generally recommand moving the file to the root of the folder so that it doesn't get replaced by updates.

Bellow is an example of running on a cluster using the template file `cluster.yaml` on SLURM.

```
snakemake --cluster 'sbatch -n {cluster.n}  -t {cluster.time} --clusters=CLUSTERNAME --output={cluster.output}' --jobs N --cluster-config cluster.yaml --use-conda --local-cores C
```

* N: is the number of jobs you are allowed to run at the same time
* C: is the local-cores of the host machine. A few simple rules are gonna be run locally (not sent to nodes) because they are not that heavy (mostly plotting)
* CLUSTERNAME: the name of the cluster you want to use


Folder Structure
-----------------------
This is the folder structure you get in the end:
```
/path/to/your/experiment/
| -- data/
| -- envs/
| -- images/
| -- logs/
| -- -- cluster/
| -- plots/
| -- reports/
| -- rules/
| -- scripts/
| -- summary/
| -- templates/
| CHANGELOG.md
| LICENSE.txt
| README.md
| Snakefile
| environment.yaml
| samples.csv
| config.yaml
| barcodes.csv
```

* `data/` Contains all your samples as well as the intermediary files
* `envs/` Contains envs for rule specific (to be completed in the future)
* `images/` Contains images for the wiki
* `logs/` Contains all the logfiles generated by the pipeline
* `logs/cluster` Contains all the logfiles generated by the cluster
* `plots/` Contains all the plots generated by the pipeline
* `reports/` Contains all the reports generated by the pipeline
* `rules/` Contains all the rules necessary to the pipeline
* `scripts/` Contains all the scripts necessary to the pipeline
* `summary/` Contains all the files you might use for downstream analysis (contains barcodes selected per sample per species, final umi/counts expression matrix)
* `CHANGELOG.md` Changelogs
* `LICENSE.txt` Licence
* `README.md` Readme
* `Snakefile` Main snakemake file tha runs the subrules
* `environment.yaml` File needed to install the nexessary packages to run the pipeline via miniconda
* `samples.csv` File containing sample details
* `config.yaml` File containing pipeline parameters as well as system parameters

