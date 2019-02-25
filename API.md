## Endpoint

```
https://cr7j581ggh.execute-api.us-east-1.amazonaws.com/Prod
```

## Send

* request

```js
{
      clientId: [string],
      sender: [string], // sender email
      destination: [string], // destination email
      transferAmount: [string], // amount in normal unit
      cryptoType: [string,] // crypto type,
      data: [string], // base64-encoded encrypted escrow wallet
      sendTxHash: [string], // send tx hash
}
```

* response

```js
{
      sender: [string], // sender email
      destination: [string], // destination email
      transferAmount: [string], // amount in normal unit
      cryptoType: [string], // crypto type,
      sendingId: [string], // transfer id for sender, required for transfer cancellation
      sendTxHash: [string], // send tx hash
      sendTimestamp: [int], // unit timestamp for the action
}
```

## Receive

* request

```js
{
  clientId: [string],
  receivingId: [string], // transfer id for receiver, required for accepting the transfer
  receiveTxHash: [string], // receive tx hash
}
```

* response

```js
{
      sender: [string], // sender email
      destination: [string], // destination email
      transferAmount: [string], // amount in normal unit
      cryptoType: [string], // crypto type,
      sendTxHash: [string], // send tx hash
      sendTimestamp: [int], // unit timestamp for the action
      receivingId: [string], // transfer id for receiver, required for accepting the transfer
      receiveTxHash: [string], // receive tx hash
      receiveTimestamp: [int], // unit timestamp for the action
}
```

## Cancel

* request

```js
{
  clientId: [string],
  sendingId: [string], // transfer id for sender, required for cancellation
  cancelTxHash: [string], // cancellation tx hash
}
```

* response

```js
{
      sender: [string], // sender email
      destination: [string], // destination email
      transferAmount: [string], // amount in normal unit
      cryptoType: [string], // crypto type,
      sendTxHash: [string], // send tx hash
      sendTimestamp: [int], // unit timestamp for the action
      cancelTxHash: [string], // cancellation tx hash
      cancelTimestamp: [int], // unit timestamp for the action
}
```