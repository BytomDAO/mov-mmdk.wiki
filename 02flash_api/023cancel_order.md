# Cancel Order

* Request description: cancel order
* Request type: POST 
* Signature required: Yes
* First do:
* Request Url:[http://52.82.22.99:1096/api/v1/place-order](http://52.82.122.197:3000/api/v2/vapor/mov/merchant/build-cancel-order-tx)  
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
POST http://52.82.22.99:1096/api/v1/place-order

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