Config files
---------------------------

In order to run the pipeline you will need to write two yaml config files.

## local.yaml
The first will contain the paths to your executables as well as the Drop-Seq tools folder.
```
TMPDIR: /path/to/temp
PICARD: /path/to/picard/dist/picard.jar
DROPSEQ: /path/to/Drop-seq_tools-1.12
STAREXEC: /path/to/STAR/bin/Linux_x86_64/STAR
FASTQCEXEC: /path/to/fastqc
CORES: X

```
Please note the "space" after the semi-colon, is needed for the yaml to work.

* TMPDIR is the temp folder on the disk with enough space

Note: I had some issues because I had not enough space on / so I added a temp folder to fix that. If you have the same problem, this TMPDIR variable won't make the change for the calls inside the drop-seq-tools. You have to edit all the *.sh files in the drop-seq tools and add it manually there.
* PICARD is the path to the picard.jar
* DROPSEQ is the path to the folder of Drop-Seq tools
* STAREXEC is the path to the STAR executable
* FASTQCEXEC is the path to fastqc executable
* CORES is the number of cores you want to use in the pipeline (snakemake is great at balancing tasks!)


## config.yaml