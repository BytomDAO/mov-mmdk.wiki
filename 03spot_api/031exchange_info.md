# Acquire Market Info

* Request description: acquire exchange info
* Request type: GET 
* Signature required: No
* Request Url:[https://bcapi.bystack.com/api/spot/v1/exchange_info](https://bcapi.bystack.com/api/spot/v1/exchange_info)  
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
GET https://bcapi.bystack.com/api/spot/v1/exchange_info
# Response
{
	'code': 200,
	'msg': '',
	'result': {
		'data': [{
			'base_currency': 'ETH',
			'quote_currency': 'BTC',
			'price_decimal': 6,
			'amount_decimal': 4,
			'base_asset': {
				'asset_id': 'a0889e1080999e59ed552865a1d3ee677202796222141ccc3552041708aad76c',
				'icon': 'https://cdn.bystack.com/bystack/logo/eth.png'
			},
			'quote_asset': {
				'asset_id': 'd50a426bdaaf1458d161aba4d8c3ebdd095eac7e1bbeb4a0252a3737ccf2d492',
				'icon': 'https://cdn.bystack.com/bystack/logo/btc.png'
			}
		}, {
			'base_currency': 'BTC',
			'quote_currency': 'USDT',
			'price_decimal': 2,
			'amount_decimal': 6,
			'base_asset': {
				'asset_id': 'd50a426bdaaf1458d161aba4d8c3ebdd095eac7e1bbeb4a0252a3737ccf2d492',
				'icon': 'https://cdn.bystack.com/bystack/logo/btc.png'
			},
			'quote_asset': {
				'asset_id': '4483893ef7d9aac788c0e9e49a12398c1d35a2172adb1c8dc551fd169a6f5703',
				'icon': 'https://cdn.bystack.com/bystack/logo/usdt.png'
			}
		}, {
			'base_currency': 'BTM',
			'quote_currency': 'BTC',
			'price_decimal': 8,
			'amount_decimal': 2,
			'base_asset': {
				'asset_id': 'ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff',
				'icon': 'https://cdn.bystack.com/bystack/logo/btm.png'
			},
			'quote_asset': {
				'asset_id': 'd50a426bdaaf1458d161aba4d8c3ebdd095eac7e1bbeb4a0252a3737ccf2d492',
				'icon': 'https://cdn.bystack.com/bystack/logo/btc.png'
			}
		}, {
			'base_currency': 'ETH',
			'quote_currency': 'USDT',
			'price_decimal': 2,
			'amount_decimal': 4,
			'base_asset': {
				'asset_id': 'a0889e1080999e59ed552865a1d3ee677202796222141ccc3552041708aad76c',
				'icon': 'https://cdn.bystack.com/bystack/logo/eth.png'
			},
			'quote_asset': {
				'asset_id': '4483893ef7d9aac788c0e9e49a12398c1d35a2172adb1c8dc551fd169a6f5703',
				'icon': 'https://cdn.bystack.com/bystack/logo/usdt.png'
			}
		}, {
			'base_currency': 'BTM',
			'quote_currency': 'ETH',
			'price_decimal': 8,
			'amount_decimal': 2,
			'base_asset': {
				'asset_id': 'ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff',
				'icon': 'https://cdn.bystack.com/bystack/logo/btm.png'
			},
			'quote_asset': {
				'asset_id': 'a0889e1080999e59ed552865a1d3ee677202796222141ccc3552041708aad76c',
				'icon': 'https://cdn.bystack.com/bystack/logo/eth.png'
			}
		}, {
			'base_currency': 'BTM',
			'quote_currency': 'USDT',
			'price_decimal': 4,
			'amount_decimal': 2,
			'base_asset': {
				'asset_id': 'ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff',
				'icon': 'https://cdn.bystack.com/bystack/logo/btm.png'
			},
			'quote_asset': {
				'asset_id': '4483893ef7d9aac788c0e9e49a12398c1d35a2172adb1c8dc551fd169a6f5703',
				'icon': 'https://cdn.bystack.com/bystack/logo/usdt.png'
			}
		}]
	}
}
```