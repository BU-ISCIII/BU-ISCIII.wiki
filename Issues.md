# 1. I/O erros

We have observed many times jobs failing with no errors in the code, but because I/O errors. These jobs generate a binary `core.*` file up to 20Gb in size inside the job working directory.

HPC administrators do not know the reason for these errors. We are tracking them and our observations suggest that it may be related to java and python highly demanding processes.

# 2. HPC long response times

Sometimes the whole cluster (both access nodes and computing nodes) gets frozen, and the response times in the terminal can delay several minutes the ouput of a simple `ls` command. This may be slowing down running jobs too, but we still need to benchmark them in order to have reliable data about the issue.

HPC administrators do not know the reason for these issues.

# 3. Extreme slowdowns of running jobs

Sometimes the same job takes 6h of processing, others days. We are running statistics to try to discover what's happeining here, but most probably is related with #1 and #2. 

Until now, we have discovered it may caused by a bottleneck in the NFS connection, and extremely high meta-data access. Remember that in our cluster, /home (personal libraries and scripts), /opt (basically all software, including python, java and R) and /processing_Data/bioinformatics (all input, throughput and output data) share the same NFS.

This is a real example of the high meta-data access while taken some jobs were running at 12:06 of 31/07/2018, where we can see all drives mounted by NFS, tha all of them shar the same connection and that the meta-data traffic is nearly 45% of traffic:
```
[mjuliam@asterix02 ~]$ df -h
Filesystem            Size  Used Avail Use% Mounted on
/dev/mapper/rootvg-root_lv
                      976M  547M  379M  60% /
tmpfs                 2.9G     0  2.9G   0% /dev/shm
/dev/vda1             380M   98M  263M  28% /boot
/dev/mapper/rootvg-backup_lv
                      283M  2.1M  266M   1% /backup
/dev/mapper/rootvg-tmp_lv
                      976M  2.0M  923M   1% /tmp
/dev/mapper/rootvg-usr_lv
                      4.8G  3.6G  960M  80% /usr
/dev/mapper/rootvg-var_lv
                      2.0G  635M  1.2G  35% /var
/dev/mapper/rootvg-varlog_lv
                      976M   73M  852M   8% /var/log
172.21.31.11:/vol/HPC_opt
                       55G   50G  5.3G  91% /opt
172.21.31.11:/vol/HPC_users
                      200G   43G  158G  22% /home
172.21.31.11:/vol/Processing_UI/antibioticos
                       10T  8.5T  1.6T  85% /processing_Data/antibioticos
172.21.31.11:/vol/Processing_UI/microscopia_electronica
                       10T  8.5T  1.6T  85% /processing_Data/microscopia_electronica
172.21.31.11:/vol/Processing_UI/utic
                       10T  8.5T  1.6T  85% /processing_Data/utic
172.21.31.12:/vol/Processing_BI
                       20T   18T  2.0T  90% /processing_Data/bioinformatics
172.21.31.11:/vol/Processing_UI/epidemiologia
                       10T  8.5T  1.6T  85% /processing_Data/epidemiologia
//172.21.30.96/hpc-bioinfo
                      500G  187G  314G  38% /processing_Data/bioinformatics/sftp

[mjuliam@asterix02 ~]$ netstat | grep :nfs
tcp        0      0 172.21.31.56:1001           172.21.31.11:nfs            ESTABLISHED 
tcp        0      0 172.21.31.56:cadlock        172.21.31.12:nfs            ESTABLISHED 

[mjuliam@asterix02 ~]$ nfsstat -c
Client rpc stats:
calls      retrans    authrefrsh
282358238   33028      282369180

Client nfs v3:
null         getattr      setattr      lookup       access       readlink     
0         0% 82198035 29% 1679677   0% 11414798  4% 30968753 10% 56261     0% 
read         write        create       mkdir        symlink      mknod        
93076715 32% 55252292 19% 411667    0% 49195     0% 99170     0% 0         0% 
remove       rmdir        rename       link         readdir      readdirplus  
1251906   0% 84009     0% 208809    0% 24638     0% 8321      0% 3751611   1% 
fsstat       fsinfo       pathconf     commit       
1822359   0% 16        0% 8         0% 0         0% 
```

According to [Singularity documentation](https://singularity.lbl.gov/about): 
> On HPC systems a single image file optimizes the benefits of a shared parallel file system! There is a single metadata lookup for the image itself, and the subsequent IO is all directed to the storage servers themselves. Compare this to the massive amount of metadata IO that would be required if the container’s root file system was in a directory structure. It is not uncommon for large Python jobs to DDOS (distributed denial of service) a parallel meta-data server for minutes! 

So, using Singularity containers locally inside the computing nodes and working in the local `/scratch` with nextflow may help reducing the meta-data bottleneck and the overusage of `/opt` for every software, leaving the NFS connection only for reading input files and writing results.

Still, a local installation of software in each node instad in a shared `/opt` might be enough for less demanding pipelines and manual analysis.

Both solutions have to be impleneted and tested before exposing them to the HPC admins, or they may prevent us from doing it until the developement environment is ready.

HPC administrators do not know the reason for these issues.

# 4. Old libraries

Centos 6 sucks, we need to update.

# 5. Storage

# 6. Fastq files in a dedicate storage

