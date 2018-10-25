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

The usage of Engrave doesn't require a separate configuration step - all options and flags are provided as a single-line command.

**Options**

-i, --id: Numeric account ID that will be used to create the plot file _(mandatory)_

-s, --sn: Starting nonce i.e. the lowest nonce number that will be used to create the plot file _(mandatory)_

In order to start plotting, users have to provide minimum the numeric account ID - which identifies the miner once the mining is started, and the starting nonce number.
When the starting nonce number is being set, users should be aware that overlapping plots reduce the effective size of the plot, so they should provide this parameter with care.

-n, --n: the number of nonces to be plotted _(optional)_

If this option is omitted, the plot file will have as many nonces as can fit onto the drive

-p, --path: defines the path to the destination folder where the plot file will be stored _(optional)_

If the path is omitted, the plot file will be created in the same location where the Engraver executable is stored.

-m, --mem: maximum amount of RAM memory to use for plotting in **WHAT UNIT?**, if omitted all available memory will be used _(optional)_

-c, --cpu: maximum number of CPU threads to use for plotting (default: all) _(optional)_

**Flags**

None of the flags are mandatory for creating plot files with the Engraver.

Available flags are:

-d, --ddio: diables direct I/O if used. Direct IO usage bypasses the OS caching layer.

-a, --daio: disables asynchronous writing.

-l, --prio: if used, Engraver will run as a low priority process.

-q, --quiet: runs Engraver in non-verbose mode (without messages).

-h, --help: displays help information.

-V, --version: displays version information.

### 6. Plotting

To start plotting, users will type "engraver" with desired flags and options in the following format:

**engraver [FLAGS] [OPTIONS] --id <numeric account id> --sn <starting nonce number>**

Example:  `engraver --quiet --path C:/plot --cpu 4 --id 15658436266575756999 --sn 666` will:

- start the Engraver in non-verbose  mode (flag -q)

- store the resulting plot file into folder 'plot' on C drive

- use 4 CPU threads for plotting

- use numeric account ID 15658436266575756999 for plotting

- starting nonce will be 666

As the 'n' option is omitted, the plot file will be of the size of the free space on the destination drive C.

After typing in the command as shown above, the plotter will start plotting. Depending on options and flags, the view will be different:

![](https://i.imgur.com/c7VozY8.png)
Plotting without the 'quiet' flag.

![](https://i.imgur.com/bDZlCgZ.png)
The part of the screenshot marked with red shows the screen output of Engraver when the 'quiet' flag is used. The part of the screenshot marked with green shows the screen output when the 'quiet' flag is not used.

### 7. Compiling

Users who prefer to compile the application from its source code, can do so by downloading the source code from the PoCC Scavenger release page. In order to compile the code, the latest version of Rust is required.To download and install Rust, visit the [Rust Programming Language page](https://www.rust-lang.org/en-US/) and follow instructions provided on it. After setting up the environment, proceed by executing the following commands in Rust:

`# build debug and run directly`
`cargo run`

`# build debug (unoptimized)`
`cargo build`

`# build release (optimized)`
`cargo build --release`

`# test`
`cargo test`


Binaries are in target/debug or target/release depending on optimization.

### 8.Known issues
None.








