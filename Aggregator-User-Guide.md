# Aggregator User Guide  <img align="right" width="200" height="200" src="https://i.imgur.com/mOVHZId.png">

The Aggregator is a [Proof of capacity](https://en.wikipedia.org/wiki/Proof_of_space) miner proxy for Linux/Unix/Windows. It has been conceived and developed by the Proof of Capacity Consortium and is released under [GNU General Public License v3.0](https://github.com/PoC-Consortium/aggregator/blob/master/LICENSE).
This document describes the features available in Aggregator version 1.2.x.

A miner proxy is an application used to forward nonces from plot files mined on different machines to the configured pool or wallet (in case of solo mining). Note that in case the Aggregator is used, all miners have to be configured to submit nonces to the Aggregator, instead of submitting them to the pool or wallet.

Dual chain PoC mining is supported as of Aggregator version 1.2.0. 

## Installation

The Aggreagtor is distributed as an executable. The source code is also available for users who wish to compile it themselves.

The Aggregator executable can be downloaded from the [PoCC GitHub repository](https://github.com/PoC-Consortium):

* Linux: [aggregator-1.2.0-x86_64-linux.tar.gz](https://github.com/PoC-Consortium/aggregator/releases/download/v.1.2.0/aggregator-1.2.0-x86_64-linux.tar.gz)

* Windows: [aggregator-1.2.2-x86_64-pc-windows.zip](https://github.com/PoC-Consortium/aggregator/releases/download/1.2.2/aggregator-1.2.2-x86_64-pc-windows.zip)

After the file has been downloaded, users should unpack the archive, which contains the executable and the configuration file. In order for Aggregator to work, the executable and the configuration file have to be stored in the same directory.

The configuration file is given in [YAML](https://en.wikipedia.org/wiki/YAML) format, a human-readable data serialization language.

## Aggregator Usage

The Aggregator is a command line interface application. In order to run the application, users should start the Command Prompt, navigate to the directory where the executable has been stored and run the application by typing:

`aggregator`

![](https://i.imgur.com/iuOzpcD.png)

The configuration file contains default settings that will produce the screen shown above.

## Configuration

The user should provide all Aggregator configuration parameters to the config.yaml file that comes with the executable and configure all their miners to submit deadlines to the Aggregator.

### Aggregator Configuration

* `listenAddr:` `"127.0.0.1:7777"` The address the proxy listens to i.e. the address the connected miner(s) should submit deadlines to.

* `scanTime:` `20` The maximum allowed scan time for plots in seconds. The parameter serves to prevent collisions in case of dual chain mining, by stopping the scanning process after the expiry of the set time on the secondary chain, in case a block appears on the primary mined chain. 

* `displayMiners:` `true/false` If set to `true`, it will display miner information at the beginning of each round. If set to `false` no miner information will be displayed.

![](https://i.imgur.com/SSWFpRh.png)

### Primary And Secondary Chain Configuration

The configuration of the chains that are mined should be set up in accordance with the mining setup - single or dual chain. In case the user mines one blockchain, the set of parameters referring to the secondary chain can be omitted (commented out by preceding every line in the configuration with a `#` or deleted) from the configuration file.

* `primarySubmitURL:`/`secondarySubmitURL:` `"http://50-50-pool.burst.cryptoguru.org:8124"` The setting refers to the pool or wallet URL where the deadlines should be submitted to by the Aggregator. Note that both the protocol (`http`, `https` or `wss`) as well as the port number have to be provided.

* `primaryTargetDeadline:`/`secondaryTargetDeadline:` `31536000` The target deadline in seconds.

* `primaryPassphrase:`/`secondaryPassphrase:` `""` The passphrase for solo mining. In case one is provided, it will overwrite the one set in the miner. In case the setting is left blank, the passphrase provided in the miner will be forwarded.

* `primaryIpForwarding:`/`secondaryIpForwarding:` `false/true` sets the `X-Forwarded-For` header

* `primaryIgnoreWorseDeadlines:`/`secondaryIgnoreWorseDeadlines:` `true/false` If set to `true` if a shorter deadline has already been found, the deadline will be ignored. 

* `primaryAccountKey:`/`secondaryAccountKey:` `""` In case a mining pool requires an account key to be provided, provide the pertinent key between double quotes.

### Additional Information

The additional information is not a mandatory section of the Aggregator configuration. It offers the setting of two parameters:

* `minerName:` `"Aggregator"` An arbitrary string that will be sent to the mining pool.

* `minerAlias:` `""` An arbitrary string, which, if set is the miner alias.

### Logging

The section is not mandatory for Aggregator operation. It offers just one configuration option:

* `fileLogging:` `false/true` Enable logging by setting the option to `true` or disable it by setting it to `false`. If the option is set to `true`, Aggregator will create a `log.txt` file to store application logs.

### Aggregator Protection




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




