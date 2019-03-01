BU-ISCIII workstations are part of our desktop infrastructure, besides several screens, internal HDDs and external HDDs.

An inventory with IPs, HOSTNAMES and item ids can be found in our shared resource [[bioinfo_doc]], inside ```documentation/BUISCIII_DESKTOP_INFRASTRCUTURE.xlsx```.

## Software location

Common software from the OS repositories can be installed using the package manager.

Software or software versions not found in the repositories and inteded to be used by all users has to be compiled in `/opt/`, inside a folder named as the software and version. A symbolic link to the latest version of the software folder has to be created in `/opt`. This link is later added to `/etc/profile.d/extrapath` to make the latest version of the software available in `$PATH`.

Other software needed for testing, developing or one-time use can be installed in the local home folder of the user.

## Mounting remote drives

See [[Data Structure]].

## Clean installation
In live cd
1. Create boot and boot efi as primary partitions gparted. (500MB each)
2. Create pvolume in gparted with the rest of disk space. (Remaining space)
3. Create swap primary partition at the end of the disk. (Take 8GB from the previous partition)
4. Create vgroup and lvolumes with the command line as follows, where <vgroup> is "vg_<your_pc_name>", and <your_pc_name> is "pc" followed by the nomeric code on the isciii's label of the phiscal machine: 
```
    pvdisplay
    vgcreate <vgroup> /dev/sda3
    lvcreate -L 20G -n lv_root <vgroup>
    lvcreate -L 2T -n lv_home <vgroup>
    lvcreate -L 30G -n lv_opt <vgroup>
    lvcreate -L 20G -n lv_tmp <vgroup>
    lvcreate -L 20G -n lv_var <vgroup>
    lvcreate -L 2G -n lv_var_log <vgroup>
    lvcreate -L 20G -n lv_root_all <vgroup>
```