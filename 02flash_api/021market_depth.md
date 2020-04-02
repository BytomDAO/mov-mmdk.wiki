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
GET http://flashswap.bystack.com/api/v1/market-depth?symbol=BTM/USDT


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
                    "0.0579",
                    "6188.49"
                ],
                [
                    "0.0580",
                    "160.46"
                ]
            ],
            "bids": [
                [
                    "0.0566",
                    "20918.72"
                ],
                [
                    "0.0565",
                    "4352.27"
                ]
            ]
        }
    }
}

```