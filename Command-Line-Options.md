## Command line options for Wavelet

If both command line options and a configuration file is used, the command line options override the settings found in the configuration file.

```
$ ./wavelet -h
NAME:
   wavelet - a bleeding fast ledger with a powerful compute layer

USAGE:
   wavelet [global options] command [command options] [arguments...]

VERSION:
   v0.0.1-testnet

AUTHOR:
   Perlin Network <support@perlin.net>

COMMANDS:
     help, h  Shows a list of commands or help for one command

GLOBAL OPTIONS:
   --api.host API_HOST                            Host a local HTTP API at host API_HOST. (default: "localhost")
   --api.port API_PORT                            Host a local HTTP API at port API_PORT. (default: 0)
   --api.private_keys_file API_PRIVATE_KEYS_FILE  TXT file containing private keys that can make transactions through the API API_PRIVATE_KEYS_FILE (default: "wallets.txt")
   --config CONFIG_FILE                           Wavelet TOML configuration file. CONFIG_FILE
   --daemon                                       Run node in daemon mode. Daemon mode means no standard input needed.
   --db.path DB_PATH                              Load/initialize LevelDB store from DB_PATH. (default: "testdb")
   --db.reset                                     Clear out the existing data in the datastore before initializing the DB.
   --genesis GENESIS_FILE                         JSON file containing account data to initialize the ledger from GENESIS_FILE. (default: "genesis.json")
   --host HOST                                    Listen for peers on host address HOST. (default: "localhost")
   --log_level LOG_LEVEL                          Minimum level at which logs will be printed to stdout. One of off|debug|info|warn|error|fatal LOG_LEVEL. (default: "info")
   --nat                                          Use network address traversal (NAT).
   --params.consensus_alpha value                 Consensus parameter alpha for positive strong preferences. Should be between 0-1. (default: 0.800000011920929)
   --params.consensus_k value                     Consensus parameter k number of confirmations. (default: 1)
   --params.graph_update_period_ms value          Ledger graph update period in milliseconds. (default: 50)
   --params.sync_hint_num_peers value             Sync hint number of peers. (default: 3)
   --params.sync_hint_period_ms value             Sync hint period in milliseconds. (default: 2000)
   --params.sync_neighbors_likelihood value       Sync probability will ask nodes to see if we're missing any of its parents/children. (default: 3)
   --params.sync_num_peers value                  Sync number of peers that will query for missing transactions. (default: 5)
   --params.transaction_fee_percentage value      Transaction fee percentage. (default: 5)
   --params.validator_reward_amount value         Validator reward amount. (default: 10)
   --params.validator_reward_depth value          Validator reward depth. (default: 5)
   --peers PEERS                                  Bootstrap to peers whose address are formatted as tcp://[host]:[port] from PEERS.
   --port PORT                                    Listen for peers on port PORT. (default: 3000)
   --private_key_file PRIVATE_KEY_FILE            TXT file that contain's the node's private key PRIVATE_KEY_FILE. Leave `PRIVATE_KEY_FILE` = 'random' if you want to randomly generate a wallet. (default: "wallet.txt")
   --services SERVICES_PATH                       Load WebAssembly transaction processor services from SERVICES_PATH. (default: "services")
   --help, -h                                     show help
   --version, -v                                  print the version
```