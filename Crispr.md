## Introduction

Crispr is an application that merges Helix plot file chunks into Helices and Helix arrays. Crispr is a part of the Helix software suite that uses an innovative technique of condensing hashes before storing them to a hard drive. This allows for the storage of twice as many hashes as stored in conventional plot files. Hashes will be decompressed while mining using the computational power of a GPU.

## Prerequisites

Prior to running Crispr, users will have to create Helix chunks using the [Compressor](Compressor) plotter.

## Installation

Crispr is available for download at the dedicated Helix page of the [PoC-Consortium GitHub repository](https://github.com/PoC-Consortium/Helix/releases). The page currently offers 2 compiled versions of the application:

* [crispr-0.1.0-x86_64-pc-windows-msvc.zip](https://github.com/PoC-Consortium/Helix/releases/download/1.0/crispr-0.1.0-x86_64-pc-windows-msvc.zip) for Windows systems, and
* [crispr-0.1.0-x86_64-unknown-linux-gnu.tar.xz](https://github.com/PoC-Consortium/Helix/releases/download/1.0/crispr-0.1.0-x86_64-unknown-linux-gnu.tar.xz) for Linux systems.

The installation of Crispr is straightforward: unpack the archive and place the executable in the desired folder.

##### Note for Windows users: some antivirus software may report a false positive finding for the Crispr and automatically disable its' operation. In such cases, it is necessary to exclude the folder where Compressor is placed from virus scanning. To see the results of virus scan for Crispr, refer to the [VirusTotal website](https://www.virustotal.com/de/url/3c7df8239446c20f8a02a45645c834dc41aff21c4d6b9f62140bb325ddda488b/analysis/1558340442/).


## Hardware requirements

The Helix suite has hardware requirements that are considerably greater than those for pre-Helix PoC mining. This is the result of high RAM and GPU performance requirements, that are needed for the creation and condensed storing of Shabal hashes.

Exemplary Helix hardware setup:
* Storage:  8 x 10 TB HDDs 
* RAM:  32 GiB 
* GPU:  Nvidia 1050Ti 
* CPU: any 64-bit CPU, not older than 5 years 

This setup will result in 160 TB/144 TiB Helix effective plot size with scan time of ~60 seconds. 

To improve performance, additional staging drives can be used to store the chunks produced by the Compressor, which becomes the source drives for Crispr processing.

## Run Crispr

Crispr is a CLI application. To run it, users have to run the command line interface as administrators.
On Windows systems, the command prompt is run by clicking the Windows button in the task bar, typing "cmd" and clicking the "Command Prompt". To run the command prompt as an administrator, Windows users should right click the Command Prompt icon and select "Run as administrator".

![](https://i.imgur.com/52YUfnU.png)

## Configuration

To run Crispr in the CLI, users should navigate to the location where the executable file is stored and run the application by typing `crispr`.

![](https://i.imgur.com/FMV70Fj.png)

Once Crispr is running, a list of flags and options will be displayed to the user, which are used to configure the creation of Helix plot files and arrays from previously plotted chunks.

### Flags

None of the flags are mandatory for merging plot file chunks with Crispr.

Available flags are:

**-d, --ddio:** disables direct I/O if used. Direct IO usage bypasses the OS caching layer. Note that using direct I/O affects the RAM usage, in a way that enabling direct I/O (which is the default setting) will require more available RAM.

**-b, --buffers:** if set, it will allow for the override of default buffers to be used. The default value is 2.

**-q, --quiet:** runs Crispr in non-verbose mode (without showing non-critical messages in the CLI).

**-h, --help:** displays help information.

**-V, --version:** displays version information.

### Options

**-s, --source <source>:** defines the source directory where plot file chunks are looked up for merging.

**-t, --target <target>:** defines the target path(s) where output Helix plot files or Helix arrays will be stored after merging has been completed. It is possible to provide multiple paths, in case of which the Helix array will be stored on multiple drives, which results in optimized scanning time. The target path is a mandatory setting.

**-m, --mem <memcap>:** maximum amount of RAM memory to be used for merging. If the unit is not provided, the number will be interpreted as bytes. If the user provides the suffix, it will be interpreted as the unit: e.g. "-- mem 4GiB". if the parameter is omitted, the Cripsr will use all available RAM.

Supported suffixes are: B, KiB, MiB, GiB, TiB, PiB, EiB, KB, MB, GB, TB, PB, EB

Once the mandatory target path and desired flags and options have been provided, Crispr is run by passing the `crispr` command through the CLI followed by flags and options.

An exemplary Crispr command `crispr --ddio --target C:\helix` will run Crispr with disabled direct I/O, will look up Helix chunks in the working directory from which Crispr has been called from and store the resulting Helix into the 'helix' directory on C: drive.

Crispr will first read the contents of the source directory. In case the directory contains files of type(s) other than .pocc (Helix chunks), it will be indicated in the CLI, but will not stop the operation of Crispr.

![](https://i.imgur.com/kH0JJ1a.png)

Same as with Compressor, the estimated time that is needed to complete the merging of Helix chunks will be indicated in the CLI.

Once Crispr completes the merge of available chunk files, it will indicate that the operation has been completed.

![](https://i.imgur.com/QFRzub7.png)

Once the merging is done, source chunk files are no longer needed, as mining with Conqueror will be performed on Helices or Helix arrays.

An example of an Helix array, after processing chunks with Crispr - rotating optimization - is shown below.
Note that Helix files that share the same ID (e.g. 3) are shards of a Helix distributed over 8 hard drives. This type of optimized file distribution makes a Helix array. This example shows an array of 8 Helix files (File ID 0 through 7). 

**HDD 0: total 9,895,604,649,984 Byte**

| File ID | Shard Size | File Name |
| --- | --- | --- |
| 0 | 1239064510464 | 17274946210831421354_0_9216_0_8.pocc |
| 1 | 1236648591360 | 17274946210831421354_9216_9216_7_8.pocc |
| 2 | 1236648591360 | 17274946210831421354_18432_9216_6_8.pocc |
| 3 | 1236648591360 | 17274946210831421354_27648_9216_5_8.pocc |
| 4 | 1236648591360 | 17274946210831421354_36864_9216_4_8.pocc |
| 5 | 1236648591360 | 17274946210831421354_46080_9216_3_8.pocc |
| 6 | 1236648591360 | 17274946210831421354_55296_9216_2_8.pocc |
| 7 | 1236648591360 | 17274946210831421354_64512_9216_1_8.pocc |

**HDD 1: total 9,895,604,649,984 Byte**

| File ID | Shard Size | File Name |
| --- | --- | --- |
| 0 | 1236648591360 | 17274946210831421354_0_9216_1_8.pocc |
| 1 | 1239064510464 | 17274946210831421354_9216_9216_0_8.pocc |
| 2 | 1236648591360 | 17274946210831421354_18432_9216_7_8.pocc |
| 3 | 1236648591360 | 17274946210831421354_27648_9216_6_8.pocc |
| 4 | 1236648591360 | 17274946210831421354_36864_9216_5_8.pocc |
| 5 | 1236648591360 | 17274946210831421354_46080_9216_4_8.pocc |
| 6 | 1236648591360 | 17274946210831421354_55296_9216_3_8.pocc |
| 7 | 1236648591360 | 17274946210831421354_64512_9216_2_8.pocc |

**HDD 2: total 9,895,604,649,984 Byte**

| File ID | Shard Size | File Name |
| --- | --- | --- |
| 0 | 1236648591360 | 17274946210831421354_0_9216_2_8.pocc |
| 1 | 1236648591360 | 17274946210831421354_9216_9216_1_8.pocc |
| 2 | 1239064510464 | 17274946210831421354_18432_9216_0_8.pocc |
| 3 | 1236648591360 | 17274946210831421354_27648_9216_7_8.pocc |
| 4 | 1236648591360 | 17274946210831421354_36864_9216_6_8.pocc |
| 5 | 1236648591360 | 17274946210831421354_46080_9216_5_8.pocc |
| 6 | 1236648591360 | 17274946210831421354_55296_9216_4_8.pocc |
| 7 | 1236648591360 | 17274946210831421354_64512_9216_3_8.pocc |

**HDD 3: total 9,895,604,649,984 Byte**

| File ID | Shard Size | File Name |
| --- | --- | --- |
| 0 | 1236648591360 | 17274946210831421354_0_9216_3_8.pocc |
| 1 | 1236648591360 | 17274946210831421354_9216_9216_2_8.pocc |
| 2 | 1236648591360 | 17274946210831421354_18432_9216_1_8.pocc |
| 3 | 1239064510464 | 17274946210831421354_27648_9216_0_8.pocc |
| 4 | 1236648591360 | 17274946210831421354_36864_9216_7_8.pocc |
| 5 | 1236648591360 | 17274946210831421354_46080_9216_6_8.pocc |
| 6 | 1236648591360 | 17274946210831421354_55296_9216_5_8.pocc |
| 7 | 1236648591360 | 17274946210831421354_64512_9216_4_8.pocc |

**HDD 4: total 9,895,604,649,984 Byte**

| File ID | Shard Size | File Name |
| --- | --- | --- |
| 0 | 1236648591360 | 17274946210831421354_0_9216_4_8.pocc |
| 1 | 1236648591360 | 17274946210831421354_9216_9216_3_8.pocc |
| 2 | 1236648591360 | 17274946210831421354_18432_9216_2_8.pocc |
| 3 | 1236648591360 | 17274946210831421354_27648_9216_1_8.pocc |
| 4 | 1239064510464 | 17274946210831421354_36864_9216_0_8.pocc |
| 5 | 1236648591360 | 17274946210831421354_46080_9216_7_8.pocc |
| 6 | 1236648591360 | 17274946210831421354_55296_9216_6_8.pocc |
| 7 | 1236648591360 | 17274946210831421354_64512_9216_5_8.pocc |

**HDD 5: total 9,895,604,649,984 Byte**

| File ID | Shard Size | File Name |
| --- | --- | --- |
| 0 | 1236648591360 | 17274946210831421354_0_9216_5_8.pocc |
| 1 | 1236648591360 | 17274946210831421354_9216_9216_4_8.pocc |
| 2 | 1236648591360 | 17274946210831421354_18432_9216_3_8.pocc |
| 3 | 1236648591360 | 17274946210831421354_27648_9216_2_8.pocc |
| 4 | 1236648591360 | 17274946210831421354_36864_9216_1_8.pocc |
| 5 | 1239064510464 | 17274946210831421354_46080_9216_0_8.pocc |
| 6 | 1236648591360 | 17274946210831421354_55296_9216_7_8.pocc |
| 7 | 1236648591360 | 17274946210831421354_64512_9216_6_8.pocc |

**HDD 6: total 9,895,604,649,984 Byte**

| File ID | Shard Size | File Name |
| --- | --- | --- |
| 0 | 1236648591360 | 17274946210831421354_0_9216_6_8.pocc |
| 1 | 1236648591360 | 17274946210831421354_9216_9216_5_8.pocc |
| 2 | 1236648591360 | 17274946210831421354_18432_9216_4_8.pocc |
| 3 | 1236648591360 | 17274946210831421354_27648_9216_3_8.pocc |
| 4 | 1236648591360 | 17274946210831421354_36864_9216_2_8.pocc |
| 5 | 1236648591360 | 17274946210831421354_46080_9216_1_8.pocc |
| 6 | 1239064510464 | 17274946210831421354_55296_9216_0_8.pocc |
| 7 | 1236648591360 | 17274946210831421354_64512_9216_7_8.pocc |

**HDD 7: total 9,895,604,649,984 Byte**

| File ID | Shard Size | File Name |
| --- | --- | --- |
| 0 | 1236648591360 | 17274946210831421354_0_9216_7_8.pocc |
| 1 | 1236648591360 | 17274946210831421354_9216_9216_6_8.pocc |
| 2 | 1236648591360 | 17274946210831421354_18432_9216_5_8.pocc |
| 3 | 1236648591360 | 17274946210831421354_27648_9216_4_8.pocc |
| 4 | 1236648591360 | 17274946210831421354_36864_9216_3_8.pocc |
| 5 | 1236648591360 | 17274946210831421354_46080_9216_2_8.pocc |
| 6 | 1236648591360 | 17274946210831421354_55296_9216_1_8.pocc |
| 7 | 1239064510464 | 17274946210831421354_64512_9216_0_8.pocc |