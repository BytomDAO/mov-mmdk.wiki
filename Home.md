# MOV Trading API Introduction

### Introduction

Welcome to the MOV API.  Please check this document periodically for latest updates.
MOV offers powerful APIs for you to integrate into your applications. 
The Spot APIs require authentication with a guid and secret_key which allows you to:

- place and cancel orders
- enquire order status and account info

### HTTP API Introduction

**Terms of use**

1. All requests based on the Http protocol .
2. All input and output data are in JSON format.
3. Visit Root URL: https://bcapi.bystack.com
4. Install pybtm first, pip3 install pybtm
5. Signature is required for trading API related interfaces. The signature data is placed in the authorization header of the HTTP header and authorization is the signature result string. No signature is required for market API related interfaces.
6. **Rate limit: Now are no limited!**

[More detail of API Invocation Instruction](012security_authorization)<br>

**Flash API**

If you use flash api, you should run dealer in your local environment. And then you can visit dealer in below api.

* [Acquire Market Info](031exchange_info)<br>
* [Acquire Market Depth](021market_depth)<br>
* [Send Order](022send_order)<br>
* [Cancel Order](023cancel_order)<br>
* [Acquire Account Info](033get_account_info)<br>

**Spot API**

| Name          | Request                                                      | Method | Description           |
| ------------- | ------------------------------------------------------------ | ------ | --------------------- |
| exchange info | GET  [/api/spot/v1/exchange_info](https://bcapi.bystack.com/api/v2/vapor/mov/common/symbols) | GET    | acquire exchange info |
| market depth  | GET  [/api/v2/vapor/mov/market/depth?symbol=BTC/USDT&depth=5&decimal=5](https://bcapi.bystack.com/api/v2/vapor/mov/market/depth?symbol=BTM/USDT&depth=5&decimal=5) | GET    | acquire market depth  |
| account info  | POST  [/api/v2/vapor/account/list-addresses](https://bcapi.bystack.com/api/v2/vapor/account/list-addresses) | POST   | acquire account info  |
| send order    | POST   [/api/v2/vapor/mov/merchant/build-place-order-tx](https://bcapi.bystack.com/api/v2/vapor/mov/merchant/build-place-order-tx) | POST   | send order            |
| cancel order  | POST   [/api/v2/vapor/mov/merchant/build-cancel-order-tx](https://bcapi.bystack.com/api/v2/vapor/mov/merchant/build-cancel-order-tx) | POST   | cancel order          |
| Query Order   | POST  [/api/v2/vapor/account/list-orders](https://bcapi.bystack.com/api/v2/vapor/account/list-orders) | POST   | query order           |

more detail

* [Acquire Market Info](031exchange_info)<br>
* [Acquire Market Depth](032market_depth)<br>
* [Acquire Account Info](033get_account_info)<br>
* [Send Order](034send_order)<br>
* [Cancel Order](034cancel_order)<br>
* [Query Order](035query_order)<br>


**WebSocket API Introduction**

  Will be published later!

**Error Code**

* [Http Code Error](001http_code_error)<br>
* [Send Order Error](002send_order_error)<br>
  

**Updated Logs**

  No new updates now.


------

If any problems occur when using API, please contact us: support@8btc.com

