What is it?

TODO - Ask about this.  Currently in Starting Pantheon: 
## Genesis Files Provided 

The following genesis files are provided in the `/pantheon/ethereum/core/src/main/resources` directory:
* `dev.json` - Default genesis file when `--dev-mode` specified. 
* `mainnet.json` - Default genesis file when `--dev-mode` not specified.  
* `rinkeby.json` - Used to connect to Rinkeby testnet when `--rinkeby` specified. 
* `ropsten.json` - Specify using `--genesis` option when connecting to Ropsten testnet. 

But doesn't actually read from mainnet.json, rinkeby.json, ropsten.json (deleted them). Are these only provided you want to create a private network? 
TODO - try altering and then specifying with with --genesis option - seperate chain I assume? 


Only need to modify if creating a private network. To connect to mainnet or one of the public testnets, must have the corresponding genesis file. 

Which genesis files are supplied in Pantheon? (mainnet genesis file, dev.json)

No genesis file supplied for Ropsten? Why not?

Which command line options relate to genesis files?

What can be defined in the genesis file for private networks?

Each node must be started using the same genesis file in a private network.

If using a different genesis file must delete chain data before starting network (confirm how this works?)

--dev-mode overrides --genesis -> raise ticket so command line doesn't let you specify both

