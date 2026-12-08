# Ethereum Attestation Service - Example

[![Docs](https://img.shields.io/badge/docs-%F0%9F%93%84-blue)](https://eas.eth.link)
[![Test](https://github.com/ethereum-attestation-service/eas-contracts-example/actions/workflows/ci.yml/badge.svg)](https://github.com/ethereum-attestation-service/eas-contracts-example/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/ethereum-attestation-service/eas-contracts-example?style=flat-square)](https://github.com/ethereum-attestation-service/eas-contracts-example/blob/master/LICENSE)


# Ethereum Attestation Service - Contracts Example

A Hardhat-based starter kit for building smart contracts that register schemas and make attestations using the Ethereum Attestation Service (EAS) protocol.

https://img.shields.io/badge/docs-%F0%9F%93%84-blue
https://img.shields.io/badge/License-MIT-yellow.svg

---

## 📖 Introduction

The Ethereum Attestation Service (EAS) is a public good for making attestations on‑chain or off‑chain. This repository provides a practical example of how to integrate EAS into your own smart‑contract project. It demonstrates:

· Registering a schema with SchemaRegistry.
· Creating attestations using the EAS contract.
· Extending functionality with custom resolver contracts.
· Writing tests with Hardhat and TypeChain.
· Managing multiple schemas in a single project.

Whether you are building a reputation system, a KYC solution, or any application that needs verifiable claims, this example gives you a solid foundation to start from.

---

### ✨ Features

· Ready‑to‑use Hardhat configuration – Solidity 0.8.26, optimizer enabled, TypeChain support.
· Dependency compiler – Automatically compiles the core EAS contracts (EAS.sol, SchemaRegistry.sol) from @ethereum-attestation-service/eas-contracts.
· Example resolver contracts – Shows how to enforce custom rules before an attestation is finalized.
· Comprehensive test suite – Written with Mocha/Chai and ethers v6.
· Linting & formatting – ESLint, Solhint, and Prettier pre‑configured.
· Multiple schema management – Illustrates how to handle several schemas in one project.
· CI workflow – GitHub Actions for automated testing.

---

#### 🛠 Tech Stack

Layer Technology
Smart Contracts Solidity 0.8.26
Development Environment Hardhat 2.22.13
Library @ethereum-attestation-service/eas-contracts ^1.7.1
Testing Mocha + Chai + ethers v6
Type Safety TypeChain (ethers-v6 target)
Package Manager pnpm (recommended)
Linting ESLint, Solhint
Formatting Prettier (with prettier-plugin-solidity)

---

##### 📋 Prerequisites

Before you begin, ensure you have the following installed:

· Node.js ≥ 20 (see .github/workflows for the exact version)
· pnpm – Fast, disk‑space‑efficient package manager.
    Install via npm install -g pnpm
· Git – To clone the repository.

---

###### 🚀 Installation

1. Clone the repository
   ```bash
   git clone https://github.com/GitDigital-Ethereum/eas-contracts-example.git
   cd eas-contracts-example
   ```
2. Install dependencies
   ```bash
   pnpm install
   ```
3. Compile the contracts
   ```bash
   pnpm compile
   ```
   This compiles both the example contracts and the imported EAS core contracts.

---

#### 🧪 Usage

Run Tests

```bash
pnpm test
```

Generate Coverage Report

```bash
pnpm test:coverage
```

Lint & Format

```bash
# Check Solidity and TypeScript linting
pnpm lint

# Format all files
pnpm format
```

Clean Build Artifacts

```bash
pnpm clean
```

Other Useful Scripts

Script Description
pnpm recompile Clean + compile
pnpm size Print contract sizes
pnpm flatten Flatten contracts for verification

---

##### 📂 Project Structure

```
eas-contracts-example/
├── .github/workflows/      # CI pipeline
├── components/             # Reusable TypeScript components (helpers, encoders)
├── contracts/              # Solidity source files
│   ├── (example contracts) # Resolver implementations, schema definitions
│   └── ...
├── test/                   # Hardhat test files (Mocha + Chai)
├── utils/                  # Utility scripts (deployment helpers, etc.)
├── .solcover.js            # Coverage configuration
├── .solhint.json           # Solhint rules
├── hardhat.config.ts       # Hardhat configuration
├── package.json            # Dependencies & scripts
├── pnpm-lock.yaml          # Lockfile
└── tsconfig.json           # TypeScript configuration
```

---

###### 📜 Smart Contracts

Core EAS Contracts (Imported)

The project uses hardhat-dependency-compiler to automatically compile the official EAS contracts:

· EAS.sol – The main attestation contract.
· SchemaRegistry.sol – Manages schema registration.

These are not modified in this repo; they are pulled from the @ethereum-attestation-service/eas-contracts package.

Example Contracts (This Repo)

· Resolver Contracts – Custom logic that runs before an attestation is accepted (e.g., AttesterResolver, RevocationResolver).
· Schema Definitions – Demonstrates how to register and use multiple schemas.

Refer to the contracts/ folder for the full list of example implementations.

---

### 🧪 Testing

Tests are located in the test/ directory and are written using Mocha and Chai with ethers v6. The test suite covers:

· Schema registration
· Attestation creation and revocation
· Resolver behavior (validation, custom rules)
· Multi‑schema scenarios

Run all tests with:

```bash
pnpm test
```

---

#### 🚢 Deployment

While this repository focuses on local development and testing, you can adapt the Hardhat configuration to deploy to any EVM‑compatible network. The hardhat.config.ts already includes a hardhat network with 20 funded accounts and unlimited contract size – ideal for local testing.

To deploy to a live network, add your network configuration and use a deployment script (e.g., with Hardhat Ignition or hardhat-deploy). The example contracts can serve as a template for your own deployment logic.

---

##### 🤝 Contributing

Contributions are welcome! If you find a bug or have an idea for improvement:

1. Fork the repository.
2. Create a feature branch (git checkout -b feature/amazing-feature).
3. Commit your changes (git commit -m 'Add amazing feature').
4. Push to the branch (git push origin feature/amazing-feature).
5. Open a Pull Request.

Please ensure your code passes linting and tests before submitting.

---

###### 📄 License

This project is licensed under the MIT License. See the LICENSE file for details.

---

###### 🙏 Acknowledgments

· The Ethereum Attestation Service team for building the core protocol.
· The original eas-contracts-example repository, which served as the foundation for this project.
· All contributors who have helped improve this example.

---

#### 📚 Resources

· Official EAS Documentation: https://docs.attest.org
· EAS Contracts Repository: https://github.com/ethereum-attestation-service/eas-contracts
· EAS SDK: https://github.com/ethereum-attestation-service/eas-sdk
· Hardhat Documentation: https://hardhat.org/docs