On of the main purpose of this package is getting information about your data to improve your protocol and filter your data for further downstream analysis.
Here is a list of plots that you will get from the pipeline.
Both bulk and single cell data will get the first two plots. The rest is specific to single cell data.

## 1. Fastqc report (across samples)
[Fastqc summary](https://github.com/Hoohm/dropSeqPipe/wiki/files/fastqc.html)

This is a multiqc fastqc report.

## 2. STAR log report (across samples)
![STAR log stats](https://github.com/Hoohm/dropSeqPipe/wiki/files/star.html)
These are some basic statistics about your STAR run.

## 3. Knee plot (per sample)
![Knee plot](https://github.com/Hoohm/dropSeqPipe/blob/master/dropSeqPipe/wiki/images/Sample4_knee_plot.png)
On the x axis is the cumulative fraction of reads per STAMPS (captured cell).  
On the y axis is the ordered STAMPS (based on total reads).
This allows you to determine how mouch of the reads you actually captured with the number of cells you expected.
The cutting is based on the `expected_cells` parameter in the `samples.csv` file.
If you see a clear bend on the plot that is higher in the number of cells than what you expected, you should increase the `expected_cells` value and rerun the `extract` step. If it is under, I would advise to filter out your data with a downstream analysis tool such as Seurat.

## 4. Cell barcode Quality trim (per sample)
![Cell barcode Quality trim](https://github.com/Hoohm/dropSeqPipe/blob/master/dropSeqPipe/images/Sample4_Cell_qual.png)
On the x axis are the number of failed bases in the cell barcodes.
On the y axis are the number of cell barcodes.
This plot allows you to adjust your filter of minimum quality and number of allowed minimum quality for the filtering process of the cell barcodes.

## 5. UMI Quality trim (per sample)
![UMI barcode Quality trim](https://github.com/Hoohm/dropSeqPipe/blob/master/dropSeqPipe/images/Sample4_UMI_qual.png)
On the x axis are the number of failed bases in the UMI barcode.
On the y axis are the number of UMI barcodes.
This plot allows you to adjust your filter of minimum quality and number of allowed minimum quality for the filtering process of the UMIs.

## 6. PolyA trimming of reads (per sample)
![PolyA trim](https://github.com/Hoohm/dropSeqPipe/blob/master/dropSeqPipe/images/Sample4_polya_trimmed.png)
On the x axis are the length of the trimmed polyA  
On the y axis are the number of trimmed polyA.  
This plot shows you the distribution of the polyA trimming step.

## 7. SMART adapter trimming of reads (per sample)
![SMART adapter trimming](https://github.com/Hoohm/dropSeqPipe/blob/master/dropSeqPipe/images/Sample4_SMART_trimmed.png)
On the x axis are the length of the trimmed SMART adapter  
On the y axis are the number of trimmed SMART adapter.  
This plot shows you the distribution of the SMART adapter trimming step.


## 8. RNA metrics (per sample)
![RNA metrics](https://github.com/Hoohm/dropSeqPipe/blob/master/dropSeqPipe/images/Sample4_rna_metrics.png)
On the x axis are top barcodes based on your `expected_cells` values or the `barcodes.csv` file.  
Top plot: On the y axis are the number of bases classified by region of mapping.  
Bottom plot: On the y axis are the percentage of bases classified by region of mapping.
This plot gives a lot of different informations. The top plot allows you to quickly compare cells between them in terms of how much has been mapped. This can sometimes help identify outliers or bad runs.
The bottom plot allows you to find cells that have an "abnormal" mapped base distribution compared to other cells.

## 9. Cell and UMI dropped Barcodes (across samples)
![BC quality dropped](https://github.com/Hoohm/dropSeqPipe/blob/master/dropSeqPipe/images/BCDrop.png)
On the x axis are the samples.  
TOP: On the y axis are the number of reads discarded.  
BOTTOM: On the y axis are the percentage of reads discarded.  
This plot allows you to adjust your filter of minimum quality and number of allowed minimum quality for the filtering process of the UMIs.