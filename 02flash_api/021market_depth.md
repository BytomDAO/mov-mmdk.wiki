# Acquire Market Depth

* Request description: acquire market depth
* Request type: GET 
* Signature required: No
* Request Url:[http://flashswap.bystack.com/api/v2/vapor/mov/market/depth?symbol=BTC/USDT](http://flashswap.bystack.com/api/v2/vapor/mov/market/depth?symbol=BTC/USDT)  
* Request parameter: 

  | name | type | description|
  | :--- | :--- | :---|
  | symbol | string | coin pair name|

* Return value description: 

  | name | type | description |
  | :--- | :--- | :--- |
  | symbol | string | coin pair name |
  | bids | array | the array of the price,volume |
  | asks | array | the array of the price,volume |

* Example: 

```
# Request
GET http://flashswap.bystack.com/api/v2/vapor/mov/market/depth?symbol=BTC/USDT


# Response
{
    "code": 200,
    "msg": "",
    "result": {
        "data": {
            "symbol": "BTM/USDT",
            "fee_rate": "0.003000",
            "asks": [
                [
                    "0.0575",
                    "9379.88"
                ],
                [
                    "0.0576",
                    "160.46"
                ]
            ],
            "bids": [
                [
                    "0.0564",
                    "16300.50"
                ],
                [
                    "0.0563",
                    "4375.22"
                ]
            ]
        }
    }
}

```