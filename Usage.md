## Online Instance
### Payment Channel
```js
await razerOnlineSdk.getChannels()
```
### Read Transactions By Date
```js
await razerOnlineSdk.getTransactionsByDate({start: new Date('2022-01-01T16:00:00.000Z'), end: new Date()})
```
### Read Transaction By Order Id
```js
await razerOnlineSdk.getTransactionByOrderId({ orderId: 'ORDER123', amount: '5.00' })
```
### Read Transaction By Transaction Id
```js
await razerOnlineSdk.getTransactionByTransactionId({ transactionId: 'TRANSACTION123', amount: '5.00' })
```
### Perform Refund
```js
await razerOnlineSdk.requestRefund({ orderId: 'ORDER123', transactionId: "TRANSACTION123", amount: '5.00' })
```
### Read Refund Transaction Status By Order Id
```js
await razerOnlineSdk.checkRefundStatusByOrderId({ orderId: 'ORDER123' })
```
### Read Settlement By Date
```js
await razerOnlineSdk.getSettlements({ date: new Date('2023-03-17') })
```
### Payment Notify skey generator
```js
razerOnlineSdk.generateNotifyKey({
  nbcb: '',
  amount: '',
  orderid: '',
  tranID: '',
  domain: '',
  status: '',
  appcode: '',
  error_code: '',
  error_desc: '',
  skey: '',
  currency: '',
  channel: '',
  extraP: '',
  paydate: '',
})
```
### Refund Notify skey generator
```js
razerOnlineSdk.generateRefundNotifyKey({
  RefundType: '',
  MerchantID: '',
  RefID: '',
  RefundID: '',
  TxnID: '',
  Amount: '',
  Status: '',
  Signature: '',
  reason: '',
})
```

## Offline
### Pay by QR Code
```js
await razerOfflineSDK.scanPay({
  referenceId: 'REFERENCE123',
  authorizationCode: '', // QR Scan Result
  currencyCode: 'MYR',
  amount: '5.00',
})
```
### Request Refund
```js
await razerOfflineSDK.refund({
  amount: '5.00',
  currencyCode: 'MYR',
  // New Reference Id
  referenceId: 'REFUND123',
  // Original Payment Reference ID
  paymentReferenceId: "REFERENCE123",
})
```
### Inquiry - Check Status
```js
await razerOfflineSDK.inquire({
  referenceId: 'REFERENCE123',
})
```
### Inquiry - Check Status
```js
await razerOfflineSDK.inquire({
  referenceId: 'REFERENCE123',
})
```
### Reversal - Void Payment Within Same Day
```js
await razerOfflineSDK.reversal({
  referenceId: 'REVERSAL123',
  paymentReferenceId: 'REFERENCE123'
})
```