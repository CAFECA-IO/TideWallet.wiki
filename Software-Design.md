# Diagrams
- Use Case Diagram:

  - To demonstrate the different ways that a user might interact with the TideWallet app. To depicts a high-level overview of the relationship between use cases, actors, and systems.

- Activity Diagram of Behavior Diagram:

  - To portrays the control flow from a start point to a finish point showing the various decision paths that exist while the activity is being executed. we use different Activity Diagrams to explain how the different behavior in TideWallet change states.

  - main behavior:
      - [3h][9/9] user register and authenticate
      - [3h] transfer funds of each account
      - [3h] receive funds of each account
      - [3h] remote backup credential data

  - (次要行為):
      - [1.5h] switch fiat
      - [1.5h] toggle available token to account list

- Sequence Diagrams of Interaction Diagrams:
  - [3h] create user key
  - [3h] To describe the message flow in the system, specially the mechanism of syncing data in TideWallet service.   
  - [3h] ? Different Transaction Object use in TideWallet(DFD)

- Structure Diagrams:

  - [6h] ? To demonstrate the relationship of serviceBase, serviceBaseDecoration, service (account/ transaction)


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