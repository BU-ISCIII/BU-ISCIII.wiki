## Introduction
BU-ISCIII has two possible methods for results sharing with the requesting users. 

- **SAMBA share** located in panoramix virtual machine (See more in [[Server-Bioinfo01]])

- **Bioinformatics sFTP resource** managed with syncplify.me software mantained by the IT department.

Here we describe how to use this resources.
## Delivery methos
### SAMBA shares


### sFTP
ISCIII's sFTP is managed using syncplify.me software. BU-ISCIII has access to its own virtual sftp site ```sftpbioinfo```. Instructions for accessing the resouce are located in [[bioinfo_doc]]/documentation/sftp/Guía de Administración para Bioinformática de su Virtual SFTP.pdf

BU-ISCIII has a shared folder named sftp an located in ```/processing_Data/bioinformatics/sftp``` with 500 gb available for data sharing. Any folder/file copied to this directory is seen in the virtual sftp site for access and sharing configuration. A folder for each ISCIII research group is generated and shared with the service requesting users, also custom folders can be generated for specific purposes. sftp folder looks like this:

```
pwd
    /processing_Data/bioinformatics/sftp
ls
labbacteriavac
SpainUDP
GeneticDiagnosis
...
```
#### Steps for delivering a service

1. Clean service folder. Only necessary results are shared with the researcher, therefore you need to mark somehow the folders you don't want to copy. We use "_NC" mark to rename folder we are not going to copy, by default we rename:
    - RAW to RAW_NC
    - TMP to TMP_NC
    - Inside analysis:
        - 00-reads to 00_reads_NC
        - 02-preprocessing to 02_preprocessing_NC
Depending on the analysis more folders may not be needed, please evaluate which files are needed specially when they are really BIG files like fastq, bam, etc (Send only one bam per sample). Moreover you need to assure that analysis has been **cleaned** and not duplicates or intermediate files are sent to the researcher (unless the researcher specifically has requested them).

2. Copy service results to /processing_Data/bioinformatics/sftp/{folder} excluding "_NC" folders, scripts, and lablogs.

```Bash
rsync -rlv --exclude "*_NC" --exclude "*.sh" --exclude "lablog" --exclude "*.R" {service_path} {sftp_shared_folder}
```

Once this is set there are two possibilities:
    - If there is any folder already created for the requesting user use that folder and that's all. The folder has been already configurated in the virtual sftp site and the researcher has the data available for dowload.
    - If there is no suitable folder, create it and follow **step 2** for configurate the access to it.

3. Configure sftp shared folder access.
Go to virtual sftp site, an use our credentials to access it, as said below you can find this information in [[bioinfo_doc]]/documentation/sftp/Guía de Administración para Bioinformática de su Virtual SFTP.pdf

<img src="https://github.com/BU-ISCIII/BU-ISCIII/blob/master/images/syncfyme_tut1.PNG" width="50%"/>

Once logged in go to Virtual File Systems tab on the left menu:
<img src="https://github.com/BU-ISCIII/BU-ISCIII/blob/master/images/syncfyme_tut2.PNG" width="100%"/>

Here you can see all virtual folders created (they match the folders you see in /processing_Data/bioinformatics/sftp). Click **Add** for creating a new one:
<img src="https://github.com/BU-ISCIII/BU-ISCIII/blob/master/images/syncfyme_tut3.PNG" width="100%"/>

Name the folder, you should use the same name as the folder in /processing_Data/bioinformatics/sftp. Then select the folder in the dropdown list menu. Finally save the changes:
<img src="https://github.com/BU-ISCIII/BU-ISCIII/blob/master/images/syncfyme_tut4.PNG" width="100%"/>


<img src="https://github.com/BU-ISCIII/BU-ISCIII/blob/master/images/syncfyme_tut5.PNG" width="100%"/>

<img src="https://github.com/BU-ISCIII/BU-ISCIII/blob/master/images/syncfyme_tut6.PNG" width="100%"/>

<img src="https://github.com/BU-ISCIII/BU-ISCIII/blob/master/images/syncfyme_tut7.PNG" width="100%"/>

<img src="https://github.com/BU-ISCIII/BU-ISCIII/blob/master/images/syncfyme_tut8.PNG" width="100%"/>