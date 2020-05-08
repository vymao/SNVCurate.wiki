### Environment/file setup:

This is a tutorial for how to set up the environment used by SNVCurate. Since this is done using Conda, you should first [download and install](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html) the package manager Anaconda.

1. Create two files: One csv with tumor/normal matched pairs (leave `N/A` if no normal) and one text file with each normal sample (if applicable). See `Tumor_Normal_sample.csv` and `HaplotypeCaller_sample.txt` for formatting.
2. Set up the environment using Conda via the provided .yml file, or download and install the packages individually (see .yml file for dependencies). 
```
conda env create -f environment.yml
conda activate SNVCurate
```
3. Run `RenameBAMsample.sh` to reconfigure the BAM sample name to single tumor/normal. You should use this directory as the source of BAM files for later steps.
```
sh RenameBAMsample.sh /path/to/bam_files /path/to/empty/directory/for/renamed_bams
```
4. Run `SetupDatabases.sh` to setup links to relevant Annovar databases. 
```
sh SetupDatabases.sh /path/to/empty/directory/for/databases hg19 /path/to/databases
```
5. Activate the environment. 


