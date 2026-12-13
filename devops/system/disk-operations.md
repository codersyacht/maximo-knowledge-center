## Increase Disk Space

Check current disk space.

```CMD
df -k
```

```CMD
df -h
```

Output:

```
Filesystem           Size  Used Avail Use% Mounted on
devtmpfs             4.0M     0  4.0M   0% /dev
tmpfs                 32G     0   32G   0% /dev/shm
tmpfs                 13G  8.6M   13G   1% /run
/dev/mapper/cs-root  233G  4.1G  229G   2% /
/dev/vda1           1014M  324M  691M  32% /boot
tmpfs                6.3G     0  6.3G   0% /run/user/0
```
### Increase Disk Space

```CMD
lsblk (now we should see new /dev/vda3)
```
```CMD
NAME          MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
vda           252:0    0  250G  0 disk 
├─vda1        252:1    0    1M  0 part 
├─vda2        252:2    0    2G  0 part /boot
└─vda3        252:3    0  248G  0 part 
  ├─rhel-root 253:0    0  246G  0 lvm  /
  └─rhel-swap 253:1    0    2G  0 lvm  [SWAP]
```
after adding disk

```CMD
root@phantom:~# lsblk
NAME          MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
vda           252:0    0  250G  0 disk 
├─vda1        252:1    0    1M  0 part 
├─vda2        252:2    0    2G  0 part /boot
└─vda3        252:3    0  248G  0 part 
  ├─rhel-root 253:0    0  246G  0 lvm  /
  └─rhel-swap 253:1    0    2G  0 lvm  [SWAP]
vdb           252:16   0  750G  0 disk
```

```CMD
sudo pvcreate /dev/vdb
```
```CMD
sudo vgextend rhel /dev/vdb
```
```CMD
sudo lvextend -r -l +100%FREE /dev/rhel/root
```
```CMD
root@phantom:~# df -h /
Filesystem             Size  Used Avail Use% Mounted on
/dev/mapper/rhel-root  996G   23G  974G   3% /
```
```CMD
root@phantom:~# lsblk
NAME          MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
vda           252:0    0  250G  0 disk 
├─vda1        252:1    0    1M  0 part 
├─vda2        252:2    0    2G  0 part /boot
└─vda3        252:3    0  248G  0 part 
  ├─rhel-root 253:0    0  996G  0 lvm  /
  └─rhel-swap 253:1    0    2G  0 lvm  [SWAP]
vdb           252:16   0  750G  0 disk 
└─rhel-root   253:0    0  996G  0 lvm  /
```

