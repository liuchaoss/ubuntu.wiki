### ***1. check disk***
```
# show disk usage
df -h

# manipulate disk partition table
sudo fdisk -l

# list block devices
lsblk
```

### ***2. mount disk***
```
# create path
mkdir /disk/

# new file system
sudo mkfs.ext4 /dev/sda

# mount drive
sudo mount /dev/sda /diska/

# change ownership to specified user (optional)
sudo chown your-user /diska/
```

### ***3. mount disk permanently***
```
# check status
sudo blkid

# edit the file system table
sudo vi /etc/fstab

# add mount info at the end of the file fstab:
/etc/sda /diska ext4 defaults 0 0

# restart the machine
shutdown -r now
```