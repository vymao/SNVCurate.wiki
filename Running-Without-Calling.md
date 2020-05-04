This is a tutorial for running the filtering steps of this pipeline without calling (Mutect2, MuSE, HaplotypeCaller). This will require additional steps because the calling portion of the pipeline formats, organizes, and cleans output directories that the filtering steps rely on. 

**This tutorial assumes that you have at least one Mutect2 VCF file and the corresponding BAM file. It also assumes that the Mutect2 VCF file has the same basename as the BAM file. If you have matched normals, the HaplotypeCaller output VCFs should also match the basename of the matched normals.** 

For example: my tumor file could be called `tumor.bam`, the Mutect2 VCF would be `tumor.vcf`. The normal could be `normal.bam`, and the HaplotypeCaller VCf would be `normal.vcf`. In my csv, I would then put `/path/to/tumor.bam` and `/path/to/normal.bam` under the respective columns. 

**Also, you should still following the preprocessing steps to set up Annovar databases regardless.** 

We provide example Bash commands here.

**1.** In directory with the Mutect2 VCF(s) (which should be a new directory without anything else), create a new subdirectory with the name of each sample by splitting the name of the BAM file and using the basename of the BAM file. Move each VCF into its corresponding subdirectory. This is done since processing of files takes place within each subdirectory, preventing it from being too cluttered otherwise. Repeat this step with MuSE files if applicable. 
```
for file in /path/to/Mutect2_directory/*.vcf; do 
    sample=$(basename ${file} | cut -d'.' -f1)
    mkdir -p /path/to/Mutect2_directory/${sample}
    mv /path/to/Mutect2_directory/${sample}.* /path/to/Mutect2_directory/${sample}
done
```

**2.** Run `Intersect.sh`. 
```
sh Intersect.sh /path/to/output_directory /path/to/Mutect2_directory /path/to/MuSE_directory
```
If you do not have a MuSE file, then just leave the last field blank: 
```
sh Intersect.sh /path/to/output_directory /path/to/Mutect2_directory 
```

**3.** Run `Filter.sh`. Please see the Information about relevant scripts in the ReadMe for more information about specific fields. Panel filtering is only possible with hg19 as of now. If you have a matched normal: 
```
sh Filter.sh /path/to/output_directory /path/to/HaplotypeCaller_directory True /path/to/csv 2 5 0.01 0.0001 hg19 /path/to/databases_directory /path/to/BAM_directory True /path/to/panel
```
Otherwise, switch out the path to HaplotypeCaller with a path to a blacklist panel filter. Here, any mutation found in intersection will be removed if found in this panel. If you wish to also filter using another panel, you may include it in the `/path/to/panel_2`; otherwise, just input the first panel path. 
```
sh Filter.sh /path/to/output_directory /path/to/panel_1 False /path/to/csv 2 5 0.01 0.0001 hg19 /path/to/databases_directory /path/to/BAM_directory True /path/to/panel_2
```
If you would rather not run the later steps of panel filtering (of which also include strict 1000G masks and removal of mutations near/at SV/InDel regions), then simply declare the field false: 
fields. Panel filtering is only possible with hg19 as of now. If you have a matched normal: 
```
sh Filter.sh /path/to/output_directory /path/to/HaplotypeCaller_directory True /path/to/csv 2 5 0.01 0.0001 hg19 /path/to/databases_directory /path/to/BAM_directory False 
```
**4.** Run `Annotate.sh`. If you have a matched normal: 
```
sh Annotate.sh /path/to/output_directory /path/to/Mutect2_directory hg19 /path/to/csv /path/to/HaplotypeCaller_directory
```
Otherwise: 
```
sh Annotate.sh /path/to/output_directory /path/to/Mutect2_directory hg19 /path/to/csv 
```