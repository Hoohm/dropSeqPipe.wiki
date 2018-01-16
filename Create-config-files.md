# Config file and sample file
---------------------------

In order to run the pipeline you will need to complete the config.yaml file and create a samples.csv file.

## 1. config.yaml - Executables, system and experiment parameters
The config.yaml contains the paths to the the Drop-Seq tools wrapper, paths to references and parameters for each step of the pipeline.
```
LOCAL:
    TMPDIR: /path/to/temp/folder/
    DROPSEQ-wrapper: /path/to/drop-seq-tools-wrapper.sh
    MEMORY: 2g
META:
    species:
        - HUMAN
        - MOUSE
    species_ratio: 0.2
    reference_file: Genome.reference.fasta  
    annotation_file: Annotation.gtf
    reference_folder: /path/to/reference/folder/
FILTER:
    SeqAdapters: TruSeq3-PE.fa
    5PrimeSmartAdapter: CACACTCTTTCCCTACACGACGC
    Cell_barcode:
        start: 1
        end: 12
        min_quality: 30
        num_below_quality: 0
    UMI:
        start: 13
        end: 20
        min_quality: 30
        num_below_quality: 0
EXTRACTION:
    bc_edit_distance: 0
    min_count_per_umi: 1
STAR_PARAMETERS:
    outFilterMismatchNmax: 10
    outFilterMismatchNoverLmax: 0.3
    outFilterMismatchNoverReadLmax: 1 
    outFilterMatchNmin: 0

```
Please note the "space" after the semi-colon, is needed for the yaml to work.

## Subsections
### [LOCAL]
* `TMPDIR` is the temp folder on the disk with enough space
* `DROPSEQ-wrapper` is the wrapper that will call all the drop-seq-tools executables.
* `MEMORY` is the maximum memory allocation pool for a Java Virtual Machine

### [META]
* `SPECIES` is the species used in the experiment. [Required for mixed species experiment]
Ex:
```
 SPECIES:
    - MOUSE
    - HUMAN
```

* `species_ratio` is how much "contamination" from another species you allow to validate them as a species or mixed. 0.2 means you allow a maximum of 20% mixing.
Note: Those species name must reflect names used in the genome.fasta

* `reference_file` is the reference file of your genome (fasta).
* `annotation_file` is the gene annotation file (GTF).
* `reference_folder` is the folder where both of these files are gonna be stored.

### [FILTER]
* `SeqAdapters` is the sequencer adapters. Those are provided by Trimmomatic, you can choose between 6 files.
    * NexteraPE-PE.fa 
    * TruSeq2-PE.fa
    * TruSeq2-SE.fa
    * TruSeq3-PE-2.fa
    * TruSeq3-PE.fa
    * TruSeq3-SE.fa
* `5PrimeSmartAdapter` is the 5" smart adapter used in your protocol.
* `Cell_barcode` and UMI are the options for the barcodes and UMIs. the example above contains the typical positions for a dropseq experiment.
* `start` and `end` are respectively the positions where the BC/UMI starts or ends.
* `min_quality` allows you to select the minimum quality filtering for bases in your cell barcodes or UMI to discard reads.
* `num_below_quality` Threshold for maximum bases under `min_quality`. In the example, 0, means all reads that have more than 0 bases under quality 30 in the UMI or the Cell barcode are discarded.

### [EXTRACTION]
* `bc_edit_distance` This is the maximum manhattan distance between two barcode when extracting count matrices.
* `min_count_per_umi` is the minimum UMI/Gene pair needed to be counted as one.

### [STAR_PARAMETERS]
* `outFilterMismatchNmax` is the maximum number of mismatches allowed (default:10)
* `outFilterMismatchNoverLmax` is the maximum ratio of mismatched bases that mapped (default:0.3)
* `outFilterMismatchNoverReadLmax` is the maximum ratio of mismatched bases of the whole read (default:1.0)
* `outFilterMatchNmin` is the minimum number of matched bases (default:0)





# 2. samples.csv - Samples parameters
This file holds the sample names, expected cell numbers and read length for each sample.
The file has to have this format:

```
samples,expected_cells,read_lengths
sample_name1,500,100
sample_name2,500,100
```

* `expected_cells` is the amount of cells you expect from your sample.
* `read_lengths` is the read length of the mRNA (Read2). This is necessary for STAR index generation

`Note:` You can add any other column you wish here, it won't affect the pipeline.

Next step [downloading the reference files](https://github.com/Hoohm/dropSeqPipe/wiki/Reference-Files)