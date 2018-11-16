# Private Network Quickstart Tutorial

This tutorial describes how to use Pantheon to run a private network of Pantheon nodes in a Docker container.

>**Note** To run the Private Network Quickstart, you must install Pantheon by [cloning and building](https://github.com/PegaSysEng/pantheon/wiki/Installation). 
>
> If you have installed Pantheon from the [packaged binaries](https://pegasys.tech/) or are running the [Docker image](https://hub.docker.com/u/pegasyseng/), you can proceed with the [Basic Quickstart](Quickstart) or [Starting Pantheon](Starting-Pantheon).


## Prerequisites

To run this tutorial, you must have the following installed:

- [Docker and Docker-compose](https://docs.docker.com/compose/install/) 

- [Git command line](https://git-scm.com/)

- [Curl command line](https://curl.haxx.se/download.html) 

- A web browser that supports [Metamask](https://metamask.io/) (currently Chrome, Firefox, Opera, and Brave), and has the MetaMask plug-in installed. This tutorial uses screenshots from Brave.


## Clone Pantheon Source Code

As indicated in [the installation section](Installation#clone-the-pantheon-repository), clone the repository.

## Build Docker Images and Start Services and Network
 
This tutorial uses [Docker Compose](https://docs.docker.com/compose/) to simplify assembling images and 
running in a private network. To run the containers, go to the `pantheon` directory and run the following commands:

> On Linux/Mac, run the following shell command provided with the code:

```bash
quickstart/runPantheonPrivateNetwork.sh
```

> On Windows, run the following docker-compose commands:

```bash
// Run the Docker containers
quickstart\docker-compose up -d --scale node=4

// List the endpoints
quickstart\docker-compose port explorer 80
```

This script builds Pantheon, builds the images and runs the containers. It will also scale the regular node container to four containers to simulate a network with enough peers to synchronize.

When the process ends, it lists the running services:

```
        Name                       Command               State                              Ports                           
-----------------------------------------------------------------------------------------------------------------------------
quickstart_bootnode_1    /opt/pantheon/bootnode_sta ...   Up      30303/tcp, 8545/tcp, 8546/tcp                              
quickstart_explorer_1    nginx -g daemon off;             Up      0.0.0.0:32770->80/tcp                                      
quickstart_minernode_1   /opt/pantheon/node_start.s ...   Up      30303/tcp, 8545/tcp, 8546/tcp                              
quickstart_node_1        /opt/pantheon/node_start.s ...   Up      30303/tcp, 8545/tcp, 8546/tcp                              
quickstart_node_2        /opt/pantheon/node_start.s ...   Up      30303/tcp, 8545/tcp, 8546/tcp                              
quickstart_node_3        /opt/pantheon/node_start.s ...   Up      30303/tcp, 8545/tcp, 8546/tcp                              
quickstart_node_4        /opt/pantheon/node_start.s ...   Up      30303/tcp, 8545/tcp, 8546/tcp                              
quickstart_rpcnode_1     /opt/pantheon/node_start.s ...   Up      30303/tcp, 0.0.0.0:32769->8545/tcp, 0.0.0.0:32768->8546/tcp
```

This is followed by a list of the endpoints:

```
****************************************************************
JSON-RPC HTTP service endpoint      : http://localhost:32770/jsonrpc   *
JSON-RPC WebSocket service endpoint : ws://localhost:32770/jsonws   *
Web block explorer address          : http://localhost:32770   *                                                                             
****************************************************************
```

- Use the **JSON-RPC HTTP service endpoint** to access the RPC node service from your Dapp or from cryptocurrency wallets such as Metamask.
- Use the **JSON-RPC WebSocket service endpoint** to access the web socket node service from your Dapp. Use the form `ws://localhost:32770/jsonws`.
- Use the **Web block explorer address** to display the block explorer web application. View the block explorer by entering the URL in your web browser.

> On Linux/Mac, to display the list of endpoints again, run the following shell command:

```bash
quickstart/listQuickstartServices.sh
```

> On Windows, to display the list of endpoints again, run the following docker-compose command:

```bash
quickstart\docker-compose port explorer 80
```

## Block Explorer

This tutorial uses the [Alethio light block explorer](https://aleth.io/).

### Run the Block Explorer

Access the explorer by copying and pasting the `Web block explorer address` displayed when starting the private network to your browser.

The block explorer displays a summary of the private network:

![Block Explorer](images/ExplorerSummary.png)

Notice the explorer indicates 6 peers: the 4 regular nodes, the mining node and the bootnode.

Click on the block number to the right of **Best Block** to display the block details. 

![Block Details](images/ExplorerBlockDetails.png)

You can explore blocks by clicking on the blocks under **Bk** down the left-hand side. 

You can search for a specific block, transaction hash, or address by clicking the magnifying glass in the top left-hand corner. 

![Explorer Search](images/ExplorerSearch.png)

## Run JSON-RPC Requests 

Now we're ready to run requests.

You can run RPC requests on `rpcnode`, the node that is exposed to the host in order to listen for requests. This tutorial uses [cURL](https://curl.haxx.se/download.html) to make JSON-RPC requests.

> **On Windows:** We suggest using Postman or a similar client to make RPC requests from Windows. Using curl via Command Prompt or Windows PowerShell might not work.

This tutorial uses the placeholder `http://localhost:http-rpc-port`. When you run this tutorial, replace `http-rpc-port` with the JSON-RPC HTTP service endpoint provided when you list the endpoints. (For example, `http://localhost:32770/jsonrpc`.) The dynamic docker port mapping changes each time you run the network.

### Requesting the Node Version

Run the following command from the host shell :

```bash
curl -X POST --data '{"jsonrpc":"2.0","method":"web3_clientVersion","params":[],"id":1}' http://localhost:http-rpc-port
```

The result should be as follows: 

```json
{
   "jsonrpc" : "2.0",
   "id" : 1,
   "result" : "pantheon/1.0.0"
}
```
Here we simply query the version of the Pantheon node, which confirms the node is running.

Now if this works, let's see some more interesting requests.

### Counting Peers

Peers are the number of other nodes connected to the RPC node.

Poll the peer count using `net_peerCount`:

```bash
curl -X POST --data '{"jsonrpc":"2.0","method":"net_peerCount","params":[],"id":1}' http://localhost:http-rpc-port
```

The result should be the following response, indicating that there are 6 peers:

```json
{
  "jsonrpc" : "2.0",
  "id" : 1,
  "result" : "0x6"
}
```

### Requesting the Most Recent Mined Block Number  

This provides the count of blocks already mined.

To do so, call `eth_blockNumber` to retrieve the number of the most recent block:

```bash
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:http-rpc-port
```

The result of this call should be:

```json
{
  "jsonrpc" : "2.0",
  "id" : 1,
  "result" : "0x8b8"
}
```

Here the hexadecimal value `0x8b8` translates to `2232` in decimal; that many blocks have already been mined.

### Checking the Miner Account Balance (Coinbase)

Then call `eth_getBalance` to retrieve the balance of the mining address defined in the miner node:

```bash
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_getBalance","params":["0xfe3b557e8fb62b89f4916b721be55ceb828dbd73","latest"],"id":1}' http://localhost:http-rpc-port
```

The result of this call should be something like :

```json
{
  "jsonrpc" : "2.0",
  "id" : 1,
  "result" : "0x79f905c6fd34e80000"
}
```

_0x79f905c6fd34e80000 = 2250000000000000000000 Wei (2250 Ether)_ (you can use a unit [converter](https://etherconverter.online/) )

Wait a few seconds until new blocks are mined and make this call again. The balance should increase, 
meaning that the miner address successfully received the mining reward.

_Also you can see this information in the block explorer. It does exactly the same thing as we 
did manually, connecting to the rpc node using http JSON-RPC, but displays information on a web page._

### Additional Requests

Now that you are familiar with basic RPC requests you can run JSON-RPC commands to send transactions. 
In order to send transactions, you will first need to create an account or use one of the 3 accounts 
created during the genesis of this test network.

#### Account 1

This is the mining node coinbase account:
  * Address: 0xfe3b557e8fb62b89f4916b721be55ceb828dbd73
  * Private key : 0x8f2a55949038a9610f50fb23b5883af3b4ecb3c3bb792cbcefbd1542c692be63
  * Initial balance : 0xad78ebc5ac6200000 (200000000000000000000 in decimal)  
#### Account 2

  * Address: 0x627306090abaB3A6e1400e9345bC60c78a8BEf57
  * Private key : 0xc87509a1c067bbde78beb793e6fa76530b6382a4c0241e5e4a9ec0a0f44dc0d3
  * Initial balance : 0x90000000000000000000000 (2785365088392105618523029504 in decimal)
#### Account 3

  * Address: 0xf17f52151EbEF6C7334FAD080c5704D77216b732
  * Private key : 0xae6ae8e5ccbfb04590405997ee2d52d2b330726137b875053c36d94e974d162f
  * Initial balance : 0x90000000000000000000000 (2785365088392105618523029504 in decimal)

> **Note:** Pantheon does not provide an accounts management system, so if you want to create your own account, you will have to use a third party tool like Metamask.

### Creating a Transaction Using MetaMask

After you sign in to MetaMask, connect to the private network RPC endpoint by:
1. In the MetaMask network list, select **Custom RPC**.
2. In the **New RPC URL** field, enter the `JSON-RPC HTTP service endpoint` displayed when you started the private network.

Save the configuration and return to the MetaMask main screen. Your current network is now set to the private network RPC node.

[Import one of the existing accounts above into metamask](https://consensys.zendesk.com/hc/en-us/articles/360004176551-Importing-an-Account-New-UI-)
using the corresponding private key. 

**NOTE that here we don't really care about securing the keys as it's just a tutorial, but be sure
to secure your accounts when you run into a real usecase. This will be discussed in a more advanced
chapter.**

Once this is done, try to [create another account from scratch](https://consensys.zendesk.com/hc/en-us/articles/360004774951-Creating-Additional-MetaMask-Wallets-New-UI-)
to send some ether to.

_Of course remember that here we are dealing with valueless ether as we are not
on the main network but on a local private network._

In MetaMask, select the new account and copy the account address by clicking the **...** button and selecting **Copy Address to clipboard**.

In the block explorer, search for the new account by clicking on the magnifying glass and pasting the account address into the search box. The account is displayed with a zero balance. 

[Send some ether](https://consensys.zendesk.com/hc/en-us/articles/360005055472-Sending-Ether-New-UI-) 
from the first account (containing some ether) to the new one (that have a zero balance).

Click refresh on the browser page displaying the new account. The updated balance is displayed and reflects the transaction completed using MetaMask. 

### Playing with the Truffle Pet Shop Tutorial

This step is inspired by [the PetShop tutorial on Truffle website](https://truffleframework.com/tutorials/pet-shop).

Use the following instructions to run it with the quick-start Pantheon Docker network and a wallet to manage keys.

#### Prerequisites

* Install Truffle :

```bash
npm install -g truffle
```
* Grab the tutorial [as indicated in the Truffle site](https://truffleframework.com/tutorials/pet-shop#creating-a-truffle-project-using-a-truffle-box):

```bash
mkdir pet-shop-tutorial
cd pet-shop-tutorial
truffle unbox pet-shop
```

* Install the [Wallet](https://www.npmjs.com/package/truffle-privatekey-provider) by running the following command:

```bash
npm install truffle-privatekey-provider
```

#### Modify the Pet Shop Example

We are going to modify the `truffle.js` file to add our wallet provider.
So modify the file to look like the following :

```javascript
const PrivateKeyProvider = require("truffle-privatekey-provider");
const privateKey = "8f2a55949038a9610f50fb23b5883af3b4ecb3c3bb792cbcefbd1542c692be63";
const privateKeyProvider = new PrivateKeyProvider(privateKey, "[YOUR HTTP RPC NODE ENDPOINT]");

module.exports = {
  // See <http://truffleframework.com/docs/advanced/configuration>
  // for more about customizing your Truffle configuration!
  networks: {
    development: {
      host: "127.0.0.1",
      port: 7545,
      network_id: "*" // Match any network id
    },
    quickstartWallet: {
      provider: privateKeyProvider,
      network_id: "*"
    },
  }
};
```

Then replace the `[YOUR HTTP RPC NODE ENDPOINT]` placeholder with your HTTP RPC node endpoint. `http://localhost:32770/jsonrpc` in this case.

The private address indicated in the file is the miner address so we know we will have funds in it. You don't need to change it.

Once this is done, you can go through the regular tutorial steps.

When you have to run a truffle command, you only have to indicate the right network to use, as in the following command using the `--network quickstartWallet` option :

```bash
truffle migrate --network quickstartWallet
```

You're now able to see the transactions and contracts deployed on your local docker network on the block explorer.

## Shut Down the Network and Remove the Containers
 
To shut down the network and delete all containers:

> On Linux/Mac, run the following shell command:

```bash
quickstart/removePantheonPrivateNetwork.sh
```

> On Windows, run the following docker-compose command:

```bash
quickstart\docker-compose down
```

> **Note** On Windows, the quickstart creates a volume called `quickstart_public-keys`. Remove this volume using `docker volume rm quickstart_public-keys`.

## Stop and restart the Private Network without Removing the Containers 

To shut down the network without deleting the containers:

> On Linux/Mac, run the following shell command:

```bash
quickstart/stopPantheonPrivateNetwork.sh
```

> On Windows, run the following docker command:

```bash
docker-compose stop
```
(This command will also stop other running containers unrelated to quickstart.)

To restart the private network:

> On Linux/Mac, run the following shell command:
```bash
quickstart/resumePantheonPrivateNetwork.sh
```

> On Windows, run the following docker command:
```bash
docker-compose start
```
