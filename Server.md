Server infrastructure is based on CentOS 7 that can be administered via GTS cloud administration GUI. The machine is accessible through SSH as well.

A 50 GB drive is mounted in `/mnt`. The app resides in `/opt/katastr.io`.

## /mnt drive

```
lsblk # list drives
mkfs.ext4 /dev/sdb 2>/dev/null
mount -t ext4 /dev/sdb /mnt/
```

Put `/dev/sdb                /mnt                    ext4    defaults        0 0` line inside `/etc/fstab` to persist the drive between server restarts.