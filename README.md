# Decentralized Fact-Checking and Research Bounty Platform

## Overview

This project introduces a decentralized platform where users can post research or fact-checking tasks with bounty rewards in SOL. Community members (known as contributors) submit verified information, references, and structured findings. The top contributors receive the bounty rewards based on accuracy, credibility, and structure of their submissions.

The system encourages collective truth-finding while integrating minimal AI assistance for source validation and content integrity analysis.

---

## Key Features

### 1. Decentralized Bounty System

* Tasks are posted on-chain with SOL-based bounties.
* Bounties are distributed to the top 3 verified contributors after review.
* Immutable proof of contribution stored on-chain.

### 2. Research Task Flow

1. User posts a task (fact-check, research summary, or verification request).
2. Contributors submit responses with structured references and reasoning.
3. Submissions are ranked by community voting and AI-assisted verification.
4. Rewards automatically distributed via smart contract.

### 3. AI-Assisted Verification (Optional)

* AI used to check for plagiarism, content duplication, and relevance.
* AI detectors ensure responses are written by humans or verified sources.
* AI suggestions used only as helper tools, not decision-makers.

### 4. Community and Reputation

* Contributors build on-chain reputation through successful submissions.
* Weighted voting privileges for high-reputation users.
* Reputation decay for low-quality or false submissions.

---

## Technical Architecture

### Smart Contract Layer

* **Blockchain:** Solana (low-cost, fast transaction settlement).
* **Contracts:**

  * `TaskManager.sol` – handles bounty creation, submission, and reward logic.
  * `Reputation.sol` – maintains contributor score and trustworthiness.
  * `Voting.sol` – manages decentralized voting for submission ranking.

### Backend

* **Framework:** Node.js / Hono.js (API endpoints for task and submission metadata)
* **Database:** PostgreSQL (off-chain metadata indexing)
* **Storage:** IPFS or Arweave for storing research documents and proofs

### Frontend

* **Framework:** React / Next.js
* **Wallet Integration:** Phantom or Solflare (for SOL transactions)
* **UI Features:**

  * Task dashboard (open, ongoing, closed)
  * Submission portal with source fields and reference validator
  * Leaderboard and contributor profiles

### AI Layer (Optional)

* Minimal verification AI (Python microservice using Hugging Face models)
* Text similarity scoring for source validation
* Human-written content detection (open-source detectors like GPTZero API)

---

## Smart Contract Flow

1. **Task Creation**

   * User posts a task with a bounty amount.
   * Task metadata stored on-chain and mirrored off-chain for faster indexing.

2. **Submission Phase**

   * Contributors submit research with reference links.
   * Submissions stored on IPFS and linked to the blockchain task ID.

3. **Voting Phase**

   * Community votes on the credibility of submissions.
   * Reputation-weighted votes determine ranking.

4. **Reward Distribution**

   * Top 3 contributors automatically receive SOL rewards.
   * Smart contract updates their reputation scores.

---

## Folder Structure

```
decentralized-fact-checker/
├── contracts/
│   ├── TaskManager.sol
│   ├── Reputation.sol
│   └── Voting.sol
├── backend/
│   ├── index.js
│   ├── routes/
│   ├── controllers/
│   └── utils/
├── frontend/
│   ├── pages/
│   ├── components/
│   ├── hooks/
│   ├── utils/
│   └── styles/
├── ai-verifier/
│   ├── detector.py
│   ├── similarity.py
│   └── api.py
└── README.md
```

---

## Installation

### Prerequisites

* Node.js v18+
* Rust (for Solana)
* Solana CLI
* Phantom wallet
* Python 3.10+

### Setup Steps

1. Clone the repository

   ```
   git clone https://github.com/<username>/decentralized-fact-checker.git
   cd decentralized-fact-checker
   ```

2. Install dependencies

   ```
   npm install
   cd ai-verifier && pip install -r requirements.txt
   ```

3. Configure environment variables
   Create `.env` in root with:

   ```
   SOLANA_CLUSTER_URL=https://api.devnet.solana.com
   WALLET_PRIVATE_KEY=<your-private-key>
   DATABASE_URL=<postgres-url>
   IPFS_GATEWAY_URL=<ipfs-url>
   ```

4. Run local development servers

   ```
   npm run dev
   ```

5. Deploy smart contracts

   ```
   solana program deploy ./contracts/TaskManager.so
   ```

---

## Future Improvements

* On-chain dispute resolution system
* Integration with decentralized identity (DID)
* Multi-chain support (Polygon, Near)
* Community governance for task verification standards
* Reward pool staking for DAO governance

---

## License

This project is licensed under the MIT License.
Feel free to use, modify, and contribute under the same open philosophy.

---
