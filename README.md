```markdown
# BountyBrain — Decentralized Research Bounty Platform

**BountyBrain** is a decentralized platform that connects requesters who need verified research with contributors who provide structured, human-sourced information.  
All bounties, submissions, and rewards are recorded on the Solana blockchain to ensure transparency, traceability, and fairness.

---

## Overview

In a world saturated with automated and unreliable content, BountyBrain creates an incentive-driven ecosystem for verifiable human research.  
It combines decentralized storage, on-chain bounties, and AI-assisted verification to promote factual and well-sourced contributions.

---

## Key Features

| Feature | Description |
|----------|--------------|
| On-Chain Bounties | Requesters fund research tasks directly on Solana. Rewards are distributed automatically to top submissions. |
| Structured Submissions | Contributors provide verified sources, evidence, and reasoning. Each submission is stored immutably on IPFS. |
| Automated Verification | Submissions are checked for duplication, relevance, and quality using semantic similarity and credibility scoring. |
| Validator Review | Independent validators review and vote on the best research entries. Their votes and reputation weights are recorded on-chain. |
| Immutable Provenance | Every submission and task includes a verifiable IPFS CID and Solana transaction reference. |
| Reputation System | Reputation and staking mechanisms reward consistent, high-quality contributors and validators. |

---

## Architecture

```

Frontend (React + Tailwind + Solana Wallet Adapter)
|
Backend (Node.js / Hono.js)
|
├─ IPFS (Web3.Storage)
├─ MongoDB (Metadata, Reputation)
├─ Scoring Services (Similarity, Validation)
|
Solana (Anchor Program)
├─ Bounty Escrow
├─ Task Registry
└─ Automated Payout Distribution

```

---

## Technology Stack

**Frontend**
- React, TailwindCSS
- Solana Wallet Adapter (Phantom, Solflare)
- Shadcn UI Components

**Backend**
- Node.js (Hono.js or Express)
- MongoDB, Redis
- Web3.Storage for IPFS integration

**Blockchain**
- Solana (Devnet/Mainnet)
- Anchor Framework (Rust)
- SPL Token support for bounty deposits

---

## Functional Flow

1. **Task Creation**  
   The requester creates a task, defines the research question, and deposits a bounty in SOL or an SPL token.  
   Metadata is stored on IPFS and linked to a Solana transaction.

2. **Submission Phase**  
   Contributors submit structured research that includes credible sources, summaries, and reasoning.  
   Each submission is pinned to IPFS and referenced in the task.

3. **Verification and Scoring**  
   The system analyzes each submission using relevance and credibility checks.  
   Validators review and vote on entries. A weighted score is calculated from similarity, validator votes, and contributor reputation.

4. **Reward Distribution**  
   When the deadline expires, the Anchor program finalizes the task and releases rewards automatically to the top contributors.

---

## Scoring Formula

```

score = 0.4 * relevance_score
+ 0.3 * validator_votes
+ 0.3 * contributor_reputation

```

Submissions are ranked by score, and the top three receive the bounty rewards.

---

## Anchor Program Summary

| Function | Purpose |
|-----------|----------|
| `initialize_task` | Creates a new task with IPFS metadata and bounty escrow. |
| `deposit_bounty` | Transfers the reward into the program-derived escrow account. |
| `submit_claim` | Registers a submission CID and contributor address. |
| `finalize_task` | Releases rewards to verified winners. |

---

## Project Structure

```

bountybrain/
├── client/                # React Frontend
│   ├── components/
│   ├── pages/
│   └── utils/
├── server/                # Node.js Backend
│   ├── routes/
│   ├── controllers/
│   ├── services/
│   ├── scoring/
│   └── utils/ipfs.js
├── contracts/             # Solana Anchor Program
│   ├── programs/
│   └── tests/
├── scripts/               # Local/Devnet Scripts
└── README.md

````

---

## Example Task Metadata

```json
{
  "title": "Verify claim about renewable energy capacity",
  "description": "Investigate whether the project achieved 100MW capacity as reported.",
  "reward": "3 SOL",
  "deadline": "2025-12-01",
  "requirements": ["Provide at least 3 credible sources", "Summarize findings in under 200 words"]
}
````

---

## Developer Setup

### Requirements

* Node.js v18+
* Rust & Solana CLI
* MongoDB instance
* Web3.Storage API token

### Installation

```bash
git clone https://github.com/yourname/bountybrain.git
cd bountybrain

# Client
cd client
npm install
npm run dev

# Server
cd ../server
npm install
npm run dev

# Solana Program
cd ../contracts
anchor build
anchor deploy
```

---

## Roadmap

| Phase                      | Description                                        | Status      |
| -------------------------- | -------------------------------------------------- | ----------- |
| MVP                        | Task creation, IPFS storage, basic submission flow | In Progress |
| Smart Contract Integration | Anchor escrow and payout                           | Planned     |
| Verification Pipeline      | Similarity and credibility checks                  | Planned     |
| Validator Reputation       | Staking and governance                             | Planned     |
| Public Testnet Demo        | Launch on Solana Devnet                            | Planned     |
| Mainnet Release            | Production deployment                              | Pending     |

---

## Contribution

Pull requests and discussions are welcome.
Please follow the contribution guide in `/docs/CONTRIBUTING.md` when submitting patches or proposals.

---

## License

MIT License © 2025 BountyBrain

All rights reserved.
Developed with the intent to build a transparent and verifiable research ecosystem.

```

---
