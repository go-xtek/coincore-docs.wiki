## Live Subscribing/Unsubscribing to streams

* The following data can be sent through the websocket instance in order to subscribe/unsubscribe from streams. Examples can be seen below.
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