# Acquire Account Info

* Request description: Acquire Account Info
* Request type: POST 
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