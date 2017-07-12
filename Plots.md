On of the main purpose of this package is getting information about your data to improve your protocol and filter your data for further downstream analysis.
Here is a list of plots that you will get from the pipeline.
Both bulk and single cell data will get the first two plots. The rest is specific to single cell data.

## 1. Fastqc summary (across samples)
![Fastqc summary](https://github.com/Hoohm/dropSeqPipe/blob/master/dropSeqPipe/images/fastqc.png)

This is a simple summary of all the fastqc tests on the top part. The second part is showing the read quality per base per sample.

## 2. STAR log stats (across samples)
![STAR log stats](https://github.com/Hoohm/dropSeqPipe/blob/master/dropSeqPipe/images/STAR_Log_Stat.png)
These are some basic statistics about your STAR run.

## 3. Knee plot (per sample)
![STAR log stats](https://github.com/Hoohm/dropSeqPipe/blob/master/dropSeqPipe/images/sample1_knee_plot.png)
On the x axis is the cumulative fraction of reads per STAMPS (captured cell).
On the y axis is the ordered STAMPS (based on total reads).
This allows you to determine how many cells you actually have captured. You can typically cut at the bend.
The cutting is based on `fraction` parameter in the `config.yaml` file.

## 4. Barcode quality trim (per sample)

On the x axis are the number of failed bases in the cell barcode.
On the y axis are the number of cell barcodes.
This plot allows you to adjust your filter of minimum quality and number of allowed minimum quality for the filtering process.