### Calling tutorial(under `SNVCurate/calling/`): 
This is a tutorial for calling using Mutect2, MuSE, and HaplotypeCaller. Not all of these steps are necessary except Mutect2. We provide examples commands in Bash and SLURM. 

These scripts require Python3 and Java. Please install or load these before running anything below. 

1. Load an interactive session with >2G memory:  
```
srun --pty -t 0-2:0:0 --mem 5G -p interactive /bin/bash
```
2. Run Mutect2 on the renamed BAM files using `Mutect2_read.py`. 
```
python3 Mutect2_read.py -tumor /path/to/bam_files -normal /path/to/bam_files -out /path/to/Mutect2_output_directory -csv /path/to/tumor_normal.csv --mail_user victor_mao@hms.harvard.edu -r1 1 -r2 2 -p park
```
3. If you desire higher specifity for somatic calls (recommended), run MuSE using `MuSE_read.py`. 
```
python3 MuSE_read.py -tumor -tumor /path/to/bam_files -normal /path/to/bam_files -out /path/to/MuSE_output_directory -csv /path/to/tumor_normal.csv --mail_user victor_mao@hms.harvard.edu -data_type WES -r1 1 -r2 2 -p medium
```
4. If there are matched normals, run HaplotypeCaller on these normals using `HaplotypeCaller_read.py`.
```
python3 HaplotypeCaller_read.py -csv /path/to/tumor_normal.csv -normal /path/to/bam_files -out /path/to/HaplotypeCaller_output_directory --mail_user victor_mao@hms.harvard.edu -r1 1 -r2 2 -p park -reference_name b37
```

### Script information: 
1. `Mutect2_read.py`: Wrapper script to run the GATK MuTect2 pipeline for somatic mutation calling. 
```
usage: python3 Mutect2_read.py [-tumor INPUT_DIRECTORY] [-normal NORMAL_DIRECTORY] [-out OUTPUT_DIRECTORY] [-csv TUMOR/NORMAL_CSV] 
                     [-pon PANEL_OF_NORMALS] [-n NUM_CORES] [-t RUNTIME] [-p QUEUE] [--mem_per_cpu MEM_PER_CPU] [--mail_type MAIL_TYPE]
                     [--mail_user MAIL_USER] [-gatk PATH_TO_GATK4] [-reference REFERENCE.FASTA] [-dbsnp dbSNP.vcf] [-gnomad GNOMAD.vcf] 
                     [-scatter COUNT] [-cn CROMWELL_CORES] [-ct CROMWELL_RUNTIME] [-cm CROMWELL_MEMORY] [-cromwell CROMWELL_JAR] 
                     [-interval_list INTERVAL_LIST] [-parallel RUN_IN_PARALLEL] [-r1 START] [-r2 END]
```
- `-pon`: Used when there are no matched normals. 
- `-csv`: A csv file containing information about matched tumor/normal pairs. See `MuTect2_sample.csv` for proper formatting.
- `-n`: Number of cores (default = 1).
- `-t`: Slurm job runtime. Note that this is the runtime per interval job (default = 0-12:0:0).
- `-p`: Slurm queue (default = park).
- `--mem_per_cpu`: Memory per core (default = 10G).
- `--mail_type`: Notification type (default = FAIL)
- `--mail_user`: Email.
- `-gatk`: GATK executable path(default = `/n/data1/hms/dbmi/park/alon/software/gatk/gatk-4.0.3.0/gatk`).
- `-reference`: Reference FASTA file path (default = `/home/mk446/BiO/Install/GATK-bundle/2.8/b37/human_g1k_v37_decoy.fasta`). If different from default, `Mutect_read.py` will produce a text file containing a new list of interval files. 
- `-dbsnp`: dbSNP database VCF path (default = `/home/mk446/BiO/Install/GATK-bundle/dbsnp_147_b37_common_all_20160601.vcf`).
- `-scatter`: Number of interval files (splits calling into genomic intervals to speed computation) (default = 50). This will determine the number of Cromwell jobs scattered; if different from 50, `Mutect_read.py` will produce a text file containing a new list of interval files. 
- `-interval_list`: Interval list used to scatter Cromwell jobs. The default is set to scatter 50 jobs (default = `/n/data1/hms/dbmi/park/victor/software/MuTecT2_b37_scattered_intervals.txt`) for the b37 reference.
- `-r1`: The lower range index bound for BAMs to submit from the csv file (default = 1). Index 1 is the lowest. 
- `-r2`: The upper range index bound for BAMs to submit from the csv file (default = 100000).
- `-cn`: Number of cores per Cromwell job (default = 1). 
- `-ct`: Runtime per Cromwell job in minutes (default = 1000). 
- `-cm`: Memory per Cromwell job in MB (default = 7000). 
- `-cromwell`: Jar file for Cromwell execution (default = `/n/shared_db/singularity/hmsrc-gatk/cromwell-43.jar`).
- `-parallel`: Parallelize the pipeline for calling in parallel. Only available for matched normal calling (default = `True`).

