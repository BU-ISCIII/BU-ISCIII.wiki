# Index
1. [I can't copy data from the HPC to my workstation.](#I-can't-copy-data-from-the-HPC-to-my-workstation.)
2. [Keep ssh sessions alive](#Keep-ssh-sessions-alive)
3. [Decent working environment in Windows 10 WSL](#Decent-working-environment-in-Windows-10-WSL)
4. [Copy and export only visible cells in libreoffice calc](#Copy-and-export-only-visible-cells-in-libreoffice-calc)
5. [I've installed docker and now I can't connect to my machine with ssh](#I've-installed-docker-and-now-I-can't-connect-to my-machine-with-ssh)

## I can't copy data from the HPC to my workstation.
Take notice than ssh connection to HPC is unidirectional, I mean you can only access the HPC from your workstation, and you cannot access your workstation from the HPC. This means you have to copy date from your workstation to the HPC and **NOT** backwards.

## Keep ssh sessions alive
Asterix will kick you out every time you keep your connection idle for a set period of time. To avoid this annoying feature of the firewall, you can modify your ssh connection settings to send NULL packages every X seconds, which will keep your connection up and running. 

How you do it, depends on the tool you are using for ssh-ing. I will explain the modifications you have make in the most broadly used tools to send a keep-alive signal every 5 minutes.

### SHH

* If you have admin permissions on your machine (recommended):

Add the following lines to your "/etc/ssh/ssh_config" file

```
# Keep alive
Host *
    ServerAliveInterval 300
    ServerAliveCountMax 2
```

* If you don't have admin permissions (not tested):

Same as above, but you will have to modify your personal config file (usually "~/.ssh/config")

Now restart ssh service:
```
sudo service ssh restart
```

### PUTTY

In your session properties, go to Connection and under Sending of null packets to keep session active, set Seconds between keepalives to 300.

## Decent working environment in Windows 10 WSL
You have [here](https://github.com/BU-ISCIII/BU-ISCIII/wiki/Decent-working-environment-in-Windows-10-WSL) a great tutorial for that.

## Copy and export only visible cells in libreoffice calc
Filtered and hidden cells are always copied with libreoffice calc. In order to copy only selected cells, you need to install an addon: [Copy only visible cells](https://extensions.libreoffice.org/extensions/copy-only-visible-cells).

When exporting only visible cells to another format (i.e. tab or csv), first copy only visible cells to a new empty sheet and then export that sheet to the new format, or all hidden cells will be exported too.

## I've installed docker and now I can't connect to my machine with ssh
Docker uses a bridge network configuration by default in order to isolate containers from the host network. Unfortunately by default uses a 172.17.0.1/16 ip range that conflicts with IPs already in use in the ISCIII network.
You need to change this default range creating a file in `/etc/docker/daemon.json` with this info (the IP range doesn't matter as long as don't conflict with any IP in the network):
```
{                                                                                                                                                
"bip": "192.168.1.5/24"                                                                                                                           
}           
```