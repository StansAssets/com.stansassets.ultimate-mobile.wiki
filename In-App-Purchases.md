The lits if In-App related Ultimate Mobile Actions

#### UM_BillingConnet

Use this action to connect to the Billing service. You need to call this actions before any other Billing Actions.

**Events:**

*   <u>Success Event</u> - an event is fired when billing initialization is completed.
*   <u>Fail Event</u> - an event is fired when billing initialization is failed.

#### UM_CheckBillingConnectState

Use this action to check if tou are currently connected to a billing service.

**Events:**

*   <u>Billing State Connected</u> - an event is fired if currently connect to a billing service.
*   <u>Billing State Disconnected</u> - an event is fired if currently not connected to a billing service.

#### UM_TransactionObserver

Use this action to track billing events.

**Events:**

*   <u>Transactions Restored</u> - Event fired when transaction restore actions is complete, IOS only.
*   <u>Item Purchased</u> - Event fired when InApp purchase is completed.
*   <u>Item Purchase_Failed</u> - Event fired when InApp purchase is failed.

**Fileds:**

*   <u>Purchased Item Id</u> [**string**] - Id of the currently processed item.

#### UM_Get Product Data

Use this action to retrieve the product data. You can save the result of the product info into the variables and operate with them in the future.

**Events:**

*   <u>Product Found Event</u> - fires when successfully retrieve product data.
*   <u>Product Not Found Event</u> - fires when failed to retrieve product data.

**Fileds:**

*   <u>Product Identifier</u> [**string**] - id of the product which you need to get data.
*   <u>Title</u> [**string**] - a title of the product.
*   <u>Description</u> [**string**] - description of the product
*   <u>Price</u> [**string**] - pra ice of the product.

#### UM_AddPaymentAction

Action will start a purchase flow. You need to set id of in-app product in the field Product Id.

**Events:**

No events are fired, use the [UM_TransactionObserver](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/In-App-Purchases#um_transactionobserver) to observe billing events.

**Fileds:**

*   <u>Product Id</u> [**string**] - purchase product id.

#### UM_Restore Purchases

Use this action to restore purchased products.

**Events:**

No events are fired, use the [UM_TransactionObserver](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/In-App-Purchases#um_transactionobserver) to observe billing events.