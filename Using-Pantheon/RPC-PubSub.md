# RPC Pub/Sub

**[*This is preliminary content for the Pantheon Alpha release.*]**

## Contents

* Event Publication and Subscription
* Creating Subscriptions
* Canceling Subscriptions

## Event Publication and Subscription

Pantheon supports event publication and subscription with RPC Pub/Sub methods. Using RPC Pub/Sub, your client can wait for events instead of polling for them. You invoke the RPC Pub/Sub methods over WebSockets; the methods are:

* `eth_subscribe` - Creates a subscription that waits for particular events.
* `eth_unsubscribe` - Cancels an existing subscription.
* `eth_subscription` - Publishes (reports) notifications of event occurrences.

### Subscriptions

When you subscribe to particular events (using `eth_subscribe`), the node returns a subscription ID. For each matching event that occurs, the node uses `eth_subscription` to return a notification with relevant data and the subscription ID.

Subscriptions require a full duplex connection, so you need to invoke the RPC Pub/Sub methods over WebSockets. You can use a tool such as [wscat](https://github.com/websockets/wscat), a Node.js based command-line tool.

Subscriptions are coupled to a connection. If the connection is closed, all subscriptions that have been created over this connection will be removed.

The types of events that you can subscribe to are:


#### NewBlockHeaders

This subscription sends a notification each time a new header is appended to the chain. This includes chain reorganizations. You can use the bloom filter to determine if the block contains logs that are interested to them.
In case of a chain reorganization the subscription will emit all new headers for the new chain. Therefore the subscription can emit multiple headers on the same height.

You can filter blocks using elements from the [Block Object](https://github.com/PegaSysEng/pantheon/wiki/JSON-RPC-API#block-object). For example, you can use the `logsBloom` parameter to filter blocks containing logs of interest to you.

The following is an example of `NewBlockHeaders` notifications:

```json
>> {"id": 1, "method": "eth_subscribe", "params": ["NewBlockHeaders"]}
<< {"jsonrpc":"2.0","id":2,"result":"0x9ce59a13059e417087c02d3236a0b1cc"}

<< {
  "jsonrpc": "2.0",
  "method": "eth_subscription",
  "params": {
    "result": {
      "difficulty": "0x15d9223a23aa",
      "extraData": "0xd983010305844765746887676f312e342e328777696e646f7773",
      "gasLimit": "0x47e7c4",
      "gasUsed": "0x38658",
      "logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
      "miner": "0xf8b483dba2c3b7176a3da549ad41a48bb3121069",
      "nonce": "0x084149998194cc5f",
      "number": "0x1348c9",
      "parentHash": "0x7736fab79e05dc611604d22470dadad26f56fe494421b5b333de816ce1f25701",
      "receiptRoot": "0x2fab35823ad00c7bb388595cb46652fe7886e00660a01e867824d3dceb1c8d36",
      "sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
      "stateRoot": "0xb3346685172db67de536d8765c43c31009d0eb3bd9c501c9be3229203f15f378",
      "timestamp": "0x56ffeff8",
      "transactionsRoot": "0x0167ffa60e3ebc0b080cdb95f7c0087dd6c0e61413140e39d94d3468d7c9689f"
    },
    "subscription": "0x9ce59a13059e417087c02d3236a0b1cc"
  }
}
```

#### Logs

Returns logs included in new imported blocks and match the given filter criteria. In a chain reorganization, previous sent logs from the old chain are resent with the removed property set to `true`. Logs from transactions included in the new chain are sent. Therefore a subscription can send logs for the same transaction multiple times.

`Logs` subscriptions can take as a parameter an `object` with the following fields:

  - `address` - (optional) Either an address or an array of addresses. Returns only logs created from these addresses.
  - `topics` - (optional) Returns only logs that match the specified topics.

The following is an example of `Logs` notifications:

```json
>> {"id": 1, "method": "eth_subscribe", "params": ["logs", {"address": "0x8320fe7702b96808f7bbc0d4a888ed1468216cfd", "topics": ["0xd78a0cb8bb633d06981248b816e7bd33c2a35a6089241d099fa519e361cab902"]}]}
<< {"jsonrpc":"2.0","id":2,"result":"0x4a8a4c0517381924f9838102c5a4dcb7"}

<< {"jsonrpc":"2.0","method":"eth_subscription","params": {"subscription":"0x4a8a4c0517381924f9838102c5a4dcb7","result":{"address":"0x8320fe7702b96808f7bbc0d4a888ed1468216cfd","blockHash":"0x61cdb2a09ab99abf791d474f20c2ea89bf8de2923a2d42bb49944c8c993cbf04","blockNumber":"0x29e87","data":"0x00000000000000000000000000000000000000000000000000000000000000010000000000000000000000000000000000000000000000000000000000000003","logIndex":"0x0","topics":["0xd78a0cb8bb633d06981248b816e7bd33c2a35a6089241d099fa519e361cab902"],"transactionHash":"0xe044554a0a55067caafd07f8020ab9f2af60bdfe337e395ecd84b4877a3d1ab4","transactionIndex":"0x0"}}}
```

#### PendingTransactions

Returns the hash of transactions in the pending state and signed with a key available in the node. If a transaction that was previously part of the canonical chain isn't in the new canonical chain after a reorganization, it will be sent again.

`PendingTransactions` takes no parameters.

The returned data is a transaction hash.

The following is an example of `PendingTransactions` notifications:

```json
>> {"id": 1, "method": "eth_subscribe", "params": ["newPendingTransactions"]}
<< {"jsonrpc":"2.0","id":2,"result":"0xc3b33aa549fb9a60e95d21862596617c"}

<< {
        "jsonrpc":"2.0",
        "method":"eth_subscription",
        "params":{
            "subscription":"0xc3b33aa549fb9a60e95d21862596617c",
            "result":"0xd6fdc5cc41a9959e922f30cb772a9aef46f4daea279307bc5f7024edc4ccd7fa"
        }
    }
```

#### Syncing

Indicates when the node starts or stops synchronizing. The result can either be a `boolean` indicating that the synchronization has started (`true`), finished (`false`) or an `object` with various progress indicators.

```json
>> {"id": 1, "method": "eth_subscribe", "params": ["syncing"]}
<< {"jsonrpc":"2.0","id":2,"result":"0xe2ffeb2703bcf602d42922385829ce96"}

<< {"subscription":"0xe2ffeb2703bcf602d42922385829ce96","result":{"syncing":true,"status":{"startingBlock":674427,"currentBlock":67400,"highestBlock":674432,"pulledStates":0,"knownStates":0}}}}
```

### Notifications

Notifications are sent for current events only, not past events.

Notifications are stored in an internal buffer to be sent to the client. If the client falls behind and the number of buffered notifications reaches a limit (currently 10k), the connection will be closed. Keep in mind that subscribing to certain events can cause a flood of notifications; for example, listening for all logs when the node synchronizes.


## Creating Subscriptions

`eth_subscribe` creates a subscription that waits for particular events. If successful, it returns the subscription ID.

#### Parameters

When you call `eth_subscribe`, supply the type of event to subscribe to, plus optional arguments.

`subscriptionType` : `string` - A type of event to which to subscribe:

- `NewBlockHeaders`
- `Logs`
- `PendingTransactions`
- `Syncing`

Optional arguments are described above for each of the subscription types.


#### Returns

`subscriptionID` : - The ID of the subscription.

#### Request

```json
>> {"id": 1, "method": "eth_subscribe", "params": ["NewBlockHeaders", {"includeTransactions": true}]}
```

#### Result

```json
<< {"id": 1, "jsonrpc": "2.0", "result": "0x9cef478923ff08bf67fde6c64013158d"}
```


## Canceling Subscriptions

`eth_unsubscribe` cancels an existing subscription. It returns a boolean indicating whether the subscription was cancelled successfully.

> **Note:** Only the connection that created a subscription is able to unsubscribe from it. If another connection tries to unsubscribe, it will receive a `SubscriptionNotFound` response with no information about existing subscriptions.

#### Parameters

`subscriptionID` : - The ID of the subscription to cancel. You receive this ID from `eth_subscribe`.

#### Returns

`result` : `boolean` - `true` if the subscription was cancelled successfully; otherwise `false`.

#### Request
```json
>> {"id": 1, "method": "eth_unsubscribe", "params": ["0x9cef478923ff08bf67fde6c64013158d"]}
```

#### Result
```json
<< {"jsonrpc":"2.0","id":1,"result":true}
```

## Publishing Subscriptions

`eth_subscription` publishes (reports) notifications of event occurrences. You do not call this method. The node invokes `eth_subscription` to return a notification with relevant data and the subscription ID for each matching event that occurs.

#### Parameters

None

#### Returns

`subscription` : `string` - The subscription ID. 

`result` : `object` - An object containing relevant block data. For example, for pending transactions the returned data is a transaction hash. For detailed information on this data, see [Block Object](https://github.com/PegaSysEng/pantheon/wiki/JSON-RPC-API#block-object).
