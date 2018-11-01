# Starting Pantheon

Pantheon nodes can be used for varying purposes as described in the [Overview](Overview). Nodes can connect to the Ethereum mainnet, public testnets such as Ropsten, or private networks.

## Local Block Data

When connecting to a network other than the network previously connected to, you must either delete the local block data or use the `--datadir` option to specify a different data directory. 

To delete the local block data, delete the `database` directory in the `pantheon/build/distribution/pantheon-0.8.0-<version>` directory.

## Genesis Files Provided 

The following genesis files are provided in the `/pantheon/ethereum/core/src/main/resources` directory:
* `dev.json` - Default genesis file when `--dev-mode` specified. 
* `mainnet.json` - Default genesis file when `--dev-mode` not specified.  
* `rinkeby.json` - Used to connect to Rinkeby testnet when `--rinkeby` specified. 
* `ropsten.json` - Specify using `--genesis` option when connecting to Ropsten testnet. 

## Run a Node on Ethereum  Mainnet 

To run a node on the Ethereum mainnet: 

`$ bin/pantheon`

To run a node on mainnet with the HTTP JSON-RPC service enabled: 

`$ bin/pantheon --rpc-enabled`

## Run a Node on Ropsten Testnet 

> **Note** If [building from source](Installation), you can use the [`--ropsten` option](Pantheon-CLI-Syntax#options) instead of the following options. For v0.8.1, use the following options.

Replace `<path>` with the path to the `/pantheon` directory. 

To run a node on Ropsten: 

`$ bin/pantheon --network-id=3 --genesis=<path>/pantheon/ethereum/core/src/main/resources/ropsten.json --bootnodes=enode://6332792c4a00e3e4ee0926ed89e0d27ef985424d97b6a45bf0f23e51f0dcb5e66b875777506458aea7af6f9e4ffb69f43f3778ee73c81ed9d34c51c4b16b0b0f@52.232.243.152:30303,enode://94c15d1b9e2fe7ce56e458b9a3b672ef11894ddedd0c6f247e0f1d3487f52b66208fb4aeb8179fce6e3a749ea93ed147c37976d67af557508d199d9594c35f09@192.81.208.223:30303`

To run a node on Ropsten with the HTTP JSON-RPC service enabled and allow Remix to access the node: 

`$ bin/pantheon --rpc-enabled --rpc-cors-origins "http://remix.ethereum.org" --network-id=3 --genesis=<path>/pantheon/ethereum/core/src/main/resources/ropsten.json --bootnodes=enode://6332792c4a00e3e4ee0926ed89e0d27ef985424d97b6a45bf0f23e51f0dcb5e66b875777506458aea7af6f9e4ffb69f43f3778ee73c81ed9d34c51c4b16b0b0f@52.232.243.152:30303,enode://94c15d1b9e2fe7ce56e458b9a3b672ef11894ddedd0c6f247e0f1d3487f52b66208fb4aeb8179fce6e3a749ea93ed147c37976d67af557508d199d9594c35f09@192.81.208.223:30303`

## Run a Node on Rinkeby Testnet

Replace `<path>` with the path where the Rinkeby chain data is to be saved. 

To run a node on Rinkeby specifying a data directory: 

`$ bin/pantheon --rinkeby --datadir=<path>/rinkebyDataDir`

## Run a Node for Testing 

To run a node that mines blocks at a rate suitable for testing purposes: 

`$ bin/pantheon --dev-mode --bootnodes= --miner-enabled --miner-coinbase fe3b557e8fb62b89f4916b721be55ceb828dbd73 --rpc-cors-origins "all" --ws-enabled --rpc-enabled`
