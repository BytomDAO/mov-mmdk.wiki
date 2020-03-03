# MOV Trading API Introduction

### Introduction

Welcome to the MOV API.  Please check this document periodically for latest updates.
MOV offers powerful APIs for you to integrate into your applications. 
The Spot APIs require authentication with an API key which allows you to:
- place and cancel orders
- enquire order status and account info

### HTTP API Introduction

**Terms of use**

1. All requests based on the Http protocol .
2. All input and output data are in JSON format.
3. Visit Root URL: http://52.82.122.197:3000
4. Install pybtm first, pip3 install pybtm
5. Signature is required for trading API related interfaces. The signature data is placed in the authorization header of the HTTP header and authorization is the signature result string. No signature is required for market API related interfaces.
6. **Rate limit: Now are no limited!**

[More detail of API Invocation Instruction](012security_authorization)<br>

**Common API**
  [Error code](001error_code)<br>

**Spot API**
* [Acquire Market Info](031exchange_info)<br>
* [Acquire Market Depth](032market_depth)<br>
* [Acquire User Balance](033get_account_info)<br>
* [Send Order](034send_order)<br>
* [Cancel Order](034cancel_order)<br>
* [Query Order](035query_order)<br>

**WebSocket API Introduction**
  Will be published later!

**Updated Logs**
  No new updates now.


------

If any problems occur when using API, please contact us: support@8btc.com

