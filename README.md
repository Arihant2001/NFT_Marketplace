# NFT Marketplace

A full-stack NFT marketplace for discovering, listing, buying, and tracking ERC-721 digital collectibles across supported EVM-compatible networks.

![NFT Marketplace Preview](https://github.com/Arihant2001/NFT_Marketplace/blob/main/NFT_marketplace.gif)

## Overview

NFT Marketplace combines a React interface with Solidity smart contracts and Moralis Web3 services to simplify NFT trading.

Users can connect their wallets, browse NFT collections, view owned assets, approve and list NFTs for sale, purchase listed items, and monitor buyer and seller activity.

## Features

- MetaMask and WalletConnect authentication
- ERC-721 NFT collection browsing
- Wallet-based NFT balance retrieval
- NFT metadata and IPFS image resolution
- NFT approval and marketplace listing workflows
- Smart-contract-powered NFT purchases
- Buyer and seller transaction tracking
- Supported-chain and explorer integration
- Collection search and filtering
- Responsive Ant Design interface
- Success and error feedback through modal notifications

## Tech Stack

### Frontend

- React 17
- React Router
- Ant Design
- React Moralis
- WalletConnect
- Moralis Web3 API
- Web3.js

### Blockchain

- Solidity
- ERC-721
- OpenZeppelin
- ReentrancyGuard
- Truffle

### Data and Storage

- Moralis database
- IPFS
- NFT metadata APIs
- Blockchain event and transaction data

## How It Works

### Explore NFTs

The marketplace retrieves NFT collections and token metadata for the currently selected blockchain network.

### List an NFT

1. Connect a compatible Web3 wallet.
2. Open **Your Collection**.
3. Select an NFT to list.
4. Approve the marketplace contract to transfer the token.
5. Enter a price and confirm the listing transaction.

### Buy an NFT

1. Open **Explore Market**.
2. Select an available NFT.
3. Review the token information and price.
4. Confirm the purchase transaction in your wallet.

The marketplace contract transfers the listed NFT to the buyer and sends the payment to the seller.

### Track Transactions

The **Transactions** view displays relevant marketplace activity for the connected wallet, including:

- Purchase and sale status
- NFT collection and token details
- Transaction date
- Listing price
- Confirmation status

## Smart Contract

The marketplace contract in `src/contracts/marketplaceBoilerplate.sol` supports:

- Creating NFT listings
- Validating listing prices
- Transferring ERC-721 tokens into marketplace escrow
- Executing NFT purchases
- Preventing reentrancy attacks
- Retrieving unsold marketplace items
- Emitting listing and sale events

### Security Considerations

Before deploying to a production network:

- Add comprehensive Solidity tests.
- Audit the complete marketplace contract.
- Verify ERC-721 approval and transfer behavior.
- Validate price and decimal calculations.
- Use a production-ready reentrancy protection implementation.
- Protect against unauthorized listings and purchases.
- Test network switching and contract deployment addresses.

## Installation

### Prerequisites

- Node.js and npm
- MetaMask or another compatible Web3 wallet
- A Moralis application
- A deployed ERC-721 marketplace contract
- Access to a supported blockchain network

### Setup

```bash
git clone https://github.com/Arihant2001/NFT_Marketplace.git
cd NFT_Marketplace
npm install
```

Create an environment file:

```bash
cp .env.example .env
```

Add your Moralis credentials to `.env`:

```env
REACT_APP_MORALIS_APPLICATION_ID=your_application_id
REACT_APP_MORALIS_SERVER_URL=your_server_url
```

Start the development server:

```bash
npm start
```

Open `http://localhost:3000` in your browser.

### Smart Contract Configuration

Deploy `src/contracts/marketplaceBoilerplate.sol`, then add the deployed contract address and ABI to:

```text
src/providers/MoralisDappProvider/MoralisDappProvider.js
```

## Project Structure

```text
src/
├── components/        Marketplace, wallet, NFT, and transaction UI
├── contracts/         Marketplace Solidity contract and ABI assets
├── helpers/           Network and collection utilities
├── hooks/             Moralis, NFT, Web3, and API hooks
├── providers/         Application and wallet context providers
├── uikit/             Shared UI components
Truffle/               Truffle development configuration
public/                Static application assets
```

## Environment Variables

| Variable | Description |
|---|---|
| `REACT_APP_MORALIS_APPLICATION_ID` | Moralis application ID |
| `REACT_APP_MORALIS_SERVER_URL` | Moralis server URL |

## Available Scripts

| Command | Description |
|---|---|
| `npm start` | Start the React development server |
| `npm run build` | Create a production build |
| `npm test` | Run the test suite |
| `npm run devchain` | Start the local Truffle development chain |
| `npm run deploy` | Deploy the configured smart contract |
| `npm run watch:events` | Configure marketplace event watching |

## Future Improvements

- Add automated marketplace contract auditing
- Support direct ERC-721 minting
- Add NFT auctions and offer functionality
- Improve collection and marketplace search
- Add pagination and server-side metadata caching
- Support IPFS pinning and decentralized metadata storage
- Improve network-specific configuration and contract deployment
- Add user profiles and NFT favorites