2. `MuSE_read.py`: Wrapper script to run the MuSE pipeline for somatic mutation calling. 
```
usage: python3 MuSE_read.py [-tumor INPUT_DIRECTORY] [-normal NORMAL_DIRECTORY] [-out OUTPUT_DIRECTORY] [-csv TUMOR/NORMAL_CSV] 
                            [-n NUM_CORES] [-t RUNTIME] [-p QUEUE] [--mem_per_cpu MEM_PER_CPU] [--mail_type MAIL_TYPE] 
                            [--mail_user MAIL_USER] [-reference REFERENCE.FASTA] [-dbsnp dbSNP.vcf.gz] [-data_type WGS/WES] 
                            [-r1 START] [-r2 END] [-cn CROMWELL_CORES] [-ct CROMWELL_RUNTIME] [-cm CROMWELL_MEMORY] 
                            [-cromwell CROMWELL_JAR]
```   
- `-csv`: A csv file containing information about matched tumor/normal pairs. See `MuTect2_sample.csv` for proper formatting.
- `-n`: Number of cores (default = 1).
- `-t`: Slurm job runtime. Note that this is the runtime per interval job (default = 0-9:0:0).
- `-p`: Slurm queue (default = park).
- `--mem_per_cpu`: Memory per core (default = 10G).
- `--mail_type`: Notification type (default = FAIL).
- `--mail_user`: Email.
- `-reference`: Reference FASTA file path (default = `/home/mk446/BiO/Install/GATK-bundle/2.8/b37/human_g1k_v37_decoy.fasta`).
- `-dbsnp`: dbSNP database VCF path (default = `/home/mk446/BiO/Install/GATK-bundle/dbsnp_147_b37_common_all_20160601.vcf.gz`).
- `-data_type`: WGS or WES. 
- `-r1`: The lower range index bound for BAMs to submit from the csv file (default = 1). Index 1 is the lowest. 
- `-r2`: The upper range index bound for BAMs to submit from the csv file (default = 100000).
- `-cn`: Number of cores per Cromwell job (default = 1). 
- `-ct`: Runtime per Cromwell job in minutes (default = 1000). 
- `-cm`: Memory per Cromwell job in MB (default = 7000). 
- `-cromwell`: Jar file for Cromwell execution (default = `/n/shared_db/singularity/hmsrc-gatk/cromwell-43.jar`).

3. `HaplotypeCaller_read.py`: Wrapper script to run the GATK HaplotypeCaller pipeline for germline mutation calling. 
```
usage: python3 HaplotypeCaller_read.py [-csv TUMOR/NORMAL_CSV] [-normal NORMAL_DIRECTORY] [-output_path OUTPUT_PATH] [-p QUEUE] 
                                       [-t RUNTIME] [-r1] [-r2] [--mem_per_cpu MEM_PER_CPU] [--mail_type MAIL_TYPE] 
                                       [--mail_user MAIL_USER] [-gatk PATH_TO_GATK] [-scatter COUNT] [-reference REFERENCE.FASTA] 
                                       [-reference_name REFERENCE] [-n NUM_CORES] [-cn CROMWELL_CORES] [-ct CROMWELL_RUNTIME] 
                                       [-cm CROMWELL_MEMORY] [-cromwell CROMWELL_JAR] [-picard PICARD_PATH]  
``` 
- `-csv`: A csv file containing information about matched tumor/normal pairs. See `MuTect2_sample.csv` for proper formatting.
- `-n`: Number of cores (default = 1).
- `-t`: Slurm job runtime. Note that this is the runtime per interval job (default = 0-12:0:0).
- `-p`: Slurm queue (default = park).
- `--mem_per_cpu`: Memory per core (default = 10G).
- `--mail_type`: Notification type (default = FAIL)
- `--mail_user`: Email.
- `-gatk`: GATK executable path (default = `/home/mk446/BiO/Install/GATK4.1.2.0/gatk`).
- `-scatter`: Number of interval files (splits calling into genomic intervals to speed computation) (default = 50).
- `-r1`: The lower range index bound for BAMs to submit from the csv file (default = 0). Index 0 is the lowest. 
- `-r2`: The upper range index bound for BAMs to submit from the csv file (default = 100000).
- `-reference`: Path to reference FASTA (default = `/home/mk446/BiO/Install/GATK-bundle/2.8/b37/human_g1k_v37_decoy.fasta`).
- `-reference`: Reference name (b37, hg19, etc.) (default = `b37`).
- `-cn`: Number of cores per Cromwell job (default = 1). 
- `-ct`: Runtime per Cromwell job in minutes (default = 1000). 
- `-cm`: Memory per Cromwell job in MB (default = 7000). 
- `-cromwell`: Jar file for Cromwell execution (default = `/n/shared_db/singularity/hmsrc-gatk/cromwell-43.jar`).
- `-picard`: Jar file for Picard software (default = `/home/mk446/BiO/Install/picard-tools-2.5.0/picard.jar`).
