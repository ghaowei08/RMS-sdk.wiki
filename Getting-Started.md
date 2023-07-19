## Prerequisites
Razer Verify Key & Secret Key
1. Login from [Razer Portal](https://portal.merchant.razer.com)
2. Transaction
3. Settings

## Create SDK Instance
```js
import { offlineInstance, onlineInstance } from '..'

// Online SDK
const razerOnlineSdk = onlineInstance({ merchantId: '', verifyKey: "", secretKey: "", callbackUrl: '' })
// Offline SDK
const razerOfflineSDK = offlineInstance({ storeId: '', applicationCode: "", secretKey: "", terminalId: '' })
```
Next: [Usage](https://github.com/ghaowei08/rms-sdk/wiki/Usage)