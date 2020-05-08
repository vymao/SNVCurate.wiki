This is a tutorial for running the filtering steps of this pipeline without calling (Mutect2, MuSE, HaplotypeCaller). This will require additional steps because the calling portion of the pipeline formats, organizes, and cleans output directories that the filtering steps rely on. 

**This tutorial assumes that you have at least one Mutect2 VCF file and the corresponding BAM file. It also assumes that the Mutect2 VCF file has the same basename as the BAM file. If you have matched normals, the HaplotypeCaller output VCFs should also match the basename of the matched normals.** 

For example: my tumor file could be called `tumor.bam`, the Mutect2 VCF would be `tumor.vcf`. The normal could be `normal.bam`, and the HaplotypeCaller VCf would be `normal.vcf`. In my csv, I would then put `/path/to/tumor.bam` and `/path/to/normal.bam` under the respective columns. 

**Also, you should still following the preprocessing steps to set up Annovar databases regardless.** 

We provide example Bash commands here.


**1.** Use `postProcessing/cleanFiles.py` to generate the proper file structure and tumor-normal matched csv. **Use these newly created directories in the following steps.** Note that not all flags are mandatory; just use the ones that you have files for.
```
python3 postProcessing/cleanFiles.py -mutect_path /path/to/mutect_output -muse_path /path/to/muse_output -haplotypecaller_path /path/to/haplotypecaller_output -bam_path /path/to/bam_and_bai_output -out /path/to/csv_output -csv info.csv
```

**2.** Run `postProcessing/Intersect.sh`. 
```
sh postProcessing/Intersect.sh /path/to/output_directory /path/to/Mutect2_directory /path/to/MuSE_directory
```
If you do not have a MuSE file, then just leave the last field blank: 
```
sh postProcessing/Intersect.sh /path/to/output_directory /path/to/Mutect2_directory 
```

**3.** Run `postProcessing/Filter.sh`. Please see the Information about relevant scripts in the ReadMe for more information about specific fields. Panel filtering is only possible with hg19 as of now. If you have a matched normal: 
```
sh postProcessing/Filter.sh /path/to/output_directory /path/to/HaplotypeCaller_directory True /path/to/csv 2 5 0.01 0.0001 hg19 /path/to/databases_directory /path/to/BAM_directory /path/to/Annovar_Perl_script True /path/to/panel
```
Otherwise, switch out the path to HaplotypeCaller with a path to a blacklist panel filter. Here, any mutation found in intersection will be removed if found in this panel. If you wish to also filter using another panel, you may include it in the `/path/to/panel_2`; otherwise, just input the first panel path. 
```
sh postProcessing/Filter.sh /path/to/output_directory /path/to/panel_1 False /path/to/csv 2 5 0.01 0.0001 hg19 /path/to/databases_directory /path/to/BAM_directory /path/to/Annovar_Perl_script True /path/to/panel_2
```
If you would rather not run the later steps of panel filtering (of which also include strict 1000G masks and removal of mutations near/at SV/InDel regions), then simply declare the field false: 
fields. Panel filtering is only possible with hg19 as of now. If you have a matched normal: 
```
sh postProcessing/Filter.sh /path/to/output_directory /path/to/HaplotypeCaller_directory True /path/to/csv 2 5 0.01 0.0001 hg19 /path/to/databases_directory /path/to/BAM_directory /path/to/Annovar_Perl_script False 
```
**4.** Run `postProcessing/Annotate.sh`. If you have a matched normal: 
```
sh postProcessing/Annotate.sh /path/to/Annovar_Perl_script /path/to/databases_directory /path/to/output_directory /path/to/Mutect2_directory hg19 /path/to/csv /path/to/HaplotypeCaller_directory
```
Otherwise: 
```
sh postProcessing/Annotate.sh /path/to/Annovar_Perl_script /path/to/databases_directory /path/to/output_directory /path/to/Mutect2_directory hg19 /path/to/csv 
```

### Script Information: 
1. `cleanFiles.py`: A file used to create the proper directory/file structure for the filtering portion of the pipeline. Instead of moving files, this will read the input csv file and create symbolic links. 
 ```
 usage: python3 cleanFiles.py [-mutect_path MUTECT_OUTPUT_PATH] [-muse_path MUSE_OUTPUT_PATH] 
                              [-haplotypecaller_path HAPLOTYPECALLER_OUTPUT_PATH] [-bam_path BAM_PATH] [-csv CSV_OF_FILES] 
                              [-out OUTPUT_DIRECTORY]
 ```
 - `-bam_path`: The path to the BAM files and their respective index files. 
 - `-csv`: The csv detailing the organization of samples. See `/postProcessing/cleanUp.csv` for proper formatting.
 - `-out`: The output directory for the tumor-normal matched csv to be written to. 