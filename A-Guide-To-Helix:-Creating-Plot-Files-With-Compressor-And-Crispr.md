![Helix](https://i.imgur.com/mVlJzK4.png)

Helix is a suite of four applications designed to create and mine Helix plot files.
The four applications that make up the suite are:

**Compressor** - a plotter that creates Helix plot file chunks (warps)

**Crispr** - an application that combines Helix warps into Helix plot files and Helix arrays

**Conqueror** - the miner that scans Helix plot files and delivers findings to the Enigma server

**Enigma** - a server that decodes Conqueror findings and delivers the deadline to the pool or returns it to the miner for further processing, depending on the purchased licence.

# The Helix Process

The process of creation Helix plot files consists of two stages: creating plot file chunks and merging the chunks into Helix files or arrays.

![](https://i.imgur.com/5WLMOrx.png)

A **chunk** is a small plot file, the size of which is given in **warps**. 
One warp contains 8192 nonces of Shabal hashes, which take up 1 GiB space on hard disk. Each chunk created with the Compressor will be of N warp size.
Once the Compressor creates all configured chunks, Crispr is used to combine the chunks into Helix plot files or Helix arrays, which can be mined using the Conqueror and Enigma. 

##### Note that even chunks can be mined, but the process of scanning and reading chunks before they're merged into Helices is extremely slow and inefficient.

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

To improve performance, an additional staging drive can be used to store the chunks produced by the Compressor, which becomes the source drive for Crispr processing.

## Run the Compressor

The Compressor is a CLI application. To run it, users have to run the command line interface as administrators.
On Windows systems, the command prompt is run by clicking the Windows button in the task bar, typing "cmd" and clicking the "Command Prompt". To run the command prompt as an administrator, Windows users should right click the Command Prompt icon and select "Run as administrator".

![](https://i.imgur.com/52YUfnU.png)

## Configuration

To run the Compressor in the CLI, users should navigate to the location where the executable file is stored and run the application by typing `compressor`.

![Compressor main window](https://i.imgur.com/dYq43RE.png)

Once the Compressor is running, a list of flags and options will be displayed to the user, which are used to configure the creation of Helix chunks.

### Flags

None of the flags are mandatory for creating plot file chunks with the Compressor.

Available flags are:

**-d, --ddio:** diables direct I/O if used. Direct IO usage bypasses the OS caching layer. Note that using direct I/O affects the RAM usage, in a way that enabling direct I/O (which is the default setting) will require more available RAM.

**-a, --daio**: disables asynchronous writing (single buffer mode). In asynchronous write mode, the buffer is halved - half of it is used for writing, the other half for generating Shabal hashes at the same time. In single buffer mode, the full buffer is used for hashing, and then flushed to disk, without parallelization.

**-l, --prio:** if used, Compressor will run as a low priority process (useful if an another application is running at the same time as Compressor).

**-e, --escalate:** setting this flag will enable the Compressor to use all RAM memory available on the system.

**-q, --quiet:** runs Compressor in non-verbose mode (without showing messages in the CLI).

**-b, --bench:** runs Compressor in xPU benchmark mode. No plot files are created in benchmark mode, it is used to test the performance of the configuration.

**-o, --opencl:** displays available OpenCL platforms and devices.

**-z, --zcb:** enables [zero copy](https://en.wikipedia.org/wiki/Zero-copy) buffers for shared memory (integrated) GPUs

**-h, --help:** displays help information.

**-V, --version:** displays version information.

### Options

**-i, --id <numeric_ID>:** numeric account ID that will be used to create the plot file _(mandatory)_

**-s, --sw <start_warp>:** starting warp i.e. the lowest warp number that will be used to create the plot file chunk _(mandatory)_

In order to start plotting, users have to provide minimum the numeric account ID - which identifies the miner once the mining is started and the starting warp. The plot file name will show this information as well, format is: `numeric account ID_starting warps_number of warps_shard_total shards`.

Users should be aware that overlapping plots reduce the effective size of the plot, so they should provide plotting parameters with care. 

**-w, --warps <warps>:** the number of warps to be plotted. 

If this option is omitted, Compressor will plot as many warps as can fit onto the free space of the hard drive.

**-x, --chunk <chunk>:** defines the size of the chunk in warps. 

If this option is omitted, one chunk of maximum size will be created.

**-p, --path <path>:** defines the path to the destination folder where the plot file will be stored. Multi-path plotting is supported by adding more than one destination paths, by means of repeating the `--path` parameter for each desired path.

If the path is omitted, the plot file will be created in the working directory from where Compressor has been called.

**-m, --mem <memory>:** maximum amount of RAM memory to be used for plotting. If the unit is not provided, the number will be interpreted as bytes. If the user provides the suffix, it will be interpreted as the unit: e.g. "-- mem 4GiB"

Supported suffixes are: B, KiB, MiB, GiB, TiB, PiB, EiB, KB, MB, GB, TB, PB, EB

If the option is omitted, Compressor will use all available memory.

**-c, --cpu <threads>:** maximum number of CPU threads to use for plotting (default: all)

**-g, --gpu <platform_id:device_id:cores>:** GPU(s) to be used for plotting (default: none) 

**-t, --tune <wks-override>:** overrides the gpu workgroup size setting

GPU settings are provided in the following format: `-g 0:0:0` where the first parameter represents platform ID, the second the device ID and the third represents the number of cores to use for plotting. In case the third GPU parameter is set to 0, all cores will be used. The Compressor allows for more than one GPUs to be configured for usage. To add the second GPU, provide an another `-g 0:1:0` setting with proprietary parameters.
Using GPUs for plotting increases the memory requirements. In case the maximum memory to use parameter hasn't been set, Compressor will use all available RAM for plotting. In case the available RAM memory is insufficient, the Compressor will display a notice.

## Plotting

Once all parameters are considered, to start plotting, the user will type the command `compressor` followed by all required parameters (numeric account ID and start warp) and desired number of optional parameters into the CLI and press "Enter" to execute the command.

An exemplary Compressor command line may be:

`compressor --id 15658436266575756999 --sw 0 --64 --chunk 8 --path E:\ --gpu 0:0:24 --ddio --prio --quiet`.

This command will produce 8 plot file chunks, each of which will be 8 warps in size, stored to drive E, starting from warp 0 for account with numeric ID 15658436266575756999. The device used for plotting the configured chunks is GPU with id 0, 24 cores will be used for plotting, the direct I/O will be disabled while Compressor will run as a low priority application in a non-verbose mode.

The current version of Compressor doesn't support resume, so it is strongly advised not to omit the chunk size parameter. In case the Helix plotting process breaks after e.g. 4 of expected 8 chunks have been plotted, the user can simply restart Compressor, and start plotting with the next start warp after the completed chunk with the highest start warp.

Users are advised to benchmark their configurations in order to achieve optimal plotting times in relation to available hardware resources. 
In case the user provides parameters that are not supported by available resources, the Compressor will indicate the required resources and shut down. Users can adjust the configuration until it meets the capabilities of the system.

![Wrong configuration](https://i.imgur.com/AWssREr.png)

Once a viable and valid configuration is passed on to the Compressor, the plotting process will start.
Users will be shown an indication of how long the each stage of the process is estimated to last, as well as output file names and number.

![](https://i.imgur.com/1BMoXOV.png)

After the process of creating Helix plot file chunks have been successfully completed, users can start the process of merging Helix chunks into Helix plot files or arrays using the Crispr.


# Crispr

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

To improve performance, an additional staging drive can be used to store the chunks produced by the Compressor, which becomes the source drive for Crispr processing.

## Run the Compressor

The Compressor is a CLI application. To run it, users have to run the command line interface as administrators.
On Windows systems, the command prompt is run by clicking the Windows button in the task bar, typing "cmd" and clicking the "Command Prompt". To run the command prompt as an administrator, Windows users should right click the Command Prompt icon and select "Run as administrator".

![](https://i.imgur.com/52YUfnU.png)



