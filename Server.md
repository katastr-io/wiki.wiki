Server infrastructure is based on CentOS 7 that can be administered via GTS cloud administration GUI. The machine is accessible through SSH as well.

A 20 GB drive is mounted in `/mnt`.

To make server available on the net, the following command has to be run:
```
firewall-cmd --add-service https --permanent
```
