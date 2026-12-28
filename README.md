# NGO-BLOCKCHAIN-PROJECT

A donation platform for NGOs. NGOs create campaigns, donors give ETH through MetaMask, and campaign and donation records are also written to an Ethereum smart contract.

> **Status: local prototype.** It runs against a local blockchain and a local database, and it is not hardened for real donors or real money.

## Architecture

```mermaid
flowchart TB
    NGO["NGO"] --> UI["React app<br/>NGO, donor and admin pages"]
    DON["Donor"] --> UI
    UI -->|"HTTP, port 3001"| API["Express API"]
    API <--> DB[("MongoDB<br/>accounts, campaigns, balances")]
    UI -->|"Web3, port 7545"| SC["SimpleStorage contract<br/>campaign and donation records"]
    SC --- GAN["Local Ethereum chain<br/>Ganache"]
    UI -->|"donation in ETH"| MM["MetaMask"]
    MM --> NET["Network selected<br/>in the wallet"]

    classDef own fill:#dbeafe,stroke:#2563eb,color:#0f172a
    classDef other fill:#f1f5f9,stroke:#64748b,color:#0f172a
    class UI,API,SC own
    class NGO,DON,DB,GAN,MM,NET other
```

## What happens when someone donates

```mermaid
sequenceDiagram
    actor D as Donor
    participant UI as React app
    participant API as Express API
    participant SC as SimpleStorage
    participant MM as MetaMask
    D->>UI: Pick a campaign and an amount
    UI->>API: Add to the campaign balance
    API-->>UI: Saved in MongoDB
    UI->>SC: storeTransactionDetails
    UI->>MM: Request the ETH transfer
    MM->>D: Ask for approval
    D->>MM: Approve
    MM-->>UI: Transaction hash
```

The database and contract records are written before the transfer is approved, so a rejected transfer still leaves a record.

## Run it locally

You need Node.js, MongoDB running locally, [Ganache](https://archive.trufflesuite.com/ganache/) on port 7545, and the MetaMask browser extension.

1. Install packages and deploy the contract:

   ```bash
   npm install
   npx truffle migrate
   ```

2. Copy the deployed contract address into `contractAddress` in `src/components/NGODashboard/CreateCampaign/CreateCampaign.jsx` and `src/components/Metamask-gateway/MetaTransaction.jsx`.

3. Start the API:

   ```bash
   cd Backend
   npm install
   node index.js
   ```

4. In a second terminal, start the web app from the repository root:

   ```bash
   npm start
   ```

On Windows, `start.bat` starts the API and the web app together.

## Repository layout

| Path | Contents |
| --- | --- |
| `src/components` | React pages for NGOs, donors, and admins |
| `Backend/index.js` | Express API and MongoDB models |
| `contracts/SimpleStorage.sol` | Smart contract |
| `migrations` | Truffle deployment script |
| `Cert-Generator-master` | Donation certificate PDF generator |
| `feedback` | Standalone feedback page |
