# Table of Contents

1. [Introduction](https://github.com/dasec/fishy/wiki/Architecture#introduction)
2. [CLI](https://github.com/dasec/fishy/wiki/Architecture#cli) 
3. [Hiding Technique Wrapper](https://github.com/dasec/fishy/wiki/Architecture#hiding-technique-wrapper)
4. [Hiding Technique](https://github.com/dasec/fishy/wiki/Architecture#hiding-technique)
5. [Filesystem Detector](https://github.com/dasec/fishy/wiki/Architecture#filesystem-detector)
6. [Metadata Handling](https://github.com/dasec/fishy/wiki/Architecture#metadata-handling)
7. [Generating Test Images](https://github.com/dasec/fishy/wiki/Architecture#generating-test-images)
8. [Filesystem Info](https://github.com/dasec/fishy/wiki/Architecture#filesystem-info)


# Introduction

One of the goals during development of _fishy_ was keeping a modular structure. Separate layers enable the encapsulation of functions. The logical procedure of using _fishy_ is as follows:
The _CLI_ (Command Line Interface) evaluates the parameters entered by the user and calls the appropriate _hiding technique wrapper_ which checks the file system type and calls for the appropriate _hiding technique_. If the _hiding technique_ is calling its write method, it will write a json file to disk containing metadata used to restore the hidden data.

![Modular structure of the framework fishy](https://i.imgur.com/uKJjgW3.png)


The command line argument parsing is implemented in _cli.py_ while the _hiding technique wrapper_ is located in the root module. They convert input data into streams, cast/read/write the specific _hiding technique_ metadata and call the appropriate methods related to the chosen _hiding technique_.

File system type detection of a certain image happens through the _hiding technique wrapper_ which calls on the _filesystem_detector_. The _filesystem_detector_ uses filesystem detection methods implemented in the filesystem modules.
The _filesystem-specific hiding techniques_ provide the actual functionality and provide at least read, write and clear methods to read, hide or delete data. Additionally, the _hiding techniques_ use _pytsk3_ or custom filesystem parsers (which are located in the particular filesystem package) to gather information about about the given filesystem.

# CLI 

The _CLI_ (Command Line Interface) is the user interface for this toolkit. Each hiding technique is accessible through a dedicated subcommand, each of which defines further options. The _CLI_ can read the data a user wants to hide either from a file or from stdin. Similarly, if a user wants to read hidden data, that data can be returned via stdout or written to a file.

The main objective of the _CLI_ is to parse command line arguments and call the appropriate _hiding technique wrapper_. If data is read from a file, the _CLI_ is also tasked with turning the input into a buffered stream, on which the _hiding technique_ operates.

# Hiding Technique Wrapper
Each type of _hiding technique_ has its own _wrapper_ that gets called by the _CLI_ and in turn calls the filesystem specific _hiding technique implementation_ based on the filesystem type. The filesystem type is determined by calling the _filesystem detector_ function. 

The read and clear methods require the metadata which is recorded during the write operation. Thus, the _wrapper_ is also responsible for writing and reading metadata files and providing _hiding technique_ specific metadata objects for the aforementioned methods. Similarly, if the user wants to read hidden data into a file instead of stdout, the _wrapper_ is also responsible for opening and writing this file. 

# Hiding Technique

The _hiding technique_ implementations are the core functionalities of this toolkit. Each technique offers a minimum of three methods - read, write and clear. They operate on streams to guarantee high reusability.

Every _hiding technique_ is called by the _wrapper_ after the toolkit receives a valid input via the _CLI_.
To get information about a filesystem, the hiding techniques use filesystem parsers (either _pytsk3_ or a custom parser implementation within the appropriate filesystem package).

Should a _hiding technique_ require metadata to restore hidden data, it must implement a _hiding technique_ specific metadata class. This specific class determines and writes all needed metadata during the hiding process. The write method returns this data so the _hiding technique wrapper_ can serialize and pass it to the appropriate read and clear methods.

If a write method fails all previously written data has to be cleared before exiting. 

The clear method overwrites all hidden data with zeros leaves the filesystem in a consistent state. 
__Warning__: The clear method does not perform erasure of data in terms of any regulatory compliance - neither does it ensure that all possible traces of are removed from the filesystem. __Do not__ rely on this method to securely wipe hidden data from the disk. 

Besides read, write and clear it is possible to implement additional methods for hiding techniques.

To get more information about each currently implemented hiding technique, visit [the dedicated page](https://github.com/dasec/fishy/wiki/Hiding-Techniques).


# Filesystem detector
The _filesystem detector_ is a simple wrapper function to unify calls to the filesystem detection functions which are located within the corresponding filesystem packages. 

# Metadata Handling
Most hiding techniques require additional information to restore hidden data. This information will be stored in a .json metadata file, produced during a _hiding technique's_ write method. The class _fishy.metadata_ provides both functions to read and write metadata as well as automatic encryption and decryption of the metadata if a password is provided. 

The purpose of this class is to ensure that all metadata objects have a similar data structure. This way the program can detect a wrong _hiding technique_ method to restore hidden data early on. 

When implementing a new _hiding technique_ it must have its own metadata class specific to this _hiding technique_. This way the _hiding technique_ can decide which additional information is needed to restore the data later on. When calling this _technique's_ write method, this information is then given to the _wrapper_, where it is serialized and stored. 


# Generating Test Images
## FAT and NTFS
With help from the script _create_testfs.sh_ you can create prepared filesystem images. These already include files which get copied from _utils/fs-files/_. These filesystems are supposed to be used to develop new _hiding techniques_ and perform unit tests.

The script has a few requirements:
* _sudo_ - to get mount permission while creating images
* _mount_ and _umount_ executables
* _mkfs.vfat, mkfs.ntfs, mkfs.ext4_
* _dd_ - to create an empty image file 

```bash
./create_testfs.sh
```
This will create a set of test images.

The script is capable of handling "branches" to generate multiple images with a different file structure. This is especially useful when writing unit tests that expect a certain file structure on the tested filesystem. 

In case you want to use existing test images while running unit tests, create a file called _.create_testfs.conf under _utils_. Here you can define the variable _copyfrom_ to provide a directory where your existing test images are located. 
Example:
```bash
copyfrom="/my/images/folder"
```
To build all images that might be necessary for unit testing, run
```bash
./create_testfs.sh -t all
```
These files are currently included in the stable 1 branch: 
```
                                                 .
    regular file                                 ├── another
    parse longfilenames in fat parser            ├── areallylongfilenamethatiwanttoreadcorrectly.txt
    parse files greater than one cluster         ├── long_file.txt
    test fail of writes into empty file slack    ├── no_free_slack.txt
    regular directory                            ├── onedirectory
    test reading files in sub directories        │   ├── afileinadirectory.txt
    parse long filenames in directories          │   ├── areallylongfilenamethatialsowanttoreadassoonaspossible.txt
    test parsing files in nested sub dirs        │   └── nested_directory
    test parsing files in nested sub dirs        │       └── royce.txt
    test if recursive directory parsing works    └── testfile.txt
```

## ext4

As of this moment, you still have to generate the ext4 image manually.

```
    dd if=/dev/zero of=file.img bs=4M count=250
    mkfs ext4 -F file.img
    sudo mkdir -p /tmp/mount_tmp/ && sudo mount -o loop,rw,sync file.img /tmp/mount_tmp
    sudo chmod -R ug+rw /tmp/mount_tmp
    sudo mv <files> /tmp/mount_tmp/
```

# Filesystem Info

This chapter is supposed to give a small look at the most important data structures of FAT, NTFS and ext4.

## FAT

Despite its age, the FAT filesystem is a heavily used filesystem, most often found on small sized devices such as USB
sticks and SD-Cards. Its simple structure makes it easy to understand and lightweight implementations are possible.
During its evolution the original FAT specification was extended to fit the growing disk sizes of hard drives, and
resulted in various variants. Nowadays, the most common variants are FAT12, FAT16 and FAT32. Besides some
details, which we will cover later, the main difference between these FAT types is the address size, used for addressing
clusters in the data area. All three FAT types share a similar structure, consisting of

* reserved sectors, including the bootsector
* file allocation table
* root directory region
* data region

Important units in a FAT filesystem are _sectors_ as the smallest logical unit for the pre data region and _clusters_ as the smallest logical unit in the data region. The size of a _cluster_ is defined by _cluster size = sector size * sectors per cluster_.


### Reserved Sectors
Reserved sectors are always located at the beginning of a FAT filesystem. The most important types are the _bootsector_,
which starts at offset 0 and the _FS Information Sector_ which is used by FAT32.

### Bootsector
The _bootsector_ contains important metadata about the filesystem. It consists of a core section, which is the same for
every FAT type, and an extended region, which differs across the different types.
Among others, the core region of the _bootsector_ includes the sector size, the count of sectors per cluster and the count
of root directory entries.
The extended region stores the filesystem type value. FAT32 filesystems also store the address of the root directory
cluster and the start value of the FS information sector here.


### FS Information Sector
FAT32 includes a _Filesystem information sector_ in the reserved sectors. It stores some additional metadata about the
filesystem, which can be used to increase read and write performance. Interesting values are the count of free sectors
and the id of the last written cluster.

### File Allocation Table

The _File Allocation Table_ records the status of data clusters. Depending on the type the size varies between 12 to 32
bit per record. Mainly there are four different status values.
* Free cluster
* Bad cluster
* Last cluster
* Next cluster in a cluster chain

The free cluster status is used to mark a cluster as free. This means, that during the write process this cluster can be
used to write data into. If data was written into a cluster, the corresponding FAT entry is set to the last cluster value. If the written file is greater than the cluster size, multiple clusters will be allocated. The first cluster then points to the id of the next cluster, creating a chain of used clusters. The last cluster in this chain is terminated with the ‘Last cluster’ value. The bad cluster status indicates a faulty sector in this cluster. Once this status is set, the filesystem will never use this cluster again.

### Root- and Subdirectories
The root directory holds the start directory of the filesysten (“/”). For FAT12 and FAT16 it starts directly behind the file allocation table. The location in FAT32 filesystems is determined by the Root directory address field of the bootsector. It holds a series of directory entries.
A directory entry stores information about a file or subdirectory:
* Name
* Extension
* Attributes (subdirectory, hidden, readonly, . . . )
* start cluster
* size

Subdirectory entries use the start cluster field to point to a cluster that then again holds a series of directory entries.


## NTFS

The New Technologies File System (NTFS) was designed by Microsoft and is the standard file system of Microsoft
operating systems starting from Windows NT/2000. NTFS is a significantly more complex file system than FAT with
many features to enhance reliability, security and scalability. Unfortunately, there is no official published specification for NTFS from Microsoft and low-level details can only be found in unofficial descriptions.


### Everything is a file

“Everything is a File” is the most important concept in the design of NTFS. Each byte of an NTFS file system belongs
to a file and the entire file system is considered a data area. Even system data and meta data, which are usually hidden
by other file systems, are allocated to files and could be located anywhere in the volume. Consequently, NTFS file
systems do not have a specific layout apart from the first sectors of the volume containing the boot sector and initial
program loader.

### Master File Table

The Master File Table (MFT) contains an entry for every file and directory stored in a NTFS partition. It contains the
necessary metadata such as the file name, -size, and the location of the stored data. MFT entries allocate a fixed size,
usually 1024 bytes, but only the first 42 bytes have a defined purpose (MFT Entry Header). The remaining bytes store
attributes, which contain the metadata for a file (e.g.: $STANDARD_INFORMATION, $FILE_NAME, $DATA).

### File System Metadata Files
NTFS stores its administrative Data in metadata files, which contain central information about the NTFS file system.
Their names start with dollar character $ and the first letter is capitalized (except for ’.’). Microsoft reserves the first 16 MFT entries for file system metadata files. The following table contains the standard NTFS file system metadata
files (Brian Carrier, p.202):

|Entry|File Name|Description|
|-----|---------|-----------|
| 0 | $MFT | Entry for MFT itself |
| 1 | $MFTMirr | Backup of the first entries in MFT |
| 2 | $LogFile | Journal that records metadata transactions |
| 3 | $Volume | Volume information (label, identifier, version) |
| 4 | $AttrDef | Attribute information (identifier values, name, sizes) |
| 5 | . | Root directory of filesystem |
| 6 | $Bitmap | Allocation status of each cluster in filesystem |
| 7 | $Boot | Boot sector & boot code for filesystem |
| 8 | $BadClus | Clusters that have bad sectors |
| 9 | $Secure | Information about security and access control for files |
| 10 | $Upcase | Uppercase version of every Unicode character |
| 11 | $Extend | Directory that contains files for optional file extensions.Microsoft does not typically place the files in this directory into the reserved MFT entries. |

## ext4

The fourth extended filesystem is ext3's successor in Linux’s journaling filesystems, published first in 2006 by Andrew
Morton. It still supports ext3, but uses 48bit for block numbers instead of 32bit. This results in bigger partitions up
to 1 EiB. Furthermore it is now possible to use extents, which unite several contiguous blocks, improving handling of large files and performance. Moreover ext4 introduces better timestamps on a nanosecond basis, checksums for its
journal and metadata, online defragmentation, flex groups and other improvements.
The standard block size for ext4 is 4096 byte, but 1024 and 2048 are possible, too. These interfere with the ‘superblockslack’ hiding technique shown later. The filesystem itself consists of a bootsector and flex groups, holding block groups.

### Superblock

The superblock contains general information about the filesystem bock counts, sizes, states, versions, timestamps
and others. It is located at byte 1024 of the filesystem and uses 1024 byte of its block, creating a superblock-slack
(depending on the block size). Redundant copies of the superblock are stored in block groups with numbers 0 and to
the power of 3, 5 and 7, unless the sparse_super feature flag is not set, which will store these redundant copies in each
block group. Entries are amongst other information:

* total block and inode count
* blocks per block group
* unused block count
* first unused inode
* reserved GDT block count

### Group Descriptor Table GDT

The GDT is located behind the superblock in the filesystem and gets stored accordingly. It holds group descriptor entries for each block group, containing:
* address of block bitmap
* address of inode bitmap
* address of inode table
* unused block, inode and directory count
* flags
* checksums

### Inodes

An inode stores metadata of a file, such as:
* timestamps
* user/group permissions
* data references

The size varies, default is 256 Byte. An inode table holds a list of all inodes of its block group.

### Inode Extents

The extents replace ext3s indirect addressing and reduce data fragmentation. An inode can store 4 extents, further
extents can be stored in a tree structure, each mapping up to 128MiB of contiguous blocks.

### Reserved GDT Blocks

These blocks are reserved for expansion of the filesystem, which creates larger group descriptor tables. Therefore it is
usable for data hiding as long as the filesystem does not get expanded.

### Journal

The journal guarantees a successful write operation. After a committed data transaction is written to the disk, it is
saved to a 128MiB big section on the disk, the journal. From there it gets written to its final destination and can be
restored in case of a power outage or data corruption during the write operation.



