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

Subscriptions require a full duplex connection, so you need to invoke the RPC Pub/Sub methods over WebSockets. You can use a tool such as wscat, a Node.js based command-line tool.

Subscriptions are coupled to a connection. If the connection is closed, all subscriptions that have been created over this connection will be removed.

The types of events that you can subscribe to are:

#### NewBlockHeaders

This subscription sends a notification each time a new header is appended to the chain. This includes chain reorganizations. You can use the bloom filter to determine if the block contains logs that are interested to them.
In case of a chain reorganization the subscription will emit all new headers for the new chain. Therefore the subscription can emit multiple headers on the same height.

You can filter blocks using elements from the [Block Object](https://github.com/PegaSysEng/pantheon/wiki/JSON-RPC-API#block-object). For example, you can use the `logsBloom` parameter to filter blocks containing logs of interest to you.

#### Logs

Returns logs included in new imported blocks and match the given filter criteria. In a chain reorganization, previous sent logs from the old chain are resent with the removed property set to `true`. Logs from transactions included in the new chain are sent. Therefore a subscription can send logs for the same transaction multiple times.

#### PendingTransactions

(see newPendingTransactions)

#### Syncing

(see syncing)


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

Optional arguments:

    ...

#### Returns

`subscriptionID` : - The ID of the subscription.

#### Request

```json
>> {"id": 1, "method": "eth_subscribe", "params": ["newHeads", {"includeTransactions": true}]}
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

`result` : `object` - An object containing relevant block data. For detailed information on this data, see [Block Object](https://github.com/PegaSysEng/pantheon/wiki/JSON-RPC-API#block-object).

#### Example

For example, for pending transactions the returned data is a transaction hash:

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