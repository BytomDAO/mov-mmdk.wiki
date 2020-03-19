# API Invocation Instruction
1. All requests based on the Http protocol .
2. All input and output data are in JSON format.
3. Visit Root URL: http://52.82.122.197:3000
4. Install pybtm first, pip3 install pybtm
5. Signature is required for trading API related interfaces. The signature data is placed in the authorization header of the HTTP header and authorization is the signature result string. No signature is required for market API related interfaces.
6. **Rate limit: Now are no limited!**

## Acquire guid and secret\_key

Sign in to [Bycoin] before invoking API and get Acquire Mnemonic Word in **Account** &gt; **API**.

Then you use mov_sdk's get_guid_using_public_key function to get guid and secret_key! It will be very safe because secret_key only used by local lib(pybtm). Only use public key to get guid.

> guid: the user's id 
> 
> secret\_key: the secret\_key to sign the transcation.


**Note: guid/secret\_key is equivalent to your account/password. For your asset security, please keep it safe and change it regularly. Once lost, please create one new account!.**

## 1.Examples

Request parameters should include guid and all parameters need to be signed.

E.g. Relevant parameters of a request are as follows: 

_POST_:

Example1 send_order:

when you are creating one new order, you should send build information to server,

such as 

```
{
  'guid': '80f95d4c-65e0-4706-83d6-96e3184dddf7',
  'price': '6100',
  'amount': '0.01',
  'side': 'buy',
  'symbol': 'BTC/USDT'
}
```

When server gets it , then server will return some chain info to user, which includes 
"derivation_path" , "sign_data",  "raw_transaction", "signing_instructions"
These strings are used to sign the transcation.

The process is below:

```
raw_transaction = data["result"]["data"]["raw_transaction"]
signing_instructions = data["result"]["data"]["signing_instructions"]

arr = []
for signing in signing_instructions:
    derivation_path = signing["derivation_path"]
    sign_data = signing["sign_data"]
    new_secret_key = key.get_child_xprv(self.secret_key, derivation_path)
    sign_data = [key.xprv_sign(new_secret_key, s) for s in sign_data]
    arr.append(sign_data)

params = {
    "guid": self.guid,
    "raw_transaction": raw_transaction,
    "signatures": arr,
    "client_id": "123"
}
```

Then we sent params to the submit address , to real send order.

Finally, we get the server response:

```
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
You can see that, your order is directly on the chain, the transcation has is 665e657f91f2afe3c676bf94decb1f4062bd76030e2a9d2967193c3267582848.
The id of the order is 711076, the information which user give is "123"(client_id).


