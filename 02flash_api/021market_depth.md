# Acquire Market Depth

* Request description: acquire market depth
* Request type: GET 
* Signature required: No
* Request Url:[http://52.82.22.99:1096/api/v1/market-depth?symbol=BTC/USDT](http://52.82.22.99:1096/api/v1/market-depth?symbol=BTC/USDT)  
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
GET http://52.82.122.197:3000/api/v2/vapor/mov/market/depth?symbol=BTM/USDT&depth=5&decimal=5


# Response
{
  "code": 200,
  "msg": "",
  "result": {
    "data": {
      "symbol": "BTC/USDT",
      "asks": [
        ["8829.77", "0.043849"],
        ["8829.78", "2.643894"],
        ["8829.79", "2.643894"],
        ["8829.80", "2.643894"],
        ["8829.81", "2.643894"]
      ],
      "bids": [
        ["8155.00", "0.001100"],
        ["8100.00", "0.030000"],
        ["8000.00", "0.002000"],
        ["7783.02", "2.408383"],
        ["7783.00", "2.502442"]
      ]
    }
  }
}

```