# API v1
```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Human-readable medium",
  "payload": {}
}
```

## Basic
List Support Blockchain
-> [ { network id, name } ]

Register Extended Public Key
Extended Public Key -> Keychain ID

Update Extended Public Key Used Path (change, keyindex)


## Bitcoin Based
Keychain Property
Network ID, Keychain ID, timestamp -> Balance, UTXO

confirmed transaction
Network ID, Keychain ID, timestamp -> transaction list

unconfirmed transaction
Network ID, Keychain ID, timestamp -> transaction list

transaction detail
Network ID, Transaction ID -> transaction detail

get fee
Network ID, Network id -> fee [ low, medium, high ]

verify transaction
Network ID, raw transaction -> (verification)

publish transaction
Network ID, raw transaction -> (publish) transaction id

## Etherereum Based
Keychain Property
Network ID, Keycnain ID -> Balance, Token Balance

confirmed transaction
Network ID, Keychain ID, timestamp -> transaction list

unconfirmed transaction
Network ID, Keychain ID, timestamp -> transaction list

transaction detail
Network ID, transaction id -> transaction detail

token list
Network ID -> [ { token address, symbol, icon } ]

token detail
Network ID, token address -> { token address, symbol, icon, name, decimal, total supply, description }

get Token transaction
Network ID, Keychain id, token address -> token transaction

get Token pending
Network ID, Keychain id, token address  -> token transaction

nonce
Network ID, Keychain ID -> nonce

get fee (gas price)
Network ID -> fee [ low, medium, high ]

get gas limit (token transaction)
Network ID, from, to, token address, amount -> estimate gas

get gas limit (estimate gas)
Network ID, from, to, amount, data -> estimate gas

verify transaction
Network ID, raw transaction -> (verification)

publish transaction
Network ID, raw transaction -> (publish) transaction id

## Ripple Based
Keychain Property
Network ID, Keycnain ID -> Balance, Token Balance

confirmed transaction
Network ID, Keychain ID, timestamp -> transaction list

unconfirmed transaction
Network ID, Keychain ID, timestamp -> transaction list

transaction detail
Network ID, transaction id -> transaction detail

token list
Network ID -> [ { token address, symbol, icon } ]

token detail
Network ID, token address -> { token address, symbol, icon, name, decimal, total supply, description }

get Token transaction
Network ID, Keychain id, token address -> token transaction

get Token pending
Network ID, Keychain id, token address  -> token transaction

get fee (gas price)
Network ID -> fee [ low, medium, high ]

verify transaction
Network ID, raw transaction -> (verification)

publish transaction
Network ID, raw transaction -> (publish) transaction id



## Filecoin Based