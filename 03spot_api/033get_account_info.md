# Acquire Account Info V2 Version

* Request description: Acquire Account Info
* Request type: GET 
* Signature required: No
* Request Url:[https://bcapi.blockmeta.com/api/v2/vapor/account/list-addresses](https://bcapi.blockmeta.com/api/v2/vapor/account/list-addresses)  
* Request parameter: 

  | name | type | description |
  | :--- | :--- | :---|
  | guid | string | the account id |
  
* Return value description: 

  | name | type | description |
  | :--- | :--- | :---|
  | asset | string | asset name |
  | balance | double | this assets's balance of the user |
  | total_received | double | the asset that has been received |
  | total_sent | double | the asset that has sent |
  | decimals | int | the decimal of the asset |
  | alias | string | the alias of the asset |
  | icon | string | the icon address of the asset |
  | in_usd | double | the usd value of the asset |
  | in_cny | double | the cny value of the asset |
  | in_btc | double | the btc value of the asset |


* Example: 

```
# Request
POST https://bcapi.blockmeta.com/api/v2/vapor/account/list-addresses

# Response

{
  'code': 200,
  'msg': '',
  'result': {
    '_links': {},
    'data': [{
      'guid': '80f95d4c-65e0-4706-83d6-96e3184dddf7',
      'address': 'tp1qf8uuksj3v03y0y0nn6gcnfl0xyn2pls2zzy8pz',
      'label': '',
      'balances': [{
        'asset': '4483893ef7d9aac788c0e9e49a12398c1d35a2172adb1c8dc551fd169a6f5703',
        'balance': '837930699305144',
        'total_received': '287423375433917115',
        'total_sent': '286585444734611971',
        'decimals': 8,
        'alias': 'USDT',
        'icon': 'https://cdn.bystack.com/bystack/logo/usdt.png',
        'name': 'USDT',
        'symbol': 'USDT',
        'in_usd': '8386010.44',
        'in_cny': '58418014.56',
        'in_btc': '1116.207485'
      }, {
        'asset': 'a0889e1080999e59ed552865a1d3ee677202796222141ccc3552041708aad76c',
        'balance': '999975386421746',
        'total_received': '1116214224575097',
        'total_sent': '116238838153351',
        'decimals': 8,
        'alias': 'ETH',
        'icon': 'https://cdn.bystack.com/bystack/logo/eth.png',
        'name': 'ETH',
        'symbol': 'ETH',
        'in_usd': '1700558142.15',
        'in_cny': '11495773040.93',
        'in_btc': '191095.296345'
      }, {
        'asset': 'd50a426bdaaf1458d161aba4d8c3ebdd095eac7e1bbeb4a0252a3737ccf2d492',
        'balance': '999996996027145',
        'total_received': '1112011071179899',
        'total_sent': '112014075152754',
        'decimals': 8,
        'alias': 'BTC',
        'icon': 'https://cdn.bystack.com/bystack/logo/btc.png',
        'name': 'BTC',
        'symbol': 'BTC',
        'in_usd': '88970732733.53',
        'in_cny': '601442153278.67',
        'in_btc': '9999969.960271'
      }, {
        'asset': 'ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff',
        'balance': '9924695862436020',
        'total_received': '14635989242472640',
        'total_sent': '4711293380036620',
        'decimals': 8,
        'alias': 'BTM',
        'icon': 'https://cdn.bystack.com/bystack/logo/btm.png',
        'name': 'BTM',
        'symbol': 'BTM',
        'in_usd': '8674184.18',
        'in_cny': '58637485.08',
        'in_btc': '973.612664'
      }],
      'votes': []
    }],
    'limit': 10,
    'start': 0
  }
}

```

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
