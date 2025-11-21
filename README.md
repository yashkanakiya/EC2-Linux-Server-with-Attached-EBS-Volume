# EC2-Linux-Server-with-Attached-EBS-Volume

## 🚀 PROJECT GOAL

Create an EC2 instance → Create new EBS volume → Attach → Format → Mount → Make permanent.


### PHASE 1 — Create EC2 Instance

Go to EC2 → Instances → Launch Instance

Choose: AMI: ubuntu

Instance Type:  t3.micro

Create key pair / Existing key pair

Allow port 22 (SSH) in the security group

Launch instance

<img width="2560" height="1591" alt="image" src="https://github.com/user-attachments/assets/74a948e7-728c-46a4-9f68-41fed2cd73b5" />


### PHASE 2 — Create New EBS Volume

Go to EC2 → Elastic Block Store → Volumes

Click Create Volume

Choose:

Volume type: gp3 (recommended)

Size: 7 | 5 | 3 GB

Availability Zone: MATCH with EC2 instance

Click Create Volumes

<img width="2535" height="1175" alt="image" src="https://github.com/user-attachments/assets/9b73177a-82ab-4bd1-b0b2-4b780f418292" />


### PHASE 3 — Attach Volume to EC2

Select volume → Actions → Attach Volume

Choose EC2 instance

Set device name:

/dev/sde |  /dev/sdf |  /dev/sdg

Click Attach

<img width="2533" height="1163" alt="image" src="https://github.com/user-attachments/assets/e2497d45-3d34-405e-a691-389a2a22faec" />


### PHASE 4 — Login to EC2
```ssh -i yourkey.pem ec2-user@<public-ip>```

### PHASE 5 — Check New Volume

Run:

```lsblk```

output:

nvme1n1        259:5    0    7G  0 disk

nvme2n1        259:6    0    5G  0 disk

nvme3n1        259:7    0    3G  0 disk


### PHASE 6 — Create physical volume with LVM (logical volume management)

Run:
```
> sudo lvm
> pvcreate  /dev/nvme1n1  /dev/nvme2n1  /dev/nvme3n1
```

output:
```
> pvs  | pvdisplay 
```

  PV           VG    Fmt  Attr PSize  PFree
  
  /dev/nvme1n1       lvm2 a--  <7.00g       0
  
  /dev/nvme2n1       lvm2 ---   5.00g    5.00g
  
  /dev/nvme3n1       lvm2 a--  <3.00g 1016.00m
  

### PHASE 6 — Create volume group with LVM (logical volume management)

Run:
```
> sudo lvm
> vgcreate  yh_vg  /dev/nvme1n1  /dev/nvme3n1
```

output:
```
> vgs  | vgdisplay 
```

 VG    #PV #LV #SN Attr   VSize VFree
 
  yh_vg   2   1   0 wz--n- 9.99g 1016.00m


### PHASE 7 — Create logical volume with LVM (logical volume management)

Run:
```
> sudo lvm
> lvcreate  -L 10G -n lg_vol yh_vg
```

output:
```
> lvs | lvdispay
```

  LV     VG    Attr       LSize Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  
  lg_vol yh_vg -wi-ao---- 9.00g


### PHASE 8 — Create Mount Point

```
> mkdir /mnt/lg_vol_mount
```

### PHASE 9 — Forrmat Volume

```
> mkfs -t ext4 /mnt/lg_vol_mount
```

### PHASE 10 — Mount the Volume

```
> mount /dev/yh_vg/lg_vol /mnt/lg_vol_mount
```

output:

```
> lsblk | df -h
```

NAME           MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS

loop0            7:0    0 27.6M  1 loop /snap/amazon-ssm-agent/11797

loop1            7:1    0 73.9M  1 loop /snap/core22/2133

loop2            7:2    0 50.8M  1 loop /snap/snapd/25202

loop3            7:3    0 50.9M  1 loop /snap/snapd/25577

loop4            7:4    0   74M  1 loop /snap/core22/2163

nvme0n1        259:0    0    8G  0 disk

├─nvme0n1p1    259:1    0    7G  0 part /

├─nvme0n1p14   259:2    0    4M  0 part

├─nvme0n1p15   259:3    0  106M  0 part /boot/efi

└─nvme0n1p16   259:4    0  913M  0 part /boot

nvme1n1        259:5    0    7G  0 disk

└─yh_vg-lg_vol 252:0    0    9G  0 lvm  /mnt/lg_vol_mount

nvme2n1        259:6    0    5G  0 disk

nvme3n1        259:7    0    3G  0 disk

└─yh_vg-lg_vol 252:0    0    9G  0 lvm  /mnt/lg_vol_mount


### PHASE 11 — Extend Logical volume

```
> lvextend -L +1G /dev/yh_vg/lg_vol
```
