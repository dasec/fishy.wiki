Welcome to the Wiki for _fishy_: A framework for filesystem based data hiding techniques!

This page will give you an introduction to _fishy_.

If you are looking for a more in-depth presentation on the architecture of the system, [look here](https://github.com/dasec/fishy/wiki/Architecture).

To get a more detailed look at the currently implemented Hiding Techniques, [visit this site](https://github.com/dasec/fishy/wiki/Hiding-Techniques).

This Wiki is based on the documentation found within the repository and the paper "_Adrian V. Kailus, Christian Hecht, Thomas Göbel und Lorenz Liebler, „fishy – Ein Framework zur Umsetzung von Verstecktechniken in Dateisystemen“, in D-A-CH Security, Gelsenkirchen (Germany), September 2018._".


# Table of contents

1. [What is _fishy_?](https://github.com/dasec/fishy/wiki/Home#what-is-fishy)
2. [Requirements](https://github.com/dasec/fishy/wiki/Home#requirements)
3. [Installation](https://github.com/dasec/fishy/wiki/Home#installation)
4. [Filesystems and Hiding Techniques](https://github.com/dasec/fishy/wiki/Home#filesystems-and-hiding-techniques)


# What is _fishy_?
_fishy_ is an anti-forensics toolkit for filesystem based hiding techniques. These hiding techniques usually exploit existing structures on the filesystem layer to hide data from conventional access methods. _fishy_ is intended to introduce people to the concept of established anti-forensics methods associated with data hiding.

Furthermore, this framework is supposed to be easy to use and easy to expand with a consistent interface and extensive documentation. Due to its modular structure, adding compatibility with more filesystems or new hiding techniques can be easily done. For a more detailed introduction to _fishy_'s architecture, visit [this Wiki page dedicated to the architecture](https://github.com/dasec/fishy/wiki/Architecture).

_fishy_ was initiated by the da/sec research group and developed in cooperation with several bachelor students of the Hochschule Darmstadt (h_da), University of Applied Sciences.

Student members: Adrian Kailus, Christian Hecht, Matthias Greune, Deniz Celik, Tim Christen, Dustin Kern, Yannick Mau, Patrick Naili and Jan Türr.

da/sec members: Thomas Göbel, Sebastian Gärtner and Lorenz Liebler.

## Limitations
_fishy_ is currently only tested to run under Linux. Other operating systems may provide different functions to access low level devices. 

Currently, _fishy_ can hide multiple files on a filesystem, but is not capable of managing them. Therefore the user has to avoid overwriting data.

There is currently no automatic encryption when hiding data. If the data is supposed to be encrypted, it has to be done manually and prior to using the hiding technique.

## References

* [1] Adrian V. Kailus, Christian Hecht, Thomas Göbel und Lorenz Liebler, „fishy – Ein Framework zur Umsetzung von Verstecktechniken in Dateisystemen“, in D-A-CH Security, Gelsenkirchen (Germany), September 2018.

* [2] Thomas Göbel and Harald Baier, „fishy – A Framework for Implementing Filesystem-based Data Hiding Techniques“, in Proceedings of the 10th EAI International Conference on Digital Forensics & Cyber Crime (ICDF2C), New Orleans (United States), September 2018.

* [3] Thomas Göbel, Jan Türr and Harald Baier, „Revisiting Data Hiding Techniques for Apple File System“, in Proceedings of the 12th International Workshop on Digital Forensics (WSDF) to be held in conjunction with the 14th International Conference on Availability (ARES), Reliability and Security, Canterbury (UK), August 2019.

## Attribution
Any publications using the code must cite and reference the conference paper [1] and [2].



# Requirements
## Building _fishy_
To build the framework you will need 
1. Python 3.5 or higher 
2. argparse - parsing arguments from the command line
3. construct - parsing FAT filesystem - as of right now, use a construct version < 2.9 (2.8.2 was tested and is working)
4. pytsk3 - parsing NTFS filesystem 
5. simple-crypt - encryption of meta-data
6. numpy - Calculating APFS checksums

## Testing
For testing purposes you will need to also install
1. pytest - unit testing framework
2. mount & dd unix tools - needed to generate test images

## Documentation
In case you are interested in reading the full documentation on which this Wiki is based you will also need
1. sphinx and spinx-argparse - to generate the document in a suitable format
2. graphviz - to generate the graphs that are used in the documentation


# Installation
## Testing and Installing the program
* If you want to run unit tests before installing: 
```bash

sudo python setup.py test 
```

* Installing the program:
```bash

sudo python setup.py install 
```

* Generating the documentation:
```bash
pip install sphinx sphinx-argparse
python setup.py doc
```
* Generate documentation as pdf:
```bash
cd doc
make latexpdf 
```
* The following TeX-dependencies are needed:
```bash
sudo apt-get install latexmk
sudo apt-get install texlive-formats-extra
```

# Filesystems and Hiding Techniques
As of February 2019 _fishy_ supports four filesystems: FAT, NTFS, ext4 and APFS. Each one has a set of hiding techniques that are already implemented.

In the following tables, "&#10003;" means the respective hiding technique has already been implemented, "&#10007;" means the hiding techniques have been researched and are considered in progress, and "-" means that the hiding technique is not compatible with the corresponding filesystem.

## Implemented Hiding Techniques
|Command|FAT|NTFS|EXT4|APFS|Description|
|-------|---|----|----|----|-----------|
|fileslack|&#10003;|&#10003;|&#10003;|&#10007;|Uses file slack to hide data|
|mftslack|-|&#10003;|-|-|Uses MFT Entry Slack|
|addcluster|&#10003;|&#10003;|&#10007;|&#10007;|Allocate additional cluster to data|
|badcluster|&#10003;|&#10003;|&#10007;|-|Bad Cluster allocation|
|reserved_gdt_blocks|-|-|&#10003;|-|Exploit reserved GDT block|
|superblock_slack|-|-|&#10003;|&#10003;|Exploit Superblock slack|
|osd2|-|-|&#10003;|-|Use of osd2 Bytes in Inodes|
|obso_faddr|-|-|&#10003;|-|Use of Inode field obso_faddr|
|nanoseconds|-|&#10007;|&#10003;|&#10003;|Use of Nanosecond Timestamp part|
|inode_padding|-|-|-|&#10003;|Use of Padding in Inodes|
|write_gen_counter|-|-|-|&#10003;|Use of write counter in Inodes|
|ext_field_padding|-|-|-|&#10003;|Use of dynamically created Extended Fields|

## Researched Hiding Techniques
In addition to the ones already implemented, multiple other hiding techniques have been researched and are planned to be implemented, i.e., the development is currently in progress.

|Command|FAT|NTFS|EXT4|APFS|Description|
|-------|---|----|----|----|-----------|
|ads|-|&#10007;|-|-|Use of Alternate Data Streams|
|superblock_reserved|-|-|&#10007;|-|Use of reserved space in Superblocks|
|superblock_backups|-|-|&#10007;|-|Exploitation of Superblock Backups|
|bootsector|&#10007;|&#10007;|&#10007;|-|Exploitation of Partition Bootsector|
|null_dir_entries|-|-|&#10007;|-|Exploitation of Directory Entries|
|gdt_slack|-|-|&#10007;|-|Exploitation of GDT Slack Space|
|groupdescr_reserved|-|-|&#10007;|-|Use of reserved space in Group Descriptor|
|gdt_backups|-|-|&#10007;|-|Exploitation of GDT Backup Copies|
|blockbitmap_slack|-|-|&#10007;|-|Exploitation of Block Bitmap Slack|
|inodebitmap_slack|-|-|&#10007;|-|Exploitation of Inode Bitmap Slack|
|inode_slack|-|-|&#10007;|-|Exploitation of Inode Record Slack|
|inode_reserved|-|-|&#10007;|-|Use of reserved space in Inode Struct|
|uninit_datastructure|-|-|&#10007;|-|Exploitation of Data Structures in Uninitialized Block Groups|
|vol_list|-|-|-|&#10007;|Exploitation of list of Volume Superblock IDs found in Container Superblocks|
|superblock_test|-|-|-|&#10007;|Use of fields in debugging/testing fields found in Container Superblocks|
|unmount_logs|-|-|-|&#10007;|Use of Modification logs in Volume Superblocks|




Additionally, there are two more commands related to the hiding techniques:
* fattools: Provides information about a FAT system
* metadata: Provides information about data stored in a metadata file

For further information on the hiding techniques, visit the [dedicated section](https://github.com/dasec/fishy/wiki/Hiding-Techniques).










