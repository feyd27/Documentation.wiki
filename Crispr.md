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
