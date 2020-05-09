# Acquire Account Info V3 Version

* Request description: Acquire Account Info
* Request type: GET 
* Signature required: No
* Request Url:[https://bcapi.movapi.com/api/v3/vapor/account/get-balance](https://bcapi.movapi.com/api/v3/vapor/account/get-balance)  
* Request parameter: 

  | name | type | description |
  | :--- | :--- | :---|
  | address | string | the address id |
  
* Return value description: 

  | name | type | description |
  | :--- | :--- | :---|
  | asset | string | asset name |
  | balance | double | this assets's balance of the user |
  | available_balance | double | this assets's balance of the user |
  | total_received | double | the asset that has been received |
  | total_sent | double | the asset that has sent |
  | name | string | the asset name |
  | decimals | int | the decimal of the asset |
  | symbol | string | the symbol of the asset |
  | in_usd | double | the usd value of the asset |
  | in_cny | double | the cny value of the asset |
  | in_btc | double | the btc value of the asset |


* Example: 

```
# Request
POST https://bcapi.movapi.com/api/v3/vapor/account/get-balance

# Response
{
   "code":200,
   "msg":"",
   "result":{
      "data":{
         "address":"vp1qhg8qjtd5e3thlem569fmt8l8uc6xyd2nmsscks",
         "label":"",
         "balances":[
            {
               "asset":"ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff",
               "balance":"18.70282",
               "available_balance":"18.70282",
               "total_received":"3398.33793",
               "total_sent":"3379.63511",
               "name":"Bytom",
               "symbol":"BTM",
               "in_usd":"1.23",
               "in_cny":"8.70",
               "in_btc":"0.000132"
            },
            {
               "asset":"bda946b3110fa46fd94346ce3f05f0760f1b9de72e238835bc4d19f9d64f1742",
               "balance":"0",
               "available_balance":"0",
               "total_received":"0.01",
               "total_sent":"0.01",
               "name":"Bitcoin",
               "symbol":"BTC",
               "in_usd":"0.00",
               "in_cny":"0.00",
               "in_btc":"0.000000"
            },
            {
               "asset":"78de44ffa1bce37b757c9eae8925b5f199dc4621b412ef0f3f46168865284a93",
               "balance":"0",
               "available_balance":"0",
               "total_received":"0.1",
               "total_sent":"0.1",
               "name":"Ethereum",
               "symbol":"ETH",
               "in_usd":"0.00",
               "in_cny":"0.00",
               "in_btc":"0.000000"
            },
            {
               "asset":"184e1cc4ee4845023888810a79eed7a42c02c544cf2c61ceac05e176d575bd46",
               "balance":"0.185603",
               "available_balance":"0.185603",
               "total_received":"98.020768",
               "total_sent":"97.835165",
               "name":"USDT-ERC20",
               "symbol":"USDT",
               "in_usd":"0.19",
               "in_cny":"1.31",
               "in_btc":"0.000020"
            }
         ],
         "votes":[

         ]
      }
   }
}
```
