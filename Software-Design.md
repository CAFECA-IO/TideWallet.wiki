# TideWallet Software Design
- UI Layer
- Business Layer
- Persistance Layer
- Data Layer

## UI Layer
> read business states and listen business event and dispatch business event
- debug layer
- interaction layer
- transition layer
- control layer
  - header
  - menu
  - footer
- main screen
- secondary screen
- background

## Business Layer
> trigger persistence action
### states
### events

## Persistence Layer
> read/write business states and dispatch business event and control
Rxdart: create messenger in core/account dart, set listener inside bloc(accoutlistbloc, accountdetailbloc, transactionbloc, trananstiondetailbloc)
### TideWallet
- action
### TideWalletConnector
- action
### TideWalletCore
- action
### Mobile
- action

## Data Layer
> read/write database and read/write api
### DAO
### Table