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
lvcreate -L [whatever space is left]T -n lv_home <vgroup>
lvcreate -L 30G -n lv_opt <vgroup>
lvcreate -L 20G -n lv_tmp <vgroup>
lvcreate -L 20G -n lv_var <vgroup>
lvcreate -L 2G -n lv_var_log <vgroup>
lvcreate -L 20G -n lv_root_all <vgroup>
```
5. Install your favourite Linux distribution on top of those partitions, assigning the following mounting points:
```
boot        -> boot     (ext4)
efi         -> efi      (unformated)
lv_root_all -> /        (ext4)
lv_root     -> /root    (ext4)
lv_home     -> /home    (ext4)
lv_opt      -> /opt     (ext4)
lv_tmp      -> /tmp     (ext4)
lv_var      -> /var     (ext4)
lv_var_log  -> /var/log (ext4)
swap        -> swap     (linux_swap)
```

## OS Installation

Right now we work with different flavours of minimal [Ubuntu 18.04 LTS](http://releases.ubuntu.com/18.04/). Once installation is complete, you will need to add the following packages:

1. `sudo apt update`
2. `sudo apt upgrade`
3. Open Ubuntu Software and add Canonical partners repository and proprietary drivers.
4. Inside Ubuntu Software, install libreoffice, gimp, inkscape, okular, and whatever else you need. To install Google Chrome, download the .deb package and install it using (double click and install inside Ubuntu Software).
4. Install the following packages:
```
sudo apt install synaptic gnome-tweak-tool tmux git vim zsh nfs-common cifs-utils filezilla singularity r-base openjdk-11-jdk openjdk-8-jdk net-tools
```
5. Install Rstudio by downloading the .deb package from their website.
6. Set up your ssh keys to work with your github account, and install our basic config: https://github.com/BU-ISCIII/dotfiles
7. You will want to check this: https://github.com/BU-ISCIII/BU-ISCIII/wiki/FAQs
