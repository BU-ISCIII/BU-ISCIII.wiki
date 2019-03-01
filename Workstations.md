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
 1  pvdisplay
    2  vgcreate vg_pc046614 /dev/sda3
    3  lvcreate -L 20G lv_root vg_pc046614
    4  lvcreate -L 20G -n lv_root vg_pc046614
    5  lvcreate -L 2T -n lv_home vg_pc046614
    6  lvcreate -L 30G -n lv_opt vg_pc046614
    7  lvcreate -L 20G -n lv_tmp vg_pc046614
    8  lvcreate -L 20G -n lv_var vg_pc046614
    9  lvcreate -L 2G -n lv_var_log vg_pc046614
   10  lvcreate -L 4G -n lv_swap1 vg_pc046614
   11  lvcreate -L 4G -n lv_swap2 vg_pc046614
   12  lvremove-L 4G -n lv_swap2 vg_pc046614
   13  lvremove -L 4G -n lv_swap2 vg_pc046614
   14  lvremove -n lv_swap2 vg_pc046614
   15  lvremove lv_swap2
   16  lvremove 
   17  lvremove lv_swap2
   18  df -h
   19  lvremove /dev/vg_pc046614/lv_swap2
   20  lvremove /dev/vg_pc046614/lv_swap1
   21  lvcreate -L 8G -n lv_swap1 vg_pc046614
   22  clear
   23  lvcreate -L 20G -n lv_root_all vg_pc046614
