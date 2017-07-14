Reference files generation
-----------------
Before running the pipeline you will need to download a reference genome as well as the GTF annotation.
dropSeqPipe is based on multiple files derived from those two files. In order to generate them in an automated way, the package provides the `generate_meta` mode.
All you need to do is put the reference genome as well as the GTF file in a folder like this(extentions are crucial. it won't run otherwise):

```
genome.fa
annotation.gtf
```
and run the following command:

```dropSeqPip -f /path/to/your/reference/folder/ -c /path/to/local/config/file.yaml -m generate_meta```
giving you the following files/folders:

```
genome.fa
annotation.gtf
annotation.refFlat
annotation_reduced.gtf
genome.consensus_introns.intervals
genome.dict
genome.exons.intervals
genome.genes.intervals
genome.intergenic.intervals
genome.rRNA.intervals
STAR_INDEX/
```
Once config files and references files have been generated, you can run the pipeline on your data.
