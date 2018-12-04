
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

### PUTTY

In your session properties, go to Connection and under Sending of null packets to keep session active, set Seconds between keepalives to 300.