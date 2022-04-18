# BU-ISCIII documentation for SARS-2 service 28/12/2021

# Table of Contents

1. [A user at iSkyLIMS is required](#user)
2. [Login iSkyLIMS ](#login)
3. [Select "Dry Lab"](#drylab)
4. [Select "Manage services" and then  "Pending Services"](#pending)
5. [In terminal](#terminal) 
* 5.1 [Folder Name](#foldername)

* 5.2 [Inside folder](#insidefolder)

* 5.3 [Create folders](#createfolder)

* 5.4 [Inside RAW ](#raw)

* 5.5 [Inside ANALYSIS](#analysis)

* 5.6 [Inside ANALYSIS01](#analysis01)

* 5.7 [Inside ANALYSIS02_MET ](#analysis01met)

* 5.8 [Inside ANALYSIS01,  into `_pangolin` folder ](#pangolin)

* 5.9 [ANALYSIS01,  into `_variants_table` folder ](#variants)

### 1. A user at iSkyLIMS is required<a name="user"></a>

[iSkyLIMS](https://iskylims.isciii.es/) 

### 2. Login  at iSkyLIMS  with user<a name="login"></a>

[iSkyLIMS](https://iskylims.isciii.es/) 

### 3. Select "Dry Lab"  <a name="drylab"></a>

### 4. Select "Manage services" and then  "Pending Services"<a name="pending"></a>

Inside "Pending Services" there are 3 categories: 

1.  Recorded: Services that have been requested

2.  Queued: Services that have been accepted but not started yet.

3.  In progress: Services that are being currently done

In this case the SARS-2 services indicate: 

* Service Request ID: **SRVCNM...**

* Service Requested by: **icasas**

Select "Add resolution" inside the service that is going to be performed

Fill in: 

* **Estimated resolution date**

* **Acronym Name**: 

To get the acronym name, connect to HPC asterix and go to: 
 `/data/bi/services_and_colaborations/CNM/virologia/` and search the last SARS-2 service by **SARSCOV...**


* **ResolutionAsignedUser**: The current user

* **Resolution notes**: Only if needed

* **Action to be done for the service**: **"Service is accepted"** 

Now go backwards twice at the webpage level and refresh. At this point the **Folder Name** is now available. 

### 5. In terminal <a name="terminal"></a>

#### 1. Create the folder with the **Folder Name** that appears in iSkyLIMS  <a name="foldername"></a>  

It must be created in the path `/data/bi/services_and_colaborations/CNM/virologia/`. 

**e.g**:  `mkdir SRVCNM548_20211227_SARSCOV274_icasas_S`

#### 2. Go inside the folder just created  <a name="insidefolder"></a>  


**e.g**: `cd SRVCNM548_20211227_SARSCOV274_icasas_S`

#### 3. Create folders  <a name="createfolder"></a>  


`mkdir ANALYSIS RAW REFERENCES TMP DOC RESULTS `


#### 4. Go inside the RAW_NC folder  <a name="raw"></a>  


`cd RAW_NC/`


Here, create a symbolic link to the reads. To know the folder to which the link must be made look in iSkyLIMS  **"Projects requested in the service"**.

**WARNING** Take a look at the folder where the reads are: 

**e.g**: `ls /srv/fastq_repo/NextSeq_GEN_344_20211223_ICasas/`

If the sample identifier starts by number this will correspond to **Human host**. If this identifier is not numeric, the **host is different from human**. An email must be sent to the researcher requesting the service, to ask them which is the host if it is not specified in iSkyLIMS section **Notes included in the service request** . Inside de repository where fastq files could be mixed with different samples like influenza and SARS-CoV-2. This can be mitigated corroborated with the samples id from the researcher.

If the host is known, perform the symbolic link.

**e.g**:  `ln -s /srv/fastq_repo/NextSeq_GEN_344_20211223_ICasas `

#### 5. Go inside the ANALYSIS folder  <a name="analysis"></a>  

`cd ..` 

`cd ANALYSIS/`

List all the previous services and select one that is of the **same host** 

`ls /data/bi/services_and_colaborations/CNM/virologia/*SARSCOV2*/ANALYSIS/`

Copy here the lablog of the selected previous analysis: 

**e.g**: `cp /data/bi/services_and_colaborations/CNM/virologia/SRVCNM530_20211207_SARSCOV271_icasas_S/ANALYSIS/lablog .`

Review the lablog just copied: 

`cat lablog`

In this case the lablog should look something like this: 

```
ls ../RAW/*/* | tr '\/' '\t' | cut -f4 | cut -d "_" -f 1 | sort -u | grep -v "md5" > samples_id.txt
mkdir -p 00-reads
mkdir -p $(date '+%Y%m%d')_ANALYSIS01_AMPLICONS_HUMAN
mkdir -p $(date '+%Y%m%d')_ANALYSIS02_MET
cd 00-reads; cat ../samples_id.txt | xargs -I % echo "ln -s ../../RAW/*/%_*R1*.fastq.gz %_R1.fastq.gz" | bash; cat ../samples_id.txt | xargs -I % echo "ln -s ../../RAW/*/%_*R2*.fastq.gz %_R2.fastq.gz" | bash; cd -
```
This lablog does:
 
1. Create the samples_id.txt file

2. Creates the 00-reads folder

3. Creates the folder for the analysis `(date '+%Y%m%d')_ANALYSIS01_AMPLICONS_HUMAN` with current date

4. Created the folder for the meta-genomics analysis `(date '+%Y%m%d')_ANALYSIS02_MET` with current date 

5. Performs a symbolic link and renames the with a shorter name the samples 

After checking the lablog is correct, run the lablog: 

`bash lablog`

Check everything is correct by doing: 

`ls`

`ls 00-reads/`

`wc -l samples_id.txt `

#### 6. Go inside the ANALYSIS01 folder <a name="analysis01"></a>  

**e.g**: `cd 20211227_ANALYSIS01_AMPLICONS_HUMAN/` 

In here copy the lablog from the ANALYSIS01 folder of the path from which we copied the previous lablog: 

**e.g** `cp /data/bi/services_and_colaborations/CNM/virologia/SRVCNM530_20211207_SARSCOV271_icasas_S/ANALYSIS/20211209_ANALYSIS01_AMPLICONS_HUMAN/lablog .`

Check the lablog as before: 

`cat lablog`

In this case the lablog should look something like this:

```
#conda activate nextflow

ln -s ../00-reads .

ln -s ../samples_id.txt .

echo "sample,fastq_1,fastq_2" > samplesheet.csv

cat samples_id.txt | while read in; do echo "${in},00-reads/${in}_R1.fastq.gz,00-reads/${in}_R2.fastq.gz"; done >> samplesheet.csv

echo "nextflow run /data/bi/pipelines/viralrecon_prod/main.nf -bg --input samplesheet.csv -profile hpc_isciii --outdir $(date '+%Y%m%d')_viralrecon_mapping --assemblers none --amplicon_fasta '/data/bi/references/virus/2019-nCoV/amplicons/NC_045512.2/V4/nCoV-2019.artic.V4.fasta' --amplicon_bed '/data/bi/references/virus/2019-nCoV/amplicons/NC_045512.2/V4/nCoV-2019.artic.V4.scheme.bed' --kraken2_db /data/bi/references/eukaria/homo_sapiens/hg38/UCSC/kraken2/kraken2_human.tar.gz --protocol amplicon --fasta '/data/bi/references/virus/2019-nCoV/genome/NC_045512.2.fasta' --gff /data/bi/references/virus/2019-nCoV/genes/NC_045512.2.gff --save_align_intermeds --skip_vg --skip_markduplicates --save_mpileup --min_allele_freq 0 -resume" > _01_viralrecon_mapping.sh

#echo "nextflow run /data/bi/pipelines/viralrecon/main.nf -bg --input samplesheet.csv -profile hpc_isciii --outdir $(date '+%Y%m%d')_viralrecon_assembly --skip_variants --amplicon_fasta 'https://raw.githubusercontent.com/nf-core/test-datasets/viralrecon/genome/NC_045512.2/amplicon/nCoV-2019.artic.V3.primer.fasta' --amplicon_bed 'https://raw.githubusercontent.com/nf-core/test-datasets/viralrecon/genome/NC_045512.2/amplicon/nCoV-2019.artic.V3.bed' --protocol amplicon --genome NC_045512.2 --save_align_intermeds --skip_vg --skip_markduplicates -resume" > _02_viralrecon_assembly.sh

#nohup bash _01_viralrecon_mapping.sh &> $(date '+%Y%m%d')_mapping01.log &

cp /data/bi/services_and_colaborations/CNM/virologia/SRVCNM501_20211011_SARSCOV269_icasas_S/ANALYSIS/20211011_ANALYSIS01_AMPLICONS_HUMAN/create_summary_report.sh .
cp /data/bi/services_and_colaborations/CNM/virologia/SRVCNM327_20210201_SARSCOV228_icasas_S/ANALYSIS/20210201_ANALYSIS01_AMPLICONS_HUMAN/percentajeNs.py .

## Create summary report
RUN=$(ls ../../RAW/)
DATE=$(date '+%Y%m%d')
echo "bash create_summary_report.sh ./$(date '+%Y%m%d')_viralrecon_mapping/variants/summary_variants_metrics_mqc.tsv ./$(date '+%Y%m%d')_viralrecon_mapping/variants/varscan2/consensus/ ./$(date '+%Y%m%d')_viralrecon_mapping/assembly/kraken2/ ./samples_id.txt summary_report.tab '${RUN}\ticasas\thuman\tNC_045512.2'" > _03_create_summary.sh

mkdir -p $(date '+%Y%m%d')_pangolin
mkdir -p $(date '+%Y%m%d')_variants_table
```

This lablog does the following: 

1. Remove the # and activate the environment conda nextflow 

2. Symbolic link to the folder 00-reads 

3. Symbolic link to samples_id.txt 

4. Create samplesheet.csv with header sample,fastq_1,fastq_2 

5. Copy from samples_id.txt to samplesheet.csv the names of the samples in specific format 

6. Create executable _01_viralrecon_mapping.sh  with all the specifics to run nextflow

7. **Commented** Create excutable only when **mapping** must be done 

8.  **Commented**  Run the _01_viralrecon_mapping.sh executable with nohup

9. Copy `create_summary_report.sh` 

10. Copy `percentajeNs.py`

11. Create executable `_03_create_summary.sh` that to create summary report 

12. Create the folder for Pangolin with current date: (date '+%Y%m%d')_pangolin

13. Create the folder for variants analysis with current date: (date '+%Y%m%d')_variants_table

After checking the lablog is correct, run the lablog: 

`bash lablog`

**WARNING** Before running the _01_viralrecon_mapping.sh executable, look at the HPC free nodes to optimize the computing time.

Take a look of the HPC status with the next command:

`qhost -j`

Go into `/data/bi/pipelines/config_files/viralrecon.config` edit the variable "queue" to the nodes that are free and can be used. 


Now you can run the command:

`nohup bash _01_viralrecon_mapping.sh &> $(date '+%Y%m%d')_mapping01.log &`


If everything is OK nextflow will start. Wait a moment to see if does not give any error. 

Once nextflow is running go again into iSkyLIMS and mark the service as **"In progress"** 


To check if nextflow is running corretly you can perform the following: 

`tail -f 20211227_mapping01.log `

#### 7. Go inside the folder  ANALYSIS02_MET <a name="analysis01met"></a> 


`cd ..`

**e.g**: `cd 20211227_ANALYSIS02_MET/`

This folder serves to save the metagenomic information. In here copy the lablog from the ANALYSIS02_MET  folder of the path from which we copied the previous lablog: 


**e.g**:  `cp /data/bi/services_and_colaborations/CNM/virologia/SRVCNM530_20211207_SARSCOV271_icasas_S/ANALYSIS/20211209_ANALYSIS02_MET/lablog .`


Check the lablog as before: 

`cat lablog`

In this case the lablog should look something like this: 

```
ln -s ../00-reads .
echo "nextflow run /data/bi/pipelines/mag/main.nf -bg --reads '00-reads/*_R{1,2}.fastq.gz' -profile hpc_isciii --outdir $(date '+%Y%m%d')_mag --kraken2_db /data/bi/references/kraken/minikraken_8GB_20200312.tgz --skip_busco --skip_spades --skip_spadeshybrid --skip_megahit -resume" > _01_mag.sh
#nohup bash _01_mag.sh &> $(date '+%Y%m%d')_mag01.log &
```

This lablog does the following: 

1. Symbolic link to 00-reads

2. Create the executable **_01_mag.sh** to run nextflow with the all the specific configuration

3. **Commented** Run the _01_mag.sh executable with nohup

After checking the lablog is correct, run the lablog: 

`bash lablog`


**WARNING** Before running the _01_mag.sh executable, look at the HPC free nodes to optimize the computing time.

Go into `/data/bi/pipelines/config_files/hpc_isciii.config_mag` edit the variable "queue" to the nodes that are free and can be used. 


Now you can run the command:

`nohup bash _01_mag.sh &> $(date '+%Y%m%d')_mag01.log &`


**WARNING** If when running an error is shown concerning reading/writing, run it again. It is already configured to **resume** 

The progress can be check doing: 

` tail -f 20211227_mag01.log `

#### 8. Go inside the folder  ANALYSIS01,  into `_pangolin` folder <a name="pangolin"></a>

**DO NOT PERFORM THIS STEP UNTIL THE MAIN NEXTFLOW HAS FINISHED**

**e.g**: `cd 20211227_pangolin/`

In here copy the lablog from the ANALYSIS01  `_pangolin` folder of the path from which we copied the previous lablog:  

`cp /data/bi/services_and_colaborations/CNM/virologia/SRVCNM530_20211207_SARSCOV271_icasas_S/ANALYSIS/20211209_ANALYSIS01_AMPLICONS_HUMAN/20211209_pangolin/lablog .`

Check the lablog as before: 

`cat lablog`

In this case the lablog should look something like this:  

```
#conda activate pangolin
#pangolin --update
#pangolin --update-data
cat ../*_viralrecon_mapping/variants/varscan2/consensus/*.AF0.80.consensus.masked.fa > human_masked.fasta
echo "qsub -V -b y -j y -cwd -N PANGOLIN -q all.q pangolin human_masked.fasta" > _01_pangolin.sh
pangolin -v  >> version.log
pangolin -pv >> version.log
pangolin -dv >> version.log
#cat ../samples_id.txt | while read in; do grep -P "${in}," lineage_report.csv; done | tr ',' '\t' | cut -f2`
#cat ../samples_id.txt | while read in; do grep -P "${in}," lineage_report.csv; done | tr ',' '\t' | cut -f2 | sort -u | grep -v 'None' | sed ':a;N;$!ba;s/\n/, /g'
```

This lablog does the following: 

1. Remove # to activate the conda pangolin environment

2. Update pangolin version 

3. Update pangolin verison 

**WARNING** Check pangolin release in [github](https://github.com/cov-lineages/pangolin/releases). If there is a new release different from the installed a new environment and a new installation of the new relase of Pangolin are required. 

In case of different **percentages of N**  use: 

`pangolin --help` 

The option to change it is `--max-ambig` (By default 0.3 /1) 

After checking the lablog is correct, run the lablog: 

`bash lablog`

#### 9. Go inside the folder  ANALYSIS01,  into `_variants_table` folder <a name="variants"></a>
 
`cd ..`

**e.g**: `cd 20211227_variants_table/`

In here copy the lablog from the ANALYSIS01 `_variants_table` folder of the path from which we copied the previous lablog:  

**e.g**: `cp /data/bi/services_and_colaborations/CNM/virologia/SRVCNM530_20211207_SARSCOV271_icasas_S/ANALYSIS/20211209_ANALYSIS01_AMPLICONS_HUMAN/20211209_variants_table/lablog .`


Check the lablog as before: 

`cat lablog`

In this case the lablog should look something like this: 

```
#conda activate nf-core-viralrecon-1.2.0dev
cat ../samples_id.txt | while read in; do ln -s ../*_viralrecon_mapping/variants/varscan2/${in}.AF0.80.vcf.gz* .; done
#remove samples that didn't finish
VCF_FILES=$(ls *.gz | tr '\n' ' ')
echo "qsub -V -b y -j y -cwd -N BCFTOOLS_MERGE -q all.q bcftools merge -m none $VCF_FILES-Ov -o all_samples_merged.vcf" > _01_bcftools_merge.sh
echo "bcftools query -H -f '%POS\t%REF\t%ALT\t[%DP\t]\n' all_samples_merged.vcf > all_variants.table" > _02_bcftools_query.sh
echo "sed -i 's/\# //g' all_variants.table" > _03_parse_table.sh
echo "sed -i 's/\[[0-9]*\]//g' all_variants.table" >> _03_parse_table.sh

#Create template for SnpSift annotation
cat ../*_viralrecon_mapping/variants/varscan2/snpeff/*.AF0.80.snpSift.table.txt | sort -u > snpSift_template.txt
cat snpSift_template.txt | cut -f2,3,4,5,8,13,14 > snpSift_template_filtered.txt
cat ../*_pangolin/lineage_report.csv | tr ',' '\t' | cut -f 1,2 | sort -u | head -n -1 > samples_lineage.txt
echo "Rscript parser.R" > _04_create_tables.sh
cp /data/bi/services_and_colaborations/CNM/virologia/SRVCNM349_20210308_SARSCOV236_icasas_S/ANALYSIS/20210308_ANALYSIS01_AMPLICONS_HUMAN/20210324_variants_table/parser.R .
```

This lablog does the following: 

1.  Remove # to  activate   nf-core-viralrecon-1.2.0dev environment

2.  To remove samples that didn't finish

3. Create the executable  _01_bcftools_merge.sh that will call bcftools

4. Create the executable _02_bcftools_query.sh that will perform a  query in bcftools 

5.  Create executable _03_parse_table.sh 

6.  Create template for SnpSift annotation  order the files in ascending order 

7. Select the columns that contain important information from `snpSift_template.txt` into  `snpSift_template_filtered.txt`

8. Create ` samples_lineage.txt`from pangolin `lineage_report.csv` 

9. Create executable _04_create_tables.sh that will call the R script to create long and wide table 

10. Copy R script from previous service that will be used to create long table 
 



 



```python

```