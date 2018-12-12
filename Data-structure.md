## Introduction

In this document we'll describe how the file system in Panoramix works. Note that there are other folders out of Panoramix (like the ones in BU-ISCIII GitHub) with their own documentation, and those will not be explained here.

The file system of the Bioinformatics Unit is located in Panoramix, a remote machine in Sinesio's campus. That machine is supervised and maintained by Servicios Informáticos, and Bioinfo01, an older and smaller server. Our file system is divided in two folders trees, both starting in “/processing_data”:

* /processing_data/bioinformatics/

* /processing_data/bioinfo_doc/

Only “/bioinfo_doc” is backed up, but it is allocated in Bioinfo01 and therefore it is considerably smaller than  “/bioinformatics”. For these two reasons, “/bioinformatics” is used for storing and processing data analysis while “/bioinfo_doc” is for storage of small static files only.



## Accessing files

As previously stated, both root folders are in Panoramix. In order to access them, first you will need an IT account with permissions to do it. Then you will just need to make sure that the folders are mounted on your machine. We will cover now how to do it in the two scenarios you may face:

#### 1. Working on your local workstation/PC:

By default, it is not likely the folders will be mounted on your local workstation/PC, unless another user manually mounted them. If that's the case, check who mounted the folders and under which user they are configured. You should unmount them if your user is not the one who mounted them, as you could experience errors (permissions, passwords, file ownership, …) if you use a different user.

To mount the remote folders in your local machine, you will need to create the folders “/processing_data/bioinformatics/” and “/processing_data/bioinfo_doc/” in your local machine (NOTE: you will need admin permissions to create them at “/”). Once they are created, mount the remote folders at need by entering the following commands in your terminal (changing <your_username> with your user name) :

`sudo mount -t cifs -o username=panoramix/<your_username> //panoramix/bioinfo_doc /processing_Data/bioinfo_doc`

`sudo sshfs -o allow_other,default_permissions <your_username>@asterix.isciii.es:/processing_Data/bioinformatics /processing_Data/bioinformatics`

Remember to unmount them when you finish working on them. Remote connections over the intranet timeout quickly, and leaving them mounted could cause you problems (usually fixed by hard unmounting the folders or rebooting your machine) next time you try to mount them.

#### 2. Working on the HPC environment:

Asterix and each of the Obelix nodes have direct access to “/processing_data/bioinformatics/”. There is no point in accessing “/processing_data/bioinf_doc/” static files from here, so the connection is not available from the HPC.