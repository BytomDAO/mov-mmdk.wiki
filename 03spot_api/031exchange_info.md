# Acquire Market Info

* Request description: acquire exchange info
* Request type: GET 
* Signature required: No
* Request Url:[https://bcapi.blockmeta.com/api/v2/vapor/mov/common/symbols](https://bcapi.blockmeta.com/api/v2/vapor/mov/common/symbols)  
* Request parameter: 

  | name | type | description |
  | :--- | :--- | :--- |

  
* Return value description: 

  | name | type | description |
  | :--- | :--- | :--- |
  | base_currency | string | coin name|
  | quote_currency | string | coin name|
  | price_decimal | string | the mininum display price num|
  | amount_decimal | string | the mininum display amount num|
  | base_asset | dict | the info of the base_asset|
  | quote_asset | string | the info of the quote_asset|

* Example: 

```
# Request
GET https://bcapi.blockmeta.com/api/v2/vapor/mov/common/symbols
# Response
{
    "code": 200,
    "msg": "",
    "result": {
        "data": [
            {
                "base_currency": "BTM",
                "quote_currency": "USDT",
                "price_decimal": 4,
                "amount_decimal": 2,
                "base_asset": {
                    "asset_id": "ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff",
                    "icon": "https://cdn.bystack.com/bystack/logo/btm_vapor.png",
                    "decimals": 8
                },
                "quote_asset": {
                    "asset_id": "184e1cc4ee4845023888810a79eed7a42c02c544cf2c61ceac05e176d575bd46",
                    "icon": "https://cdn.bystack.com/bystack/logo/usdt_vapor.png",
                    "decimals": 6
                }
            },
            {
                "base_currency": "ETH",
                "quote_currency": "USDT",
                "price_decimal": 2,
                "amount_decimal": 4,
                "base_asset": {
                    "asset_id": "78de44ffa1bce37b757c9eae8925b5f199dc4621b412ef0f3f46168865284a93",
                    "icon": "https://cdn.bystack.com/bystack/logo/eth_vapor.png",
                    "decimals": 9
                },
                "quote_asset": {
                    "asset_id": "184e1cc4ee4845023888810a79eed7a42c02c544cf2c61ceac05e176d575bd46",
                    "icon": "https://cdn.bystack.com/bystack/logo/usdt_vapor.png",
                    "decimals": 6
                }
            },
            {
                "base_currency": "BTM",
                "quote_currency": "ETH",
                "price_decimal": 8,
                "amount_decimal": 2,
                "base_asset": {
                    "asset_id": "ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff",
                    "icon": "https://cdn.bystack.com/bystack/logo/btm_vapor.png",
                    "decimals": 8
                },
                "quote_asset": {
                    "asset_id": "78de44ffa1bce37b757c9eae8925b5f199dc4621b412ef0f3f46168865284a93",
                    "icon": "https://cdn.bystack.com/bystack/logo/eth_vapor.png",
                    "decimals": 9
                }
            }
        ]
    }
}
```