## Introduction
BU-ISCIII has two possible methods for results sharing with the requesting users. 

- **SAMBA share** located in neptunovirtual machine (See more in [[Server-Bioinfo01]])

- **Bioinformatics sFTP resource** managed with syncplify.me software mantained by the IT department.

Here we describe how to use this resources.

## Cleaning instructions
Independently of the delivery method you **MUST Clean the service folder** before making the delivery to the user. Only necessary results are shared with the researcher, therefore you need to mark somehow the folders you don't want to copy. We use "_NC" mark to rename folder we are not going to copy, by default we rename:
    
- RAW to RAW_NC
- TMP to TMP_NC
- Inside analysis:
    - 00-reads to 00_reads_NC
    - 02-preprocessing to 02_preprocessing_NC

Depending on the analysis more folders may not be needed, please evaluate which files are needed specially when they are really BIG files like fastq, bam, etc (Send only one bam per sample). Moreover you need to assure that analysis has been **cleaned** and not duplicates or intermediate files are sent to the researcher (unless the researcher specifically has requested them).

## Delivery methods
### SAMBA shares
<del>In section [[Server Bioinfo01]] was described panoramix as a virtual machine used as linux filesystem server. Panoramix is connected to ISCIII active directory and has a samba server for folder sharing. </del>Panoramix does no longer exist.

Neptuno is connected to ISCIII active directory and has a samba server for folder sharing. Configuration of new shared folders is delegated to user **bioinfoadm** managed by BU-ISCIII. Here we explain how to create new shared folders in neptuno:

1. Connect to panoramix using ssh, please ask for password if needed.
```Bash
ssh -X bioinfoadm@neptuno
``` 
2. Samba config file for shared folder configuration is located in ```/etc/samba/smbbioinfoadm.conf```. Each folder configuration is set using this template:
```
[bioinfo_doc]
   comment = Carpeta Compartida Unidad de Bioinformatica
   path = /srv/bioinformatica/bioinfo_doc
   browsable = yes
   read only = no
   guest ok = no
   valid users = @Bioinfo,iskylims
   #read list =
```

You can give access to active directory users, or to local neptuno users as in the example. For local users you have to create the local user and add it to the active directory database. For users in the active directory, just use their email without @isciii.es as username and, if it does not exists in the local machine, it will autmatically check in the active directory list.

```
## Look for commands to do this
```

3. Restart samba server for the changes to be effective.

```
sudo service smb restart
```

In order to deliver a service using SAMBA share you have to:
1. Create the samba share for the requesting lab if it does not exist yet.
2. Grant access to the requesting user, using its Active directory user.
3. Copy the results file to the shared folder.
```
rsync -rlv {result_files} bioinfoadm@neptuno:/srv/bioinformatica/{shared_folder}
```

4. Send the email with the needed instructions for the user to download the results.

### sFTP
ISCIII's sFTP is managed using [syncplify.me](https://www.syncplify.me/) software. BU-ISCIII has access to its own virtual sftp site ```sftpbioinfo```. Instructions for accessing the resouce are located in [[bioinfo_doc]]/documentation/sftp/Guía de Administración para Bioinformática de su Virtual SFTP.pdf. Also in this folder you can find a easy tutorial for setting up Filezilla and access the sftp.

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

1. Copy service results to /processing_Data/bioinformatics/sftp/{folder} excluding "_NC" folders, scripts, and lablogs.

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

Here you can see all virtual folders created (they match the folders you see in /processing_Data/bioinformatics/sftp). Click **Add** for creating a new one, it will be automatically created in the selected path (/processing_Dat/bioinformatics/sftp by default):
<img src="https://github.com/BU-ISCIII/BU-ISCIII/blob/master/images/syncfyme_tut3.PNG" width="100%"/>

Name the folder, you should use the same name as the folder in /processing_Data/bioinformatics/sftp. Then select the folder in the dropdown list menu. Finally save the changes:
<img src="https://github.com/BU-ISCIII/BU-ISCIII/blob/master/images/syncfyme_tut4.PNG" width="100%"/>

Now you have to add the user/s you are going to grant access to the virtual folder you just created. Go to Users tab in the left menu. You will see all the users present in the system, you can check if the user you are goint to add is already registered. If so go to the next step. If it is not created click on **Add** for adding a new user.
<img src="https://github.com/BU-ISCIII/BU-ISCIII/blob/master/images/syncfyme_tut5.PNG" width="100%"/>

There are two possibilities here:
- You want to grant access to a ISCIII user with a active domain user. If so you must set as username the ISCIII email for the user (smonzon@isciii.es, for instance), and you have to select active directory in the dropdown list menu. If you want to grant access to a user with no active domain user you can create a local user, name the username as you want and select Normal user in the dropdown list menu. In any case you have to select InfoSFTP in the remaining menu which will add the IT department SFTP basic user information to the users sftp home. Click next.
<img src="https://github.com/BU-ISCIII/BU-ISCIII/blob/master/images/syncfyme_tut6.PNG" width="100%"/>

Finally if there is a Normal user you will have to provide a password for the user, use a GOOD password as explained in the document [[bioinfo_doc]]/documentation/sftp/Guía de Administración para Bioinformática de su Virtual SFTP.pdf. If it is an active directory user you just need to press ok and finish the user creation, unless you want some special permission configuration.
<img src="https://github.com/BU-ISCIII/BU-ISCIII/blob/master/images/syncfyme_tut7.PNG" width="100%"/>

Once the user is created you have to grant access to the virtual folder you want. Click in Users tab, select the user you have just created and click Virtual Folders horizontal tab. Then add a new virtual folder and select the one you want to grant access to. **Important** mark the visible checkbox for the virtualfolder to be visible to the user. If you want to grant write permission you can set it here, by default only view and download is allowed. Finally **DON'T FORGET** to save user information in the upper right of the page!
<img src="https://github.com/BU-ISCIII/BU-ISCIII/blob/master/images/syncfyme_tut8.PNG" width="100%"/>

And that's all, you can add the virtual folder to your own user the same way you just did for the researcher in order to test with Filezilla if everything looks fine. You can add as many virtualfolders as you want to any users, you'll just see more folders once connected to the sftpbioinfo through Filezilla.