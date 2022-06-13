### ***1. manipulate disk partition table ***

`sudo fdisk -l`

### ***2. list block devices***

`lsblk`

### ***3. mount diks***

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

