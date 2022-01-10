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
1. Create boot and boot efi as primary partitions gparted. Select filesystem as ext4 for boot and fat-fs for boot efi and partition /boot and /boot/efi, label as boot and boot efi. (500MB each)
When during software installation, select the following options:
   *  Which applications would you like to start with?
      *  Normal installation
   *  Other options
      *  Click on the Download updates while installing 
   *  Click Install third-party software for graphics and Wi-Fi hardware

   *  Installation type menu.
       *  Where would you like to install ?
          *  Click on the "Guided - use entire disk"
Create the user "bioinfoadm" with the password we all know and nobody talks about. 

Named your computer as, "PC-`<inventoryNumber>`"

## Steps after installation 

###  Users and groups
 
1. Create the following groups replacing the gid values for the ones defined in axterix:
```
sudo addgroup bioinfo
sudo groupmod -g <gid_bioinfo> bioinfo
sudo addgroup sshaccess
sudo groupmod -g <gid_sshaccess> sshaccess
sudo addgroup bioinfoaccess
sudo groupmod -g <gid_bioinfoaccess> bioinfoaccess
```
2. Add bioinfoadm user to the groups
```
sudo usermod -a -G bioinfoaccess bioinfoadm
sudo usermod -a -G sshaccess bioinfoadm
sudo usermod -a -G bioinfo bioinfoadm
```
3. Create your user `<user>` and add the following groups

3.1 If your user name is already defined in asterix use the same uid and gid as in asterix
```
sudo adduser <user> -u <uid>
sudo usermod -a -G bioinfoaccess,sshaccess,bioinfo,sudo <user>
sudo groupmod -g <gid> <user>
```
3.2 If you do not have user account in asterix yet, do the following:
```
sudo adduser <user>
sudo usermod -a -G bioinfoaccess,sshaccess,bioinfo,sudo <user>
```
3.2.1 If you get your user account in asterix after some time using your server, perform the following:
Use `id <user>` logged in asterix to know your assigned uid and gid, and change them in your local machine:
```
usermod -u <uid> <user>
groupmod -g <gid> <user>
```

  *  Change ownership of your files to the new uid and gid. In this example I am assuming 1001 was the uid and gid assigned by default when creating `<user>` in the local machine, adapt them if needed:
```
find / -group 1001 -exec chgrp -h <user> {} \;
find / -user 1001 -exec chown -h <user> {} \;
```

4. Reboot your server and login with your user.

### Install additional software
Once installation is complete, you will need to add the following packages:

1. `sudo apt update`
2. `sudo apt upgrade`
3. `sudo apt install tmux git git-flow vim vim-gtk zsh nfs-common cifs-utils filezilla docker.io openjdk-11-jdk openjdk-8-jdk net-tools desktop-file-utils openssh-server graphviz sshfs build-essential`
4. To install Google Chrome, download the .deb package and install it using (double click and install inside Ubuntu Software).
5. Optional software, according to your needs select the ones that apply to you.
```
sudo apt install synaptic gnome-tweak-tool nfs-common cifs-utils filezilla gimp inkscape okular 
```

## Basic bioinformatics software
Install miniconda. Download latest miniconda bundle in [Miniconda download page](https://docs.conda.io/en/latest/miniconda.html).
```
bash Miniconda3-latest-Linux-x86_64.sh
```
Write "yes" when asking for "Do you wish the installer to initialize Miniconda3" 


Add to /etc/profile.d/ this script:

```
cp {PATH_TO_BIOCONDA_INSTALL}/miniconda3/etc/profile.d/conda.sh /etc/profile.d/
```

Add this line to /etc/zsh/zshrc or /etc/bashrc depending on your favourite shell:

```
source /etc/profile.d/conda.sh
```

## Mount internal disk at startup
1. Get the uuid of your disk 
```
ls -al /dev/disk/by-uuid/
```
2. Copy the resultant UUID (for your disk) and then open fstab for editing
```
sudo vim /etc/fstab
```
3. Write the following lines at the end of the file by replacing the example value of the UUID by the one your disk
```
# data drive
UUID=19fa40a3-fd17-412f-9063-a29ca0e75f93 /media/data   ext4    rw,nosuid,nodev,relatime,stripe=8191 0 0
```
4. Test the fstab before rebooting (an incorrect fstab can render a disk unbootable).  To test do:
```
findmnt --verify
```

Normal 
2. Create swap primary partition at the end of the disk (8000 MB). Select filesystem as ext4 and partition name and label as swap.
3. Create pvolume in gparted with the rest of disk space. Select as filesystem lvm2 pv, and as partition name and label pvolume.(Remaining space)
4. Create vgroup and lvolumes with the command line as follows, where <vgroup> is "vg_<your_pc_name>", and <your_pc_name> is "pc" followed by the numeric code on the isciii's label of the physical machine: 
```
pvdisplay
vgcreate <vgroup> /dev/sda3
lvcreate -L 20G -n lv_root <vgroup>
lvcreate -L [whatever space you want to assign to your home]T -n lv_home <vgroup> # Left some space free so you can reassign this space in whatever partition you need in the future.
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
6. During OS installation, c
After installation is completed 
## Users and groups
 

1. Create your user `<user>` and the following groups:
```
adduser <user>
addgroup bioinfo
groupmod -g <gid_bioinfo> bioinfo
addgroup sshaccess
groupmod -g <gid_sshaccess> sshaccess
addgroup bioinfoaccess
groupmod -g <gid_bioinfoaccess> bioinfoaccess
```
2. Add users to the groups
```
usermod -a -G bioinfoaccess bioinfoadm
usermod -a -G sshaccess bioinfoadm
usermod -a -G bioinfo bioinfoadm
usermod -a -G bioinfoaccess <user>
usermod -a -G sshaccess <user>
usermod -a -G bioinfo <user>
usermod -a -G sudo <user>
```
**Note:** You have to restart in order to become sudo.

3. Use `id <user>` logged in asterix to know your assigned uid and gid, and change them in your local machine:
```
usermod -u <uid> <user>
groupmod -g <gid> <user>
```
4. Change ownership of your files to the new uid and gid. In this example I am assuming 1001 was the uid and gid assigned by default when creating `<user>` in the local machine, adapt them if needed:
```
find / -group 1001 -exec chgrp -h <user> {} \;
find / -user 1001 -exec chown -h <user> {} \;
```
5. Set `root` password and enable ssh as root:
```
apt install ssh
passwd
sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config
service ssh restart
```

6. Log off as root and bioinfoadm and log as `<user>`.

## OS Installation

Right now we work with different flavours of minimal [Ubuntu 18.04 LTS](http://releases.ubuntu.com/18.04/). Once installation is complete, you will need to add the following packages:

1. `sudo apt update`
2. `sudo apt upgrade`
3. Open Ubuntu Software and add Canonical partners repository and proprietary drivers.
4. Inside Ubuntu Software, install libreoffice, gimp, inkscape, okular, and whatever else you need. To install Google Chrome, download the .deb package and install it using (double click and install inside Ubuntu Software).
4. Install the following packages:
```
sudo apt install synaptic gnome-tweak-tool tmux git vim vim-gtk zsh nfs-common cifs-utils filezilla docker.io r-base openjdk-11-jdk openjdk-8-jdk net-tools desktop-file-utils openssh-server graphviz sshfs git-flow libreoffice
```
5. Install Rstudio by downloading the .deb package from their website.
6. Set up your ssh keys to work with your github account, and install our basic config: https://github.com/BU-ISCIII/dotfiles
7. You will want to check this: https://github.com/BU-ISCIII/BU-ISCIII/wiki/FAQs
8. Install nextflow:
```
wget -qO- https://get.nextflow.io | bash
sudo mv nextflow /usr/bin/
```
9. Install singularity:
```
sudo wget -O- http://neuro.debian.net/lists/xenial.us-ca.full | sudo tee /etc/apt/sources.list.d/neurodebian.sources.list
sudo apt-key adv --recv-keys --keyserver hkp://pool.sks-keyservers.net:80 0xA5D32F012649A5A9
sudo apt-get update
sudo apt-get install -y singularity-container
```
## Basic bioinformatics software
Install miniconda. Download latest miniconda bundle in [Miniconda download page](https://docs.conda.io/en/latest/miniconda.html).
```
bash Miniconda3-latest-Linux-x86_64.sh
```

Add to /etc/profile.d/ this script:

```
cp {PATH_TO_BIOCONDA_INSTALL}/miniconda3/etc/profile.d/conda.sh /etc/profile.d/
```

Add this line to /etc/zsh/zshrc or /etc/bashrc depending on your favourite shell:

```
source /etc/profile.d/conda.sh
```

Install software:
```
conda install -c bioconda samtools bwa fastqc trimmomatic prokka unicycler quast raxml mummer mauve mafft jellyfish htslib
```

## Set up BackUps plan

Install BackInTime:
```
sudo add-apt-repository ppa:bit-team/stable
sudo apt-get update
sudo apt-get install backintime-qt4
```

You can learn more about BackInTime at [documentation site](https://backintime.readthedocs.io/en/latest/index.html).

Backup schedule are running weekly, using BackInTime. to backup our home folder in a remote disk. We are mostly worried about our users data, software can always be reinstalled and containers redownloaded. In order to set up the backup of your home folder of your workstation, follow these steps:
1. Create your user in the machine containing the backup disks. At this point, the machine is `pc046614`.
2. Create a new rsa key and copy it to the repository:
```
ssh-keygen
ssh-copy-id <user>@10.15.60.49
```
3. ssh into `pc046614` and create your backup folder (if it does not exists already):
```
mkdir -p /media/backup
```
4. Open BackInTime in your machine and create the following backup plan:
![](https://raw.githubusercontent.com/BU-ISCIII/BU-ISCIII/master/images/backintime_general.png)
5. Select your home folder in the include tab, and whatever you want to exclude in the correspondent tab.
6. In autoremove, set it to this:
![](https://raw.githubusercontent.com/BU-ISCIII/BU-ISCIII/master/images/backintime_autoremove.png)
7. Click ok and done! Create your first one on demand to check if everything works.

## Mount disks on startup

1. Create a folder where the disk is going to be mounted:
```
mkdir /media/<disk_name>
```
2. Locate <disk_id> disk to mount. It should be in `/dev`
3. The command you will need to mount it is `mount /dev/<disk_id> /media/<disk_name>`. In order to make it run on boot we need to follow these steps:
* Execute `crontab`
```
crontab -e
```
* Select your favourite text editor (NANO is recommended by default).
* Add this line to the end of the file:
```
@reboot mount /dev/<disk_id> /media/<disk_name>
```
* Save and exit.

## Configure printers

The printer network in ISCIII is connected via samba, so first we need to install the samba client package:
```
sudo apt install smbclient
```

Also, you will need to download and extract the [PPD files for the printer models we have](https://cdn.kyostatics.net/dlc/es/driver/all/linux_8_1301_taskalfa3051.-downloadcenteritem-Single-File.downloadcenteritem.tmp/Linux_8.1301_TA...3051_x5x1ci.zip). 

Now we can start configuring them:
1. Open ubuntu settings manager
2. Go to "Devices" -> Printers, scroll down to the bottom of the list of printers and click on "Additional Printer Settings"
3. Click on "Add", and in the new window select "Network Printer" -> "Windows Printer via SAMBA"
4. Set SMB Printer Address to:
```
smb://eunapio/IMVirtual
```
5. Set Authentication to "Set authorization details now" and fill the details with your domain password and isciii/<your_domain_username>
6. Click on "Forward" and now select the option to use your PPD file. Download the PPD file from the manufacturer, for Kyocera are [here](https://www.kyoceradocumentsolutions.co.za/index/service___support/download_center.false.driver.TASKALFA3501I._.EN.html#). You will need to select the right PPD file in "/wherever_you_extracted_PDP_folder/Linux_8.1301_TA...3051_x5x1ci/EU/Spanish/Kyocera_CS_3051ci.PPD".
7. Finish the configuration setting the alias of the printer if you want and you are ready to go!

#### WARNING!
Due to internal configuration, if you are not allowed to print in colour you will not be able to print whatever you desire. You can only print word documents by opening them with libreoffice and printing with the advanced option "Colour: print text in black".