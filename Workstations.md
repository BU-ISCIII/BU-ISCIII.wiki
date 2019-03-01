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
1. Create boot and boot efi as primary partitions gparted.
2. Create pvolume in gparted with the rest of disk space.
3. Create vgroup and lvolumes with the command line.
```
    pvdisplay
    vgcreate vg_pc046614 /dev/sda3
    lvcreate -L 20G -n lv_root vg_pc046614
    lvcreate -L 2T -n lv_home vg_pc046614
    lvcreate -L 30G -n lv_opt vg_pc046614
    lvcreate -L 20G -n lv_tmp vg_pc046614
    lvcreate -L 20G -n lv_var vg_pc046614
    lvcreate -L 2G -n lv_var_log vg_pc046614
    lvcreate -L 8G -n lv_swap vg_pc046614
    lvcreate -L 20G -n lv_root_all vg_pc046614
```