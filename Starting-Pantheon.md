# Starting Pantheon

Pantheon nodes can be used for varying purposes as described in the [Overview](Overview.md). Nodes can be connected to public networks such as the Ethereum mainnet, public testnets usch as Ropsten, or private networks.

## Local Block Data

When connecting to a network other than the network previously connected to, you must either delete the local block data from your previous connection or use the `--datadir` option to specify a different data directory. 

To delete the local block data, delete the `database` directory in `pantheon\build\distribution\pantheon-0.8.0-SNAPSHOT` directory.

## Genesis Files Provided 

The following genesis files are provided in the `/pantheon/ethereum/core/src/main/resources` directory:
* `dev.json` - Default genesis file when `--dev-mode` specified. 
* `mainnet.json` - Default genesis file when `--dev-mode` not specified.  
* `rinkeby.json` - Use to connect to Rinkeby testnet. 
* `ropsten.json` - Use to connect to Ropsten testnet. 

## Run a Node on Ethereum  Mainnet 

To run a node on the Ethereum mainnet: 

`$ pantheon`

To run a node on mainnet with the JSON-RPC service enabled: 

`$ pantheon --rpc-enabled`

## Run a Node on the Ropsten Testnet 

To run a node on Ropsten: 

`$bin/pantheon --dev-mode --network-id=3 --genesis=<path>/pantheon/ethereum/core/src/main/resources/ropsten.json`

To run a node on Ropsten with the JSON-RPC service enabled and allow Remix to access the node: 

`$bin/pantheon --dev-mode --network-id=3 --rpc-enabled --genesis=/Users/madelinemurray/pantheon/ethereum/core/src/main/resources/ropsten.json --rpc-cors-origins ttp://remix.ethereum.org"`

## Run a Node on the Rinkeby Testnet

To run a node on Rinkeby: 

`$bin/pantheon --dev-mode --network-id=4 --genesis=<path>/pantheon/ethereum/core/src/main/resources/rinkeby.json`

## Run a Node for Testing 

To run a node that mines blocks at a reasonable rate for testing purposes: 

`$bin/pantheon' --dev-mode --bootnodes= --miner-enabled --miner-coinbase fe3b557e8fb62b89f4916b721be55ceb828dbd73 --rpc-cors-origins "all" --ws-enabled --rpc-enabled`
