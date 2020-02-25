# Send Order

* Request description: send order
* Request type: POST 
* Signature required: Yes
* First do:
* Request Url:[http://52.82.122.197:3000/api/v2/vapor/mov/merchant/build-place-order-tx](http://52.82.122.197:3000/api/v2/vapor/mov/merchant/build-place-order-tx)  
* Request parameter: 

  | name | type | description|
  | :--- | :--- | :---|
  | guid | string | the account id|
  | price | string | the string of the price|
  | amount | string | the string of the amount|
  | side | string | buy / sell|
  | symbol | string | BTC / USDT|
  
* Return value description: 

  | name | type | description|
  | :--- | :--- | :---|
  | hash | string | the hash of the transaction |
  | status_fail | bool | not important |
  | size | int | not important  |
  | submission_timestamp | int | the timestamp that when submit |
  | inputs | array | the array of the script data , as the input |
  | outputs | array | the array of the script data , as the output |
  | fee | int | the cost fee |
  | balances | array | the balance information |
  | types | array | not important  |
  | raw_transaction | string | the trade record which should be sign |
  | signing_instructions | array | the instructions that need for signing |


* Then do:

* Request Url:[http://52.82.122.197:3000/api/v2/vapor/mov/merchant/submit-place-order-tx](http://52.82.122.197:3000/api/v2/vapor/mov/merchant/submit-place-order-tx) 

* Request parameter: 

  | name | type  | description |
  | :--- | :--- | :---|
  | guid | string | the account id |
  | raw_transaction | string | the account id |
  | signatures | array | the array of the sinature data |
  
* Return value description: 

  | name | type | description |
  | :--- | :--- | :---|
  | transaction_hash | string | the hash of the transaction |
  | order_id | double | this assets's balance of the user |


* Example: 

```
# Request
First you should build the cancel order

{
  'guid': '80f95d4c-65e0-4706-83d6-96e3184dddf7',
  'price': '6100',
  'amount': '0.01',
  'side': 'buy',
  'symbol': 'BTC/USDT'
}

POST http://52.82.122.197:3000/api/v2/vapor/mov/merchant/build-cancel-order-tx


# Response

{
  'code': 200,
  'msg': '',
  'result': {
    'data': {
      'tx': {
        'hash': 'e0b8c28b7d3c25f1541db1428fabec14b164ff23abfc00fa84e5b10e8bf84f81',
        'status_fail': False,
        'size': 245,
        'submission_timestamp': 0,
        'memo': '',
        'inputs': [{
          'script': '00204483893ef7d9aac788c0e9e49a12398c1d35a2172adb1c8dc551fd169a6f57030325790d016416001449f9cb425163e24791f39e9189a7ef3126a0fe0a2066fb66a351b651ad70de9bdb1cafa3c95c10fc28d19d627cc3c3e34c090eb435',
          'address': 'smart contract',
          'asset': 'd50a426bdaaf1458d161aba4d8c3ebdd095eac7e1bbeb4a0252a3737ccf2d492',
          'amount': 264389400,
          'type': 'spend'
        }],
        'outputs': [{
          'utxo_id': '43986762af30a808d1e36900835acc726e3ad42bf2a7ad670d866b58381dc690',
          'script': '001449f9cb425163e24791f39e9189a7ef3126a0fe0a',
          'address': 'tp1qf8uuksj3v03y0y0nn6gcnfl0xyn2pls2zzy8pz',
          'asset': 'd50a426bdaaf1458d161aba4d8c3ebdd095eac7e1bbeb4a0252a3737ccf2d492',
          'amount': 264389400,
          'type': 'control'
        }],
        'fee': 0,
        'balances': [{
          'asset': 'd50a426bdaaf1458d161aba4d8c3ebdd095eac7e1bbeb4a0252a3737ccf2d492',
          'amount': '264389400'
        }],
        'types': ['ordinary']
      },
      'raw_transaction': '0701000101aa0101a70195555343f37e792c689102aa4ca43ae880ef98666c3fb87270a60954b2c93f68d50a426bdaaf1458d161aba4d8c3ebdd095eac7e1bbeb4a0252a3737ccf2d4929886897e00016000204483893ef7d9aac788c0e9e49a12398c1d35a2172adb1c8dc551fd169a6f57030325790d016416001449f9cb425163e24791f39e9189a7ef3126a0fe0a2066fb66a351b651ad70de9bdb1cafa3c95c10fc28d19d627cc3c3e34c090eb435010001013e003cd50a426bdaaf1458d161aba4d8c3ebdd095eac7e1bbeb4a0252a3737ccf2d4929886897e0116001449f9cb425163e24791f39e9189a7ef3126a0fe0a00',
      'signing_instructions': [{
        'derivation_path': ['2c000000', '99000000', '01000000', '00000000', '01000000'],
        'sign_data': ['4560b3cc518fadba09cc7764f370278285025fe6fa76a05dcef5674e122bdc49']
      }],
      'fee': 0
    }
  }
}
```

Then you should cancel the cancel order

You should use secret_key to encode such data

```
send data such as:

{
  'guid': '80f95d4c-65e0-4706-83d6-96e3184dddf7',
  'raw_transaction': '0701000101aa0101a701298c6ec482ccbab07427361741de38005a166affdab94fa9a1ceff77ba48b749d50a426bdaaf1458d161aba4d8c3ebdd095eac7e1bbeb4a0252a3737ccf2d492e080a57b00016000204483893ef7d9aac788c0e9e49a12398c1d35a2172adb1c8dc551fd169a6f570303e5b102011416001449f9cb425163e24791f39e9189a7ef3126a0fe0a2066fb66a351b651ad70de9bdb1cafa3c95c10fc28d19d627cc3c3e34c090eb435010001013e003cd50a426bdaaf1458d161aba4d8c3ebdd095eac7e1bbeb4a0252a3737ccf2d492e080a57b0116001449f9cb425163e24791f39e9189a7ef3126a0fe0a00',
  'signatures': [
    ['e94004a6f532bc6cff0b2f2ad83dc478b8e0187ec6bddd6b4c1fd2e22f275e64f848bdb106763c22df41882d6fbbbbfe50f5cbd0630c10e7bea3831a230ba40b']
  ],
  'client_id': '123'
}

POST http://52.82.122.197:3000/api/v2/vapor/mov/merchant/submit-cancel-order-tx


# Response

{
  'code': 200,
  'msg': '',
  'result': {
    'data': {
      'transaction_hash': '665e657f91f2afe3c676bf94decb1f4062bd76030e2a9d2967193c3267582848',
      'orders': [{
        'order_id': 711076,
        'client_id': '123'
      }]
    }
  }
}

```