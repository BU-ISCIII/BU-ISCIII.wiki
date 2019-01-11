BU-ISCIII workstations are part of our desktop infrastructure, besides several screens, internal HDDs and external HDDs.

An inventory with IPs, HOSTNAMES and item ids can be found in our shared resource [[bioinfo_doc]], inside ```documentation/BUISCIII_DESKTOP_INFRASTRCUTURE.xlsx```.

## Mounting remote drives

Panoramix has to be mounted each time the machine is restarted:

```sudo mount -t cifs -o username=panoramix/<user_name> //panoramix/bioinfo_doc /processing_Data/bioinfo_doc```

Only on demand (the command crashes sometimes and need to be killed and remounted), you can mount bioinformatics' shared folder from the HPC:

```sudo sshfs -o allow_other,default_permissions <user_name>@asterix.isciii.es:/processing_Data/bioinformatics /processing_Data/bioinformatics```

If stuck, `kill -9` and:

```sudo fusermount -uz /processing_Data/bioinformatics```

## Software location

Common software from the OS repositories can be installed using the package manager.

Software or software versions not found in the repositories and inteded to be used by all users has to be compiled in `/opt/`, inside a folder named as the software and version. A symbolic link to the latest version of the software folder has to be created in `/opt`. This link is later added to `/etc/profile.d/extrapath` to make the latest version of the software available in `$PATH`.

Other software needed for testing, developing or one-time use can be installed in the local home folder of the user.


