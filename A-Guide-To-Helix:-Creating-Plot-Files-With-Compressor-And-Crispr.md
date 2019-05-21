![Helix](https://i.imgur.com/mVlJzK4.png)

Helix is a suite of four applications designed to create and mine Helix plot files.
The four applications that make up the suite are:

**Compressor** - a plotter that creates Helix plot file chunks (warps)

**Crispr** - an application that combines Helix warps into Helix plot files and Helix arrays

**Conqueror** - the miner that scans Helix plot files and delivers findings to the Enigma server

**Enigma** - a server that decodes Conqueror findings and delivers the deadline to the pool or returns it to the miner for further processing, depending on the purchased licence.

# Compressor

## Introduction

The Compressor is the application that creates Helix plot file chunks. It uses an innovative technique of condensing hashes before storing them to a hard drive, which allows for the storage of twice as many hashes as is stored in a conventional plot file. 

## Prerequisites

Prior to running the Compressor, users will have to create a Burst account, the numeric ID of which is a mandatory parameter for Compressor operation. It is also the unique identifier of the plot file and the account the mining revenue is awarded to.

## Installation

Engraver is available for download at the dedicated Helix page of the [PoC-Consortium GitHub repository](https://github.com/PoC-Consortium/Helix/releases). The page currently offers 2 compiled versions of the application:

* [compressor-0.1.0-x86_64-pc-windows-msvc.zip](https://github.com/PoC-Consortium/Helix/releases/download/1.0/compressor-0.1.0-x86_64-pc-windows-msvc.zip) for Windows systems, and
* [compressor-0.1.0-x86_64-unknown-linux-gnu.tar.xz](compressor-0.1.0-x86_64-unknown-linux-gnu.tar.xz) for Linux systems.

The installation of the Compressor is straightforward: unpack the archive and place the executable in the desired folder.

##### Note for Windows users: some antivirus software may report a false positive finding for the Compressor and automatically disable its' operation. In such cases, it is necessary to exclude the folder where Compressor is placed from virus scanning. To see the results of virus scan for Compressor, refer to the [VirusTotal website](https://www.virustotal.com/de/url/af9eea64a235a636688cf686ddd7831f2d4f2b225a159ed10004f7fa3ee72791/analysis/1558340555/).


## Hardware requirements

The Helix suite has hardware requirements that are considerably greater than those for pre-Helix PoC mining. This is the result of high RAM and GPU performance requirements, that are needed for the creation and condensed storing of Shabal hashes.

Exemplary Helix hardware setup:
* Storage:  8 x 10 TB HDDs 
* RAM:  32 GiB 
* GPU:  Nvidia 1050Ti 
* CPU: any 64-bit CPU, not older than 5 years 

This setup will result in 160 TB/144 TiB Helix effective plot size with scan time of ~60 seconds. 

## Configure the Compressor

The Compressor is a CLI application. To run it, users have to run the command line interface as administrators.


# Crispr



### 1. Introduction
The Engraver is the reference Burstcoin (or Burst) cross-platform plotting software, endorsed by the [PoC Consortium](https://www.burst-coin.org/contributors), created to further improve and optimize Burst plot file creation.

Distinctive features of the Engraver are:

* PoC2 CPU&GPU plotting
* SIMD support: SSE2, AVX, AVX2, AVX512F
* Direct & Async I/O
* Resume plotting
* Graphical user interface

This document accommodates Engraver version 2.2.0, which is released under the [MIT license](https://opensource.org/licenses/MIT).

### 2. Requirements
Engraver can run and has been tested on 32 and 64-bit operating systems: Windows, Linux, Unix and MacOS.

### 3. Prerequisites
In order to create plot files for mining Burst, users have to have an active Burst account and designated storage space.  As it is outside the scope of this document to provide further details on necessary steps that precede the creation of plot files, users are advised to familiarize themselves with the concept of creating plot files [using the information in the Burst Wiki](https://burstwiki.org/wiki/Technical_information_to_create_plot_files).

### 4. Installation
Engraver is available for download at the dedicated Engraver page of the [PoC-Consortium GitHub repository](https://github.com/PoC-Consortium/engraver/releases). The page currently offers 4 compiled versions of the application:

* engraver-2.2.0-x86_64-pc-windows-msvc.zip - for Windows systems (command-line interface)
* engraver-2.2.0-x86_64-unknown-linux-gnu.zip - for Linux systems (command-line interface)
* engraver-2.2.0-x86_64-apple-darwin.zip - for MacOS systems (command-line interface)
* engraver-2.2.0-x86_64-pc-windows-msvc-gui.zip - for Windows systems - graphical user interface

The application source code is also available for download and can be used after it has been compiled, which is described in chapter 7 of this user guide.

Engraver is a command-line executable and is available with graphical user interface on Windows systems.

### 5. Command line interface instructions
After the downloaded archive has been unpacked or the application locally compiled, users should run the command prompt.
On Windows systems, the command prompt is run by clicking the Windows button in the task bar, typing "cmd" and clicking the "Command Prompt". When plotting ***NTFS*** drives, it is recommended to start the command prompt as administrator by right-clicking and selecting "Run as administrator" instead of just clicking the icon. 
Administrative privileges are required to quickly allocate disk space on NTFS drives. Without administrator privileges, the disk space for the plot file will be initialized with zeros, a process that might take several hours.

![](https://i.imgur.com/52YUfnU.png)

To run Engraver, once the command prompt is running, users should navigate to the folder where the executable file is located (e.g. type "cd c:\engraver", if engraver is located in c:\engraver), type "engraver" and hit "Enter".
The user will be shown application information and basic help, flags and options:

![](https://i.imgur.com/7rZ9ofd.png)


### 6. Plotting options and flags

The usage of Engraver doesn't require a separate configuration step - all options and flags are provided as single-line commands. Options and flags start with "--" if the long version is used or with "-" if the shortcut is used. 

**Options (-shortcut, --long version)**

-i, --id: Numeric account ID that will be used to create the plot file _(mandatory)_

-s, --sn: Starting nonce i.e. the lowest nonce number that will be used to create the plot file _(mandatory)_

In order to start plotting, users have to provide minimum the numeric account ID - which identifies the miner once the mining is started, the starting nonce and the number of nonces to be plotted. The plot file name will show this information as well, format is: `numeric account ID_starting nonce_number of nonces`.

Users should be aware that overlapping plots reduce the effective size of the plot, so they should provide these parameters with care. 

A strategy to work out start nonce numbers and number of nonces for plotting could be:

For the first plot file(0): 
- start nonce(0) = 0 
- number of nonces(0) = disk space to be used for plot file(0) in MiB times 4

For the next plot file (i)
- start nonce(i) = start nonce(i-1) + number of nonces(i-1)
- number of nonces(i) = disk space to be used for file(i) in 4 x MiB times 4

Example: to create the first two 10Gib plot files:
The first file:
- start nonce(0) = 0 
- number of nonces(0) = 40960 (10GiB = 10240 MiB = 40960 nonces)

Resulting file name: numeric ID_0_40960

The second file:
- start nonce(1) = 0 + 40960 = 40960
- number of nonces(1) = 40960 (10GiB = 10240 MiB = 40960 nonces)

Resulting file name : numeric ID_40960_40960

-n, --n: the number of nonces to be plotted _(mandatory)_

If this option is set to zero, the plot file will have as many nonces as can fit onto the drive.

-p, --path: defines the path to the destination folder where the plot file will be stored _(optional)_

If the path is omitted, the plot file will be created in the working directory from where Engraver has been called.

-m, --mem: maximum amount of RAM memory to be use for plotting. If the unit is not provided, the number will be interpreted as bytes. If the user provides the suffix, it will be interpreted as the unit: e.g. "-- mem 4GiB"

Supported suffixes are: B, KiB, MiB, GiB, TiB, PiB, EiB, KB, MB, GB, TB, PB, EB

If the option is omitted, Engraver will use all available memory.

-c, --cpu: maximum number of CPU threads to use for plotting (default: all) _(optional)_

-g, --gpu (0:0:0): GPU(s) to be used for plotting (default: none) _(optional)_
GPU settings are provided in the following format: `-g 0:0:0` where the first parameter represents platform ID, the second the device ID and the third represents the number of cores to use for plotting. In case the third GPU parameter is set to 0, all cores will be used. The Engraver allows for more than one GPUs to be configured for usage. To add the second GPU, provide an another `-g 0:1:0` setting with proprietary parameters.
Using GPUs for plotting increases the memory requirements. In case the maximum memory to use parameter hasn't been set, Engraver will use all available RAM for plotting. In case the available RAM memory is insufficient, the Engraver will display a notice.

**Flags**

None of the flags are mandatory for creating plot files with the Engraver.

Available flags are:

-d, --ddio: diables direct I/O if used. Direct IO usage bypasses the OS caching layer.

-a, --daio: disables asynchronous writing (single buffer mode). In asynchronous write mode, the buffer is halved - half of it is used for writing, the other half for generating Shabal256 hashes at the same time. In single buffer mode, the full buffer is used for hashing, and then flushed to disk, without parallelization.

-l, --prio: if used, Engraver will run as a low priority process (useful if e.g. the miner runs while plotting).

-q, --quiet: runs Engraver in non-verbose mode (without messages).

-b, --bench: runs Engraver in xPU benchmark mode. No plot files are created in benchmark mode, it is used to test the performance of the configuration.

-o, --opencl: displays available OpenCL platforms and devices.

-z, --zcb: enables [zero copy](https://en.wikipedia.org/wiki/Zero-copy) buffers for shared memory (integrated) GPUs

-h, --help: displays help information.

-V, --version: displays version information.

### 7. Plotting

To start plotting, users will type "engraver" with desired flags and options in the following format:

**engraver [FLAGS] [OPTIONS] --id <numeric account id> --sn <starting nonce number> --n <nonces>**

Example:  `engraver --quiet --path C:\plot --cpu 4 --id 15658436266575756999 --sn 0 --n 666` will:

- start the Engraver in non-verbose  mode (flag --quiet)

- store the resulting plot file into folder 'plot' on C drive

- use 4 CPU threads for plotting

- use numeric account ID 15658436266575756999 for plotting

- starting nonce will be 0

- number of nonces will be 666

The result plot file: 15658436266575756999_0_666

After typing in the command as shown above, the plotter will start plotting. Depending on options and flags, the view will be different:

![](https://i.imgur.com/Bhi5Rnt.png)
Plotting without the 'quiet' flag.

![](https://i.imgur.com/j7Cv3Mg.png)
The part of the screenshot marked with red shows the screen output of Engraver when the 'quiet' flag is used. The part of the screenshot marked with green shows the screen output when the 'quiet' flag is not used.

### 8. Compiling

Users who prefer to compile the application from its source code, can do so by downloading the source code from the PoCC Engraver release page. In order to compile the code, the latest stable version of Rust is required.To download and install Rust, visit the [Rust Programming Language page](https://www.rust-lang.org/en-US/) and follow instructions provided on it. After setting up the environment, proceed by executing the following commands in Rust:

`# build debug and run directly`
`cargo run`

`# build debug (unoptimized)`
`cargo build`

`# build release (optimized)`
`cargo build --release`

`# test`
`cargo test`


Binaries are in target/debug or target/release depending on optimization.

### 9. Instructions for graphical user interface (Windows only) - TO BE UPDATED

Once the appropriate version of the Engraver is downloaded and the archive unpacked, the destination folder will contain two files: the Engraver executable and the Engraver graphical user interface (EngraverGui). The graphical user interface is started by double-clicking the EngraverGui executable.

![](https://i.imgur.com/kYuO1O7.png)

### Basic settings

Basic settings include the minimum of setting and information that has to be provided in order to start plotting.

* Numeric ID: the numeric account ID that will be used for creating the plot file,
* Output Folder: the folder on the system where the resulting file will be stored. Use the "Browse" button to navigate to the desired location,
* Drive Info: refers to the information of the destination drive. The drive information is populated after the user has selected the output folder,

![](https://i.imgur.com/l2PeASt.png)

The drive info includes the free space on the destination drive, maximum number of nonces that can be stored onto the available space and the logical sector size.

* Start Nonce: defines the start nonce number to plot. In case there are already plot files stored on the destination drive, it is recommended to use the "auto from last file" button, which will determine the correct nonce number to start plotting with in a way that will prevent overlapping of plot files
* Size to plot:
a) Maximum: if this option is selected, the plot file will be created to fill up the entire available space on the destination drive
b) Value: if the users selects this option, they can input the desired plot file size in nonces, MiB, TiB or GiB. 
Depending on the unit chosen, the Engraver will display the corresponding value in nonces or units of storage size.

![](https://i.imgur.com/J51kx3h.png)

![](https://i.imgur.com/H0AgUTg.png)

Note that Engraver performs rounding of plot file size depending on the size of the logical sector. This is done in order to enable the fast direct i/o feature.

![](https://i.imgur.com/07mgEik.png)

### Advanced settings

The advanced settings tab includes the following options:

![](https://i.imgur.com/Bd6Hxca.png)

The devices table shows all devices available on the system - CPUs and GPUs. To use a device, the user should check the box in front of the device name. The XPU table shows the number of cores of each detected device. The thread limit is by default set to 0 for all devices. The 0 setting implies all available cores will be used. In case the user wishes to use a smaller number of threads for any of the devices, the number of threads to be used is entered into the "Thread limit" column of the table.

* RAM: this setting allows to configure the maximum of system RAM memory that will be used for plotting. To limit the RAM used for plotting, check the "Memory limit" to enable the entry of the desired amount of RAM memory to be used for plotting. If the setting is left unchecked or set to 0, all available RAM will be used.

* I/O: 
a) Direct I/O usage bypasses the OS caching layer. The default setting is checked. If this option is unchecked, the plotting process will be considerably slower.

b) Async I/O if checked disables asynchronous writing (single buffer mode). In asynchronous write mode, which is the default setting, the buffer is halved - half of it is used for writing, the other half for generating Shabal256 hashes at the same time. In single buffer mode, the full buffer is used for hashing, and then flushed to disk, without parallelization.

**Options**
* Low priority: if checked, the plotting process will be executed with low priority.
* Benchmark mode: if checked, allows the Engraver to run in benchmark mode i.e. without producing any plots, just to test the configuration.
* GPU Zero Copy Buffering: if checked, enables [zero copy](https://en.wikipedia.org/wiki/Zero-copy) buffers for shared memory (integrated) GPUs.


After all desired parameters have been set, the "Start Plotting" button with initiate the plot file creation. 

![](https://i.imgur.com/bVdcoPd.png)

The plotting can be stopped, by clicking the "Stop Plotting" button. After the confirmation, the plotting will stop.

### Resume plotting

Engraver supports plotting resumption. To resume the plotting of a file, users will go to the "File" menu and select the "Resume file" option, navigate to the incomplete plot file, select it and resume plotting by clicking the "Start Plotting" button.