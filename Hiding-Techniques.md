# Table of Contents
1. [File Slack (FAT, NTFS, EXT4)](https://github.com/dasec/fishy/wiki/Hiding-Techniques#file-slack)
2. [MFT Slack (NTFS)](https://github.com/dasec/fishy/wiki/Hiding-Techniques#mft-slack)
3. [Additional Cluster Allocation (FAT, NTFS)](https://github.com/dasec/fishy/wiki/Hiding-Techniques#additional-cluster-allocation)
4. [Bad Cluster Allocation (FAT, NTFS)](https://github.com/dasec/fishy/wiki/Hiding-Techniques#bad-cluster-allocation)
5. [Reserved GDT Blocks (EXT4)](https://github.com/dasec/fishy/wiki/Hiding-Techniques#reserved-gdt-blocks)
6. [Superblock Slack (EXT4)](https://github.com/dasec/fishy/wiki/Hiding-Techniques#superblock-slack)
7. [OSD2 (EXT4)](https://github.com/dasec/fishy/wiki/Hiding-Techniques#osd2)
8. [obso_faddr (EXT4)](https://github.com/dasec/fishy/wiki/Hiding-Techniques#obso_faddr)
9. [Additional Commands (fattools, metadata)](https://github.com/dasec/fishy/wiki/Hiding-Techniques#additional-commands)

# File Slack
The _fileslack_ subcommand provides functionality to read, write and clean the file slack of files in a filesystem.
Available for these filesystem types:
* FAT
* NTFS
* EXT4

The smallest unit of a filesystem is called cluster or block (EXT4). The size of these units is determined during the creation of the filesystem. It can be calculated in the following way: sector size * sectors per cluster.
If a file is smaller than the cluster size an empty space usually called _file slack_ within that cluster is produced. 
This empty space can be used to hide data.

_File slack_ is composed of two separate _Slack_ components - _RAM slack_ and _Drive slack_. _RAM slack_ starts at the end of a file and ends at the end of the sector. _Drive slack_ on the other hand encompasses the area at the end of the _RAM slack_ and ends at the end of the cluster. Most FAT and NTFS filesystem implementations fill the RAM slack with zeroes - this has to be accounted for when trying to hide data using _file slack_. 

EXT4 does not distinguish between _RAM slack_ and _Drive slack_ and fills up the entire potential slack area with zeroes. Therefore detection of _File slack_ hiding is very likely.

__Capacity__: __High__ - Reliant on block size, cluster size and file sizes. (_(cluster size - block size)  stored files._)

__Detectability__: __Medium__ - Testing with _fsck.fat_, _chkdsk_(NTFS) and fsck.ext4 show no immediate clues. Manual detection or detection via specific tools is easiest in EXT4 due to the fact that EXT4's slack is usually filled with zeroes. 

__Stability__: _Low_ - If size of the original file changes the hidden data could be overwritten.

```
# write into slack space
$ echo "TOP SECRET" | fishy -d testfs-fat12.dd fileslack -d myfile.txt -m metadata.
˓→json -w
# read from slack space
$ fishy -d testfs-fat12.dd fileslack -m metadata.json -r
TOP SECRET
# wipe slack space
$ fishy -d testfs-fat12.dd fileslack -m metadata.json -c
# show info about slack space of a file
$ fishy -d testfs-fat12.dd fileslack -m metadata.json -d myfile.txt -i
File: myfile.txt
Occupied in last cluster: 4
Ram Slack: 508
File Slack: 1536
```

# MFT-Slack
The _mftslack_ subcommand provides functionality to read, write and clean the slack of mft entries in a filesystem.
Available for these filesystem types:
* NTFS

The _Master File Table (MFT)_ contains all necessary metadata for every file and every folder of a NTFS partition. An entry in MFT doesn't necessary use all of its allocated space - the unused space could even still contain parts of previous entries, which makes the _MFT Entry Slack_ an inconspicuous place to hide data. 

NTFS uses Fixup to determine bad sectors and data structures. Whenever a MFT entry is written to a disk, its last two bytes are being used as a signature. It is important not to overwrite these two bytes when hiding data, else the MFT can become damaged. NTFS saves a copy of at least the first four MFT entries (_$MFT, $MFTMirr, $LogFile, $Volume_) in a file named $MFTMirr in case of needed recoveries. To stop detection of hidden data via chkdsk you have to hide a copy of the 
original hidden data at the corresponding entry in $MFTMirr.

__Capacity__: __High__ - dependent on allocated MFT entry size and their actual size. _(allocated size - actual size) - 2_ can be saved per Fixup value.

__Detectability__: __High__ - _domirr_ protects you from chkdsk detection, there will still be an error detected in $MFTMirr.

__Stability__: __Low__ - Hidden data could get overwritten when MFT entries change.



```
# write into slack space
$ echo "TOP SECRET" | fishy -d testfs-ntfs.dd mftslack -m metadata.json -w
# read from slack space
$ fishy -d testfs-ntfs.dd mftslack -m metadata.json -r
TOP SECRET
# wipe slack space
$ fishy -d testfs-ntfs.dd mftslack -m metadata.json -c
```

# Additional Cluster Allocation

The _addcluster_ subcommand provides methods to read, write and clean additional clusters for a file where data
can be hidden.
Available for these filesystem types:
* FAT
* NTFS

The additional clusters are either unallocated or assigned to a file. If you assign a cluster to file the filesystem will no longer try to use the cluster which gives you space to hide data. 

An issue arises if the associated file grows. In that case the file might overwrite your hidden data.

__Capacity__: __High__ - This technique uses entire clusters and is therefore only limited by _count_of_clusters_.

__Detectability__: __Medium__ - chdsk in NTFS can be tricked into not noticing the hidden data if the file attributes are adjusted. fsck.fat for example will detect if cluster chains are bigger than the defined directory entries.

__Stability__: __Low__ - Hidden data can be overwritten if associated files grow.




```
# Allocate additional clusters for a file and hide data in it
$ echo "TOP SECRET" | fishy -d testfs-fat12.dd addcluster -d myfile.txt -m metadata.
˓→json -w
# read hidden data from additionally allocated clusters
$ fishy -d testfs-fat12.dd addcluster -m metadata.json -r
TOP SECRET
# clean up additionally allocated clusters
$ fishy -d testfs-fat12.dd addcluster -m metadata.json -c
```

# Bad Cluster Allocation
The _badcluster_ subcommand provides methods to read, write and clean bad clusters, where data can be hidden into.
Available for these filesystem types:
* FAT
* NTFS

If a sector or a cluster is damaged read and write operations lead to damaged data. To prevent this, these bad sectors or clusters are marked by the filesystem. The filesystem also saves a reference to the bad sectors or clusters an no longer uses them. To hide data using this technique, you have to mark free and undamaged clusters as bad clusters. 

In NTFS filesystems the damaged are saved using the MFT attribute _$BadClus_. The areas mentioned here will be ignored by the filesystem. FAT filesystems save references to broken clusters in the _file allocation table_.

__Capacity__: __High__ - This technique uses entire clusters and is therefore only limited by _count_of_clusters_.

__Detectability__: __Medium__ - The flag is deprecated and fsck.fat will detect clusters marked as _bad_.  

__Stability__: __High__ - Bad clusters will no longer be regarded by the filesystem, the hidden data is therefore unlikely to be overwritten.

```
# Allocate bad clusters and hide data in it
$ echo "TOP SECRET" | fishy -d testfs-fat12.dd badcluster -m metadata.json -w
# read hidden data from bad clusters
$ fishy -d testfs-fat12.dd badcluster -m metadata.json -r
TOP SECRET
# clean up bad clusters
$ fishy -d testfs-fat12.dd badcluster -m metadata.json -c
```

# Reserved GDT Blocks

The _reserved_gdt_blocks_ subcommand provides methods to read, write and clean the space reserved for the expansion of the GDT.
Available for these filesystem types:
* EXT4

The _Reserved GDT Blocks_ will only be used if the filesystem is expanded and additional _Group Descriptors_ are added. The _Reserved GDT Blocks_ are located behind the _Group Descriptor Table_ and its backup copies. The amount of reserved blocks can be seen at offset 0xCE. This hiding technique can hide up to _count_reserved_gdt_blocks * count_of_blockgroups_with_copies * block_size_ bytes. The amount of copies vary depending on the _sparse_super_ flag which saves the copies of the _Reserved GDT Blocks_ in all block groups with group numbers to the power of 3, 5 or 7.

In a 512 MB with a block size of 4096 bytes this technique can hide up to 64 * 2 * 4096 = 524288 bytes. This however would be very easy to detect during forensic analysis. For this reason, the primary reserved area and its first copies are being skipped and the data is only being hidden in the following _Reserved GDT Blocks_. This will also hide the data from the _fsck_ tool. 

First the reserved block IDs have to be calculated. This is being done by using the amount of blocks, amount of blocks per group and filesystem architecture as well as the amount of _Reserved GDT Blocks_ with consideration of the _sparse_super_ flag. This information is gathered from the Superblock. Following the calculation, the block groups can be used to hide data. 

__Capacity__: __High__ - reserved_gdt_blocks * block_groups * block size bytes can be hidden.

__Detectability__: __High__ - Several analysis tools and checking the hex editor can quickly reveal the hidden data.

__Stability__: __Medium__ - The hidden data is safe as long as the filesystem isn't expanded. If an expansion happens the hidden data will be overwritten.

```
# write int reserved GDT Blocks
$ echo "TOP SECRET" | fishy -d testfs-ext4.dd reserved_gdt_blocks -m metadata.json -w
# read hidden data from reserved GDT Blocks
$ fishy -d testfs-ext4.dd reserved_gdt_blocks -m metadata.json -r
TOP SECRET
# clean up reserved GDT Blocks
$ fishy -d testfs-ext4.dd reserved_gdt_blocks -m metadata.json -c
```

# Superblock Slack

The _superblock_slack_ subcommand provides methods to read, write and clean the slack of superblocks in an ext4 filesystem.
Available for these filesystem types:
* EXT4

Depending on the block size there can be a slack space after each copy of the superblock in every block group. If the block size in 1024 byte there will be no slack space as the superblock has a size of 1024 byte. The amount of copies of superblocks is dependent on the _sparse_super_ flag. If the flag is set there will be significantly less potential hiding space. 

The potential hiding space is usually multiple KB. Every copy of the superblock can hide _block_size - 1024 Bytes_ of data. The primary superblock is an exception - due to the bootsector also being present, only _block_size - 2048 Bytes_ is free. 

This hiding technique first gathers all block IDs of copies of the superblock with consideration to the _sparse_super_ flag. Afterwards, depending on the block size, the data is being hidden in the slack spaces. The hidden data benefits from characteristics of the superblock - it is virtually impossible for the data to be overwritten as there usually is no data written to the superblock slack. Though just like other _slack space_ related hiding techniques it is easily discoverable to forensic analysis.

__Capacity__: __Medium__ - _block size - 2048 + superblock copies * (block size - 1024)_ Bytes can be hidden.

__Detectability__: __High__ - Similar to the _GDT Reserved Blocks_ method, some forensic tools and manual analysis can find this hidden data easily.

__Stability__: __High__ - Data in superblock slack will not be overwritten

```
# write int Superblock Slack
$ echo "TOP SECRET" | fishy -d testfs-ext4.dd superblock_slack -m metadata.json -w
# read hidden data from Superblock Slack
$ fishy -d testfs-ext4.dd superblock_slack -m metadata.json -r
TOP SECRET
# clean up Superblock Slack
$ fishy -d testfs-ext4.dd superblock_slack -m metadata.json -c
```

# OSD2

The _osd2_ subcommand provides methods to read, write and clean the unused last two bytes of the inode field osd2.
Available for these filesystem types:
* EXT4

The osd2 hiding technique uses the last two bytes of the 12 byte _osd2 field_, which is located at _0x74_ in each inode.
This field only uses 10 bytes at max, depending on the tag being whether _linux2, hurd2_ or _masix2_. This results in
_count_of_inodes_ * 2 bytes hiding space, which is not much, but might be enough for small amounts of valuable data,
because it's not easy to find. ext4 introduced a lot of checksums for all kinds of metadata, which leads
to invalid inode checksums. In an ~235Mb image with 60.000 inodes this technique could hide 120.000 bytes.

To hide data, the method writes data directly to the two bytes in the _osd2 field_ in each inode, which address is taken
from the inode table, until there is either no inode or no data left. The method is currently limited to 4Mb.

__Capacity__: __Low__ - Every Inode can only hide 2 Bytes.

__Detectability__: __Low__/__High__ - Analysis tools like _fsck_ can recognize changed checksums so hidden data can be found. If the checksum is being calculated after the data is hidden, it highly unlikely to be found by _fsck_ or similar tools.

__Stability__: __High__ - The 2 bytes used to hide data are not used and will therefore not be overwritten.

```
# write int osd2 inode field
$ echo "TOP SECRET" | fishy -d testfs-ext4.dd osd2 -m metadata.json -w
# read hidden data from osd2 inode field
$ fishy -d testfs-ext4.dd osd2 -m metadata.json -r
TOP SECRET
# clean up osd2 inode field
$ fishy -d testfs-ext4.dd osd2 -m metadata.json -c
```

# obso_faddr

The _obso_faddr_ subcommand provides methods to read, write and clean the unused inode field obso_faddr.
Available for these filesystem types:
* EXT4

The _obso_faddr field_ in each inode at 0x70 is an obsolete fragment address field of 32bit length. This technique works
accordingly to the osd2 technique, but can hide twice the data. Taking the 235Mb example from above, this method
could hide 240.000 bytes. Besides that it has the same flaws and advantages.

__Capacity__: __Low__ - _count_of_inodes * 4_ bytes can be hidden

__Detectability__: __Low__/__High__ - Analysis tools like _fsck_ can recognize changed checksums so hidden data can be found. If the checksum is being calculated after the data is hidden, it highly unlikely to be found by _fsck_ or similar tools. 

__Stability__: __High__ - These inode fields are not being used and the data will therefore not be overwritten.

```
# write int obso_faddr inode field
$ echo "TOP SECRET" | fishy -d testfs-ext4.dd obso_faddr -m metadata.json -w
# read hidden data from obso_faddr inode field
$ fishy -d testfs-ext4.dd obso_faddr -m metadata.json -r
TOP SECRET
# clean up obso_faddr inode field
$ fishy -d testfs-ext4.dd obso_faddr -m metadata.json -c
```



# Additional Commands

In addition to creating a test image (to see how that's done [visit this page](https://github.com/dasec/fishy/wiki/Architecture#generating-test-images)) and the hiding techniques, there are two more commands to help you use this toolkit.

## FATtools

To get information about a FAT filesystem you can use the _fattools_ subcommand:
```
# Get some meta information about the FAT filesystem
$ fishy -d testfs-fat32.dd fattools -i
FAT Type: FAT32
Sector Size: 512
Sectors per Cluster: 8
Sectors per FAT: 3904
FAT Count: 2
Dataregion Start Byte: 4014080
Free Data Clusters (FS Info): 499075
Recently Allocated Data Cluster (FS Info): 8
Root Directory Cluster: 2
FAT Mirrored: False
Active FAT: 0
Sector of Bootsector Copy: 6
# List entries of the file allocation table
$ fishy -d testfs-fat12.dd fattools -f
0 last_cluster
1 last_cluster
2 free_cluster
3 last_cluster
4 5
5 6
6 7
7 last_cluster
[...]
# List files in a directory (use cluster_id from second column to list subdirectories)
$ fishy -d testfs-fat12.dd fattools -l 0
f 3 4 another
f 0 0 areallylongfilenamethatiwanttoreadcorrectly.txt
f 4 8001 long_file.txt
d 8 0 onedirectory
f 10 5 testfile.txt
```

## Metadata

Metadata files will be created while writing information into the filesystem. They are required to restore those information or to wipe them from filesystem. To display information, that are stored in those metadata files, you can use
the _metadata_ subcommand.

```
# Show metadata information from a metadata file
$ fishy metadata -m metadata.json
Version: 2
Module Identifier: fat-file-slack
Stored Files:
File_ID: 0
Filename: 0
Associated File Metadata:
{'clusters': [[3, 512, 11]]}
```

## Encryption and Checksumming

Currently, _fishy_ does not provide on the fly encryption and does not apply any data integrity methods to the hidden
data. Thus its left to the user, to add those extra functionality before hiding the data. The following listing gives two
examples, on how to use pipes to easily get these features.
To encrypt data with a password, one can use _gnupg_:

```
$ echo "TOP SECRET" | gpg2 --symmetric - | fishy -d testfs-fat12.dd badcluster -m metadata.json -w
```

To detect corruption of the hidden data, there exist many possibilities and tools. The following code listing gives an
easy example on how to use zip for this purpose.

```
$ echo "TOP SECRET" | gzip | fishy -d testfs-fat12.dd badcluster -m metadata.json -w
```

