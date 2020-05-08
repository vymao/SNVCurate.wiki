### Environment/file setup:

This is a tutorial for how to set up the environment used by SNVCurate. Since this is done using Conda, you should first [download and install](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html) the package manager Anaconda.

1. Create two files: One csv with tumor/normal matched pairs (leave `N/A` if no normal) and one text file with each normal sample (if applicable). See `Tumor_Normal_sample.csv` and `HaplotypeCaller_sample.txt` for formatting.
2. Set up the environment using Conda, or download and install the packages individually (see .yml file for dependencies). Other modules available on the cluster will be loaded automatically within the relevant script.
3. Run `RenameBAMsample.sh` to reconfigure the BAM sample name to single tumor/normal. You should use this directory as the source of BAM files for later steps.
4. Run `SetupDatabases.sh` to setup links to relevant Annovar databases. 
5. Activate the environment. 