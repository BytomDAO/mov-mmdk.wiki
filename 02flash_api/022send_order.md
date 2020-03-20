# Send Order

* Request description: send order
* Request type: POST 
* Signature required: Yes
* First do:
* Request Url:[http://52.82.22.99:1096/api/v1/place-order](http://52.82.22.99:1096/api/v1/place-order)  
* Request parameter: 

  | name | type | description|
  | :--- | :--- | :---|
  | price | string | the string of the price|
  | amount | string | the string of the amount|
  | side | string | buy / sell|
  | symbol | string | BTC / USDT|
  
* Return value description: 

  | name | type | description|
  | :--- | :--- | :---|
  | code | int | status_code, 200 is right |
  | msg | string | the response msg |
  | result | json | the json msg |
  



* Example: 

```
# Request
POST http://52.82.22.99:1096/api/v1/place-order

{
  'price': '6100',
  'amount': '0.01',
  'side': 'buy',
  'symbol': 'BTC/USDT'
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