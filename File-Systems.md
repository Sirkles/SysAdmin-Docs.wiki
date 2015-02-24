**_Most information provided on this page was provided by Professor Tim Johnson from the University of Kansas_**

#Filesystems#
A filesystem is the methods and data structures that an operating system uses to keep track of files on a disk or partition; that is, the way the files are organized on the disk. The word is also used to refer to a partition or disk that is used to store the files or the type of the filesystem.

### What is a Journaling File System? ###
* Is not a separate file system, but is a characteristic of some filesystems.
* Keeps track of changes that will be made to the hard disk in a journal, before committing them to a file system.

### Seven types of files within Linux ###

* _To print the filetype of files: `ls -ld`_

| File Attribute 	| Definition             	|
|----------------	|------------------------	|
| [-]            	| Regular Files          	|
| [d]            	| Directories            	|
| [c]            	| Character device files 	|
| [b]            	| Block device files     	|
| [s]            	| Local Domain Sockets   	|
| [p]            	| Named Pipes            	|
| [l]            	| Symbolic Links         	|


## Digging into Filesystems within Linux ##

**In Linux/unix, filesystems are divided into 5 blocks**

1. Boot Block - This contains bootloader information
1. Super Block - This block tells the system where to find files
1. Dentry - This tells the system what files are in which directories
1. Inodes - This is a unique identifier for a file
1. Data Block

### Boot Block ###

* The Boot Block exists within the first few sectors of a file system.
* As noted above, this block contains the initial bootstrap program that is required to load the Operating System.

### Super Block ###
* It is important that this block is not lost or damaged. Fortunately, is often backed up by Linux. 
* The Super Block Contains
 *  Information about the type of Filesystem that is being used.
 *   the block size
 *   pointers to a list of free blocks
 *   the inode number to the root directory
 *   "Magic Number" - Indicates file format of files (or file signature) and location of the beginning of files

### Inodes ###
* Each File has an inode (unique indentifier)
* Consists of file information such as:
 * file ownership 
 * file type
 * file access permissions
 * sticky bit info
 * time of last access
 * number of links (hard/soft) to the file
 * pointers to the data block
 * size of file
* The first 12 pointers point to data blocks
* The 13th pointer points to an indirect block (pointer points to a pointer which points to data)
* The 14th pointer points to a double indirect
* The 15th points to a triple indirect
 *  `Direct: 12x4k = 48k`
 *  `Indirect: 1024x4k =  4MB`
 *  `Double indirect = 1024x1024x4k = 4GB`
 *  `Triple indirect = 1024x1024x1024x4k = 4 TB`
  * Therefore, the largest file that can exist on our filesystem is 4 TB