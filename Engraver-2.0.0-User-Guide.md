# Engraver - a Burst plotter written in Rust
## User Guide

### 1. Introduction
The Scavenger is the reference Burstcoin (or Burst) cross-platform plotting software, endorsed by the PoC Consortium (herein after referred to as "PoCC"), created to further improve and optimize Burst plot file creation.

Distinctive features of the Engraver are:

* direct and async i/o
* SIMD support: SSE2, AVX, AVX2, AVX512F

This document accommodates Engraver version 2.0.0, which is released under the GNU General Public License v3.0.

### 2. Requirements
Scavenger can run and has been tested on 64-bit operating systems: Windows, Linux, Unix and MacOS.

### 3. Prerequisites
In order to create plot files for mining Burst, users have to have an active Burst account and designated storage space.  As it is outside the scope of this document to provide further details on necessary steps that precede the creation of plot files, users are advised to familiarize themselves with the concept of creating plot files [using the Burst Wiki](https://burstwiki.org/wiki/Technical_information_to_create_plot_files).

### 4. Installation
Engraver is available for download at the dedicated Engraver page of the PoC-Consortium GitHub repository. The page offers **INSERT NUMBER** compiled versions of the application:

* engraver-1.9.9-x86_64-pc-windows-msvc.zip - for Windows systems
* ADD OTHER EXES

The application source code is also available for download and can be used after it has been compiled, which is described in **ADD CHAPTER** of this user guide.

Engraver is a command-line executable and comes with no graphical user interface.
After the downloaded archive has been unpacked or the application locally compiled, users should run the command prompt.
On Windows systems, the command prompt is run by: clicking the Windows button in the task bar, typing "Command Prompt" and clicking the "Command Prompt". 

![](https://i.imgur.com/52YUfnU.png)

To run Engraver, once the command prompt is running, users should navigate to the folder where the executable file is and type "Engraver" and hit "Enter".
The user will be shown application information and basic help, flags and options.

![](https://i.imgur.com/BcaeSEW.png)

Users can see the list of flags and options by typing "engraver" followed by "Enter".

### 5. Plotting options and flags

The usage of Engrave doesn't require a configuration step

**Options**
In order to start plotting, users have to provide minimum the numeric account ID - which identifies the miner once the mining is started, and the starting nonce number.
When the starting nonce number is determined, users should be aware that overlapping plots reduce the effective size of the plot, so they should provide this parameter with care.


15658436266575756999
