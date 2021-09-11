# Diagrams
- Use Case Diagram:

  - To demonstrate the different ways that a user might interact with the TideWallet app. To depicts a high-level overview of the relationship between use cases, actors, and systems.

- Activity Diagram of Behavior Diagram:

  - To portrays the control flow from a start point to a finish point showing the various decision paths that exist while the activity is being executed. we use different Activity Diagrams to explain how the different behavior in TideWallet change states.

  - main behavior:
      - user register and authenticate
      - transfer funds of each account
      - receive funds of each account
      - remote backup credential data

  - (次要行為):
      - switch fiat
      - toggle available token to account list

- Sequence Diagrams of Interaction Diagrams:
  - create user key
  - Transaction mechanism
  - mechanism of syncing data in TideWallet service.   
 

- Structure Diagrams:
  - ? To demonstrate the relationship of serviceBase, serviceBaseDecoration, service (account/ transaction)
  - ? Different Transaction Object use in TideWallet(DFD)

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