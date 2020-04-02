# Cancel Order

* Request description: cancel order
* Request type: POST 
* Signature required: Yes
* Request Url:[http://127.0.0.1:1024/api/v1/cancel-order](http://52.82.122.197:3000/api/v2/vapor/mov/merchant/build-cancel-order-tx)  
* Request parameter: 

  | name | type | description |
  | :--- | :--- | :---|
  | symbol | string | the account id |
  | side | string | buy/sell |

* Return value description: 

  | name | type | description |
  | :--- | :--- | :---|
  | code | int | status_code, 200 is right |
  | msg | string | the response msg |
  | result | json | the json msg |


* Example: 

```
# Request
POST http://127.0.0.1:1024/api/v1/cancel-order

{
  'symbol': 'BTC/USDT',
  'side': "buy"
}


# Response

{
  "code": 200,
  "msg": "",
  "result": {
    "data": ""
  }
}
```