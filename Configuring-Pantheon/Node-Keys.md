# Node Keys

Each node has a node key pair consisting of a node private key and node public key. 

## Node Private Key

If a `key` file does not exist in the data directory when Pantheon is started, a node private key is generated and written to the `key` file. If Pantheon is stopped and restarted without deleting the `key` file, the same private key is used when Pantheon is restarted.

If a `key` file exists in the data directory when Pantheon is started, the node is started with the private key in the `key` file. 

 > **Note** The private key is not encrypted. 

## Node Public Key

The node public key is displayed in the log after starting Pantheon. Use the [`export-pub-key`](Pantheon-CLI-Syntax#commands) subcommand to export the public key to a file. 

The node public key is also referred to as the node ID. The node ID forms part of the [enode URL](Testing-Developing-Nodes#private-networks) for a node. 

## Specifying a Node Private Key

Use the `--node-private-key` option to specify a key file in a location outside the data directory.

For example:
`bin/pantheon --node-private-key "/Users/username/privatekeyfile"`