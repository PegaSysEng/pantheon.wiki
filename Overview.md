# Pantheon Overview

## Contents

* [What is Pantheon?](#what-is-pantheon)
* [What can you do with Pantheon?](#what-can-you-do-with-pantheon)
* [What doesn't Pantheon support?](#what-doesnt-pantheon-support)

### What is Pantheon?

Pantheon is an open-source Ethereum client developed under the Apache 2.0 license and written in Java. It runs on the Ethereum public network, private networks, and test networks such as Rinkeby and Ropsten. Pantheon implements Proof of Work (Ethash) and Proof of Authority (Clique) consensus mechanisms. 

You can use Pantheon to develop enterprise applications requiring secure, high-performance transaction processing in a private network. 

Our roadmap includes Pantheon with privacy features, alternative consensus mechanisms, and other enterprise features.


### What can you do with Pantheon?

Pantheon includes a [command line interface](https://github.com/PegaSysEng/pantheon/wiki/Pantheon-CLI-Syntax) and [JSON-RPC API](https://github.com/PegaSysEng/pantheon/wiki/JSON-RPC-API) for running, maintaining, debugging, and monitoring node operations in an Ethereum network. You can use the API via RPC over HTTP or via WebSockets transport, and Pub/Sub is supported. The API supports typical Ethereum functionalities such as:

* Ether token mining
* Smart contract development
* Decentralized application (Dapp) development

The Pantheon client supports common smart contract and Dapp development, deployment, and operational use cases, using tools such as [Truffle](http://truffleframework.com/), [Remix](https://github.com/ethereum/remix), and [web3j](https://web3j.io/). The client supports common JSON-RPC API methods such as eth, net, web3, debug, and miner.

### What doesn't Pantheon support? 

Pantheon doesn't support:
* [Account management](https://github.com/PegaSysEng/pantheon/wiki/Account-Management)
* Whisper
* Swarm. 
