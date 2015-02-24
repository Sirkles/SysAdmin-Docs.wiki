## What is Mounting and How to Install a Storage Device? ##
Once you have connceted a device to the motherboard, the system will place the device in the /dev/ folder. If you would like to access that device, you must mount it to your system. Temporary mounted items usually reside in the /mnt/ directory.

**Temporarily mounting drive:**	

1. Temporarily mount device sda1 to /usr/local
1. mount /dev/sda1 /usr/local	

**Automatic mounting at start-up setup:**

https://help.ubuntu.com/community/AutomaticallyMountPartitions

1. Install new Hardware (plug into Motherboard)
1. Boot, make certain device exists in /dev
1. use fdisk to partition drive
1. use mke2fs -t ext4 on each partition
1. use mkswap to inialize swap partitions
1. Add entries for each partition to the /etc/fstab file
1. Reboot


### Storage Device Commands ###

| Command                 	| Explanation                                                	|
|-------------------------	|------------------------------------------------------------	|
| hdparm -t drivelocation 	| Tests drive's disk read speeds                             	|
| hdparm -T drivelocatio  	| Test drive's cache read speeds                             	|
| df –h                   	| Displays all mounted partitions                            	|
| fsck                    	| This command can fix minor damage on ext3/ext4 filesystems 	|
| fdisk                   	| Used to partition drives                                   	|
| mke2fs -t ext4          	| Sets the file-system to ext4                               	|
| mkswap                  	| Used to create the swap partition                          	|
