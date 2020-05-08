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
sh RenameBAMsample.sh [BAM_FILES_DIRECTORY] [NEW_RENAMED_BAM_DIRECTORY]
```
4. Run `SetupDatabases.sh` to setup links to relevant Annovar databases. 
```
sh SetupDatabases.sh [PATH_TO_NEW_DATABASE_DIRECTORY] hg19 [DIRECTORY_OF_ALL_ANNOVAR_DATABASES]
```
5. Activate the environment. 

### Script Information: 
1. `RenameBAMsample.sh`: Bash script to rename `SM` tag in the read groups for each sample according to the sample name. Note: this takes quite a bit of memory and computational capacity so running on an interactive session with sufficient memory is recommended.
```
usage: sh RenameBAMsample.sh [BAM_DIRECTORY] [OUTPUT_DIRECTORY] 
```
- `[BAM_DIRECTORY]`: Directory for BAM files. 
- `[OUTPUT_DIRECTORY]`: Output directory for renamed BAM files. 

2. `SetupDatabases.sh`: Bash script to create links to relevant databases and set up a space for new accessible databases.  
```
usage: sh SetupDatabases.sh [OUTPUT_DIRECTORY] [REFERENCE] [ANNOVAR_DATABASES]
```
- `[OUTPUT_DIRECTORY]`: Output directory for the relevant databases via symbolic linking. 
- `[REFERENCE]`: hg19 or hg38 (for Annovar). 
- `[ANNOVAR_DATABASES]`: Path to Annovar databases. On Orchestra, this is `/home/mk446/bin/annovar/humandb/`. 

