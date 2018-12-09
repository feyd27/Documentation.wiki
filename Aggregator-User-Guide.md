| | SELECT | |
|:---: | :---: |:---:|
| **BEST CAT** | **or** | **SERIOUS CAT** |
| ![Best Cat](https://i.imgur.com/t6gaMPE.jpg) | |![Serious Cat](https://i.imgur.com/e8oetbS.jpg)|



# Best Cat's Illustrated Aggregator User Guide With Pictures!!!!!


# Seriouscat's Aggregator User Guide  <img align="right" width="200" height="200" src="https://i.imgur.com/mOVHZId.png">

The Aggregator is a Burstcoin miner proxy for Linux/Unix/Windows/MacOS. It is released under the XXX license. 
This document describes the features available in Aggregator version 1.0.0.

A miner proxy is an application used to forward nonces from plot files mined on different machines to the configured pool or wallet (in case of solo mining). Note that in case the Aggregator is used, all miners have to be configured to submit nonces to the Aggregator, instead of submitting them to the pool or wallet.

## Prerequisites

The system where the Aggregator will run needs to have a web server running, in order to accept nonces submitted by miners to the proxy.

## Installation

The Aggreagtor is distributed as an executable. The source code is also available for users who wish to compile it themselves.

The Aggregator executable can be downloaded from the [PoCC GitHub repository](https://github.com/PoC-Consortium):

* Linux: [aggregator-1.0.0-x86_64-linux.tar.gz](https://github.com/PoC-Consortium/aggregator/releases/download/1.0.0/aggregator-1.0.0-x86_64-linux.tar.gz)

* MacOS: [aggregator-1.0.0-x86_64-pc-apple-darwin.tar.gz](https://github.com/PoC-Consortium/aggregator/releases/download/1.0.0/aggregator-1.0.0-x86_64-pc-apple-darwin.tar.gz)

* Windows: [aggregator-1.0.0-x86_64-pc-windows.zip](https://github.com/PoC-Consortium/aggregator/releases/download/1.0.0/aggregator-1.0.0-x86_64-pc-windows.zip)

After the file has been downloaded, users should unpack the archive and find the executable file.

## Aggregator Usage

The Aggregator is a command line interface application. In order to run the application, users should start the Command Prompt, navigate to the directory where the executable has been stored and run the application by typing:

`aggregator -?` or `aggregator -h` or `aggreagtor -help`

As an alternative to the hyphened notation of the flag, the `/` can be used as a character preceding the flag (e.g. `aggregator /h`).
Note: running Aggregator without providing any of the flags (e.g. `aggregator` will lead to an error).

After starting the Aggregator with `-?` flag, users will be shown all available options for Aggregator.

![](https://i.imgur.com/62qaX7w.png)

## Application Options

Options (flags and their arguments) that will be used by the Aggregator have to be provided as a single line:

`aggregator -flag1 agrument 1 -flag2 argument2 ... -flagN argumentN`

* Miners allowed per IP is a flag that limits the number of miners that can communicate with the Aggregator that share the same IP. The flag is not required. In case it is not set, the number of miners per IP is unlimited.

Notation: `-m` or `-miners-per-ip`. The argument is an integer number, e.g. `3`.

* URL where the nonces are submitted to is the URL of the pool or the wallet (for solo miners) where the nonces are submitted to by miners. This is a mandatory input. 

Notation: `-u` or `submit-url`. The argument is the URL of the pool/wallet - including the protocol type, e.g. `http://0-100.burst-team.us:8080`.

* The address which the Aggregator proxy listens to - this is the URL and the port number of the web server where miners submit their nonces to.

Notation: `-l` or `-listen-address`. The argument is provided as an URL (including the protocol) and port number, e.g. `http://127.0.0.1:8080`.

* Certificate file for TLS (transport layer security) is a flag that points to the location of the certificate file in case the communication with the server is encrypted (e.g. runs on https).

Notation: `-c` or `cert-file. The argument is the path to the location of the certificate file,e.g. `C:\certificates\cert1.pfx`.

* Key file for TLS (transport layer security) is a flag that points to the location of the key needed for communication with the server, in case public key encryption is used.

Notation: `-k` or `-key-file`. The argument is the path to the location of the public key file,e.g. `C:\pubkeys\key.pub`.

Depending on the configuration and the means of server communication, a confguration line for Aggregator can be:

`aggregator -u http://0-100.burst-team,us:8080 -l http://127.0.0.1:9080 -m 5`

The above line instructs Aggregator to submit nonces collected at `http://127.0.0.1:9080` to `http://0-100.burst-team,us:8080` from no more than `5` miners.

## Compiling Aggregator

In order to compile Aggregator from the source code available as [a .zip archive](https://github.com/PoC-Consortium/aggregator/archive/1.0.0.zip) or as a [a .tar.gz archive](https://github.com/PoC-Consortium/aggregator/archive/1.0.0.tar.gz), it's required to have Go version 1.11 or higher installed on the system. To install Go and configure the environment, users should refer to the [Go Programming Language](https://golang.org/) website.
To compile the application, use:

`go build`

The compiled binary is run as described above.




