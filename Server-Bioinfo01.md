## Description
Bionfo01 is a HP ProLiant DL385 G7 server, with the next characteristics:
- 2 AMD Opteron  16 cores a 2.2GHz y 16 MB cache L3 (32 cores) 
- 128 GB RAM 4Rx4 PC3-8500R-7 RDIMM (8 modules of 16GB)
- 8 TB (6.37 TB) RAID 5. HP 1TB SAS 6Gbps MDL 7.2K 6,4cm hot plug.
- 7 TB network resource storage QNAP.
- 2 TB network resource storage (VNX).
- 2 network cards con 2 Gigabit Ethernet  ports each (HP NC382i Dual Port Multifunction Gigabit)
- 1 network card con 2 ports 10 Gigabit Ethernet

Bioinfo01 is virtualized using VMware vSphere 6 (ESXi 6), which allows the deployment of multiple virtual machines with different OS  at the same time without interference. The server is inside ISCIII's Vcenter which comprises all institution datacenters. BU-ISCIII Datacenter is identified as "Bioinformatica" and the ESXI server as "Bioinfo01".

Virtual machines are grouped in several pool resources which allows segmentation/reservation of hardware resources (CPU and RAM) and manage prioritization. 

Bioinfo01 is organized in the next pool resources:

- **Front-end machines:** VMs used by BU-ISCIII members and students.
- **Back-end machines:** VMs offered to ISCIII researchers with bioinformatic software for performing their own analysis. This is a service included in the Unit service portfolio.
- **Curso_ngs:** VMs used in the training courses organized by the Unit in the ISCIII.
- **Laboratory:** testing VMs.
- **Services:** VMs configured as service machines, currently panoramix (samba file server) and amnesix (backup file server).

### Front-end machines

### Back-end machines

### Curso_ngs

### Laboratory

### Services
