The Wavelet binary also takes in a configuration file in [toml](https://github.com/toml-lang/toml) format. The following is a sample configuration file.

```toml
title = "wavelet sample configuration file"

port = 3000
host = "localhost"
private_key_file = "wallet.txt"
services = "services"
genesis = "genesis.json"
daemon = true
nat = false

[db]
path = "testdb"
reset = true

[api]
host = "localhost"
port = 9000
private_key_files = "wallets.txt"
```

The configuration parameters are the same as the command line arguments, with the command line arguments taking precedence over the configuration parameters. The list of settings is below with descriptions and examples.

## General Settings

| Parameter | Description | Usage example |
|:----|:----|:----|
| host | Host address | `host = "localhost"`
| port | Host port | `port = 3000`
| daemon | Run node in daemon mode. Daemon mode means no standard input needed | `daemon = true`
| genesis | JSON file containing initial account state of ledger | `genesis = "genesis.json"`
| log_level | Minimum level at which logs will be printed to stdout. One of off|debug|info|warn|error|fatal | `log_level = "debug"`
| nat | Use network address traversal (NAT) | `nat = false`
| private_key_file | File that contains the node's private key. Use `private_key_file = "random"` if you want to randomly generate a wallet | `private_key_file = "wallet.txt"`
| peers | Bootstrap to peers. Can take multiple values. | `peers = ["tcp://localhost:3001", "tcp://localhost:3002"]`
| services | directory of WebAssembly transaction processor services | `services = "services"`

## Wavelet Parameters (params)

| Parameter | Description | Usage example |
|:----|:----|:----|
| params.consensus_k | Consensus parameter k number of confirmations | `params.consensus_k = 1`
| params.consensus_alpha | Consensus parameter alpha for positive strong preferences. Should be between 0-1 | `params.consensus_alpha = 0.8`
| params.consensus_query_timeout_ms | Timeout in milliseconds for querying a transaction to K peers | `params.consensus_query_timeout_ms = 10000`
| params.graph_update_period_ms | Ledger graph update period in milliseconds | `params.graph_update_period_ms = 50`
| params.sync_hint_period_ms | Sync hint period in milliseconds | `params.sync_hint_period_ms = 2000`
| params.sync_hint_num_peers | Sync hint number of peers | `params.sync_hint_num_peers = 3`
| params.sync_neighbors_likelihood | Sync probability will ask nodes to see if we're missing any of its parents/children | `params.sync_neighbors_likelihood = 3`
| params.sync_num_peers | Sync number of peers that will query for missing transactions | `params.sync_num_peers = 5`
| params.validator_reward_depth | Validator reward depth | `params.validator_reward_depth = 5`
| params.validator_reward_amount | Validator reward amount | `params.validator_reward_amount = 2`
| params.transaction_fee_percentage | Transaction fee percentage | `params.transaction_fee_percentage = 5`

## Storage Settings (db)

| Parameter | Description | Usage example |
|:----|:----|:----|
| db.path | Directory to load/initialize Wavelet datastore | `db.path = "testdb"`
| db.reset | Clear out the existing data in the datastore before initializing the DB | `db.reset = false`

## API Settings (api)
If these settings are not set, the local API server is disabled.

| Parameter | Description | Usage example |
|:----|:----|:----|
| api.host | API host address | `api.host = "localhost"`
| api.port | API host port | `api.port = 9000`
| api.private_key_files | TXT file containing private keys that can make transactions through the API | `api.private_key_files = "wallets.txt"`