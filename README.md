A fully functional ERC-20 token project deployed on the Sepolia testnet using Hardhat and OpenZeppelin. This repository contains the smart contract, deployment scripts, and configuration needed to compile, deploy, and verify an ERC-20 token.

Features

Standard ERC-20 functionality (transfer, approve, transferFrom, balanceOf, totalSupply)

Owner-only mint function

Compatible with MetaMask and Etherscan

Verified on Sepolia testnet

Getting Started

Clone the repository and install dependencies (npm install).

Set up environment variables in a .env file (RPC URL, deployer private key, Etherscan API key).

Compile with Hardhat (npx hardhat compile).

Deploy to Sepolia (npx hardhat run scripts/deploy.js --network sepolia).

Verify the contract on Etherscan (npx hardhat verify --network sepolia <CONTRACT_ADDRESS> <INITIAL_SUPPLY>).

This project is a great starting point for learning Ethereum development and creating custom ERC-20 tokens.
