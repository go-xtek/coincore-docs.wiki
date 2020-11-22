# Web Socket Streams
# General WSS information
* The base endpoint is: **ws://34.87.65.238:44405**

## Live Subscribing/Unsubscribing to streams
* The `id` used in the JSON payloads is an unsigned INT used as an identifier to uniquely identify the messages going back and forth.
* In the response, if the `result` received is `null` this means the request sent was a success for non-query requests (e.g. Subscribing/Unsubscribing).

### Subscribe to a stream
* Request
  ```javascript
  {
    "method": "SUBSCRIBE",
    "params": [
      "newTransactions",
      "tokenWatchTransfer@008746f5dedc433ba8d7a6705498a9f8386b9576"
    ],
    "id": 1
  }

* Response
  ```javascript
  {
    "result": null,
    "id": 1
  }
  ```


### Unsubscribe to a stream
* Request
  ```javascript
  {
    "method": "UNSUBSCRIBE",
    "params": [
      "newTransactions",
      "tokenWatchTransfer@008746f5dedc433ba8d7a6705498a9f8386b9576"
    ],
    "id": 312
  }
  ```

* Response
  ```javascript
  {
    "result": null,
    "id": 312
  }
  ```


### Listing Subscriptions
* Request
  ```javascript
  {
    "method": "LIST_SUBSCRIPTIONS",
    "id": 3
  }
  ```

* Response
  ```javascript
  {
    "result": [
      "newTransactions",
      "tokenWatchTransfer@008746f5dedc433ba8d7a6705498a9f8386b9576"
    ],
    "id": 3
  }
  ```

## New Transactions Stream
Returns the hash for all transactions that are processed by blockchain and are signed with a key that is available in the node.

**Stream Name:** newTransactions

**Payload:**
```javascript
  {
    "stream": "newTransactions"
    "data": {
           "hash": "",
           "from": "",
           "to": "",
           "amount": "",
           "blockHash: "",
           "type": "2", // 1: Normal, 2: Token
           "status": "2" // 2: Success, 3: Failure
           "data": {
               "method": "TRANSFER_TOKEN", // TRANSFER_TOKEN, INITIAL_TOKEN, MINT_TOKEN, BURN_TOKEN
               "payload": {
                    "from": "",
                    "to": "",
                    "amount": "",
               }
           }
     }
  }
```

## Token Watch Transfer Stream
Returns the hash for all transactions that are processed by blockchain and are signed with a key that is available in the node.

**Stream Name:** tokenWatchTransfer@tokenAddress

**Payload:**
```javascript
  "stream": "tokenWatchTransfer@tokenAddress",
  "data": {
    "from": "",
    "to": "",
    "amount: ""
  }
```