# CodeAlpha Blockchain Development Internship

This repository contains the complete set of smart contracts developed during my Blockchain Development Virtual Internship at CodeAlpha. All contracts are written in Solidity, compiled using version `^0.8.20`, and rigorously tested within the Remix IDE environment.

---

## 📂 Project Structure & Tasks Implemented

### 🔹 Task 1: Simple Storage Smart Contract (`/Task1_SimpleStorage`)
* **Description:** A foundational contract that manages persistent on-chain state data. 
* **Key Features:** Implements safe state manipulation variables via explicit `increment()` and `decrement()` mutator functions.

### 🔹 Task 2: Multi-Send Smart Contract (`/Task2_MultiSend`)
* **Description:** An optimization solution designed for batch-processing native Ether transfers to save gas fees.
* **Key Features:** Accepts an array of recipient wallet addresses, dynamically cuts an incoming payable Ether balance into equal splits, and safely forwards funds using low-level `.call` operations while protecting against transaction failure loops.

### 🔹 Task 3: Polling System Smart Contract (`/Task3_PollingSystem`)
* **Description:** A decentralized on-chain voting application.
* **Key Features:** Leverages structured data tracking formats and nested data mappings to restrict voters to a single vote, enforces automated time-locks based on block timestamps, and programmatically evaluates absolute vote counts to extract the winning consensus parameter once the poll closes.

### 🔹 Task 4: Crypto-Locking Vault Smart Contract (`/Task4_CryptoLockingVault`)
* **Description:** A decentralized finance (DeFi) time-locked digital savings vault.
* **Key Features:** Stores user-deposited native currency safely under code custody, uses guardrails that actively revert attempts to draw down balances prematurely, and programmatically unlocks the principal payout amount only after the assigned expiration timestamp has matured.

---

## 🛠️ Tools & Technologies Used
* **Language:** Solidity (`^0.8.20`)
* **Development Environment:** Remix IDE
* **Testing Engine:** Remix VM (Simulated Ethereum Execution Environment)

---

## 🚀 How to Test these Contracts
1. Copy the source code from any task folder.
2. Open [Remix IDE](https://remix.ethereum.org/).
3. Paste the code into a new file and compile it using the `0.8.20` compiler.
4. Go to the **Deploy & Run Transactions** tab, select the **Remix VM** environment, and click **Deploy**.
