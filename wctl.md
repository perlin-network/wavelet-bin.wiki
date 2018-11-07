## Command Line Options for wctl 

```
$ ./wctl -h
NAME:
   wctl - a cli client to interact with the wavelet node

USAGE:
   wctl [global options] command [command options] [arguments...]

VERSION:
   v0.0.1-testnet

AUTHOR:
   Perlin Network <support@perlin.net>

COMMANDS:
     get_contract         get smart contract by transaction ID
     list_contracts       lists the most recent smart contracts
     poll_accounts        continuously receive account updates
     poll_transactions    continuously receive transaction updates
     recent_transactions  get recent transactions
     send_contract        send a smart contract
     send_transaction     send a transaction
     server_version       get the version information of the api server
     stats_reset          reset the stats counters
     help, h              Shows a list of commands or help for one command

GLOBAL OPTIONS:
   --help, -h     show help
   --version, -v  print the version
```