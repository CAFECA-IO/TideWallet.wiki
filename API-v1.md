# API v1
1. [List Supported Blockchains](#List-Supported-Blockchains)
2. [Get Blockchains Detail](#Get-Blockchains-Detail)
3. [List Supported Currency](#Get-Currency-Detail)
4. [Get Currency Detail](#List-Supported-Blockchains)
5. [Wallet Register](#Wallet-Register)
6. [Key Index Register](#Key-Index-Register)
7. [Get Wallet Detail](#Get-Wallet-Detail)
8. [List Supported Blockchains](#List-Supported-Blockchains)
9. [List Supported Blockchains](#List-Supported-Blockchains)
10. [List Supported Blockchains](#List-Supported-Blockchains)
11. [List Supported Blockchains](#List-Supported-Blockchains)
12. [List Supported Blockchains](#List-Supported-Blockchains)
13. [List Supported Blockchains](#List-Supported-Blockchains)
14. [List Supported Blockchains](#List-Supported-Blockchains)
15. [List Supported Blockchains](#List-Supported-Blockchains)
16. [List Supported Blockchains](#List-Supported-Blockchains)

## Request Format
- HEADERS:
```json
```

- BODY
```json
```

## Response Format
- HEADERS:
```json
```

- BODY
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
### List Supported Blockchains
- PATH: /api/v1/blockchain
- BODY:
```json
(empty)
```
- RESPONSE:
```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "List Supported Blockchains",
  "payload": [
    {
      "blockchain_id": "80000000",
      "name": "Bitcoin",
      "coin_type": 0,
      "network_id": 0,
      "publish": true
    },
    {
      "blockchain_id": "80000001",
      "name": "Bitcoin Testnet",
      "coinType": 1,
      "network_id": 0,
      "publish": false
    },
    {
      "blockchain_id": "80000060",
      "name": "Ethereum",
      "coinType": 60,
      "network_id": 0,
      "publish": true
    },
    {
      "blockchain_id": "80000603",
      "name": "Ropsten",
      "coinType": 603,
      "network_id": 3,
      "publish": true
    },
    {
      "blockchain_id": "80003324",
      "name": "Cafeca",
      "coinType": 3324,
      "network_id": 0,
      "publish": true
    }
  ]
}
```

### Get Blockchain Detail
- PATH: /api/v1/blockchain
- BODY:
```json
```
- RESPONSE:
```json
```

### List Supported Tokens
- PATH: /api/v1/blockchain/{blockchain_id}/token

### List Supported Currencies
- PATH: /api/v1/currency
- BODY:
```json
(empty)
```
- RESPONSE:
```json
{
  "powerby": "TideWallet API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "List Supported Currencies",
  "payload": [
    {
      "currency_id": 
    }
  ]
}
```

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