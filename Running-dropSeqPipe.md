Running
----------------------------
Once everything is in place, you can run the pipeline using the following command:

`dropSeqPipe -f /path/to/your/samples/ -c /path/to/local/config/file.yaml -m mode`

Modes
------------------------------
There are five different modes in order:

* `fastqc`: Creates fastqc reports of your data.    
* `pre-process`: Go from sample_R1.fastq.gz to the final.bam file containing the aligned sorted data.  
*Note: The reason why pre-processing is in three different snakefiles is because of the way STAR handles the loading of the reference genome. The main idea is to load the reference once, process all the samples and then unload the reference.*  
* `generate-plots`: Generate all the plots based on pre-processing and alignement. Depends on `pre-process`. This is an important step in filtering STAMPS based on the knee plot. Adjust the fraction value until you are happy about the number of cells you get.  
* `species-plot`: Poduces the species plot. Depends on `pre-process` and `generate-plots` Won't run if you have only one species. (specific for mixing experiments)  
* `extract-expression`: Extract the expression data. Depends on `pre-process` and `generate-plots` (`species-plot` for mixing experiments)

If you don't need to change the fraction values in the config files for the knee plot, you can also simply run multiple modes at a time. ie:

Multiple modes at once
---------------------
`dropSeqPipe -f /path/to/your/samples/ -c /path/to/local/config/file.yaml -m fastqc pre-process generate-plots extract-expression`

Results
-----------------------
This is the folder structure you get in the end:
```
/path/to/your/samples/
| -- plots/
| -- summary/
| -- logs/
| -- multiqc_data
| multiqc_report.html
| config.yaml
| *** Intermediary files of your samples***
```
* summary contains the fastqc summary, STAR alignement summary, barcodes selected per sample per species, final expression matrix.
* logs contains all the logs from the different programs that have run.
* plots contains all the plots produced by the pipeline.

Further options
---------------------
There are two more options you can use with the pipeline.
### `notemp`
This option allows you to keep all temporary files. It can be useful if you want to get some information between steps of the pipeline or make your own statistics on a specific file, just add `--notemp` to the command.
### `rerun`
If you want to rerun the experiment but haven't deleted the files produced by a precedent run of the pipeline, it won't produce run. To force it to rerun without deleting all files, you can add `--rerun` to the command.