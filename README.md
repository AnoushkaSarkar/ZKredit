# ZKredit
ZKredit — README.md
markdown
# ZKredit 🔐

### Privacy-Preserving Credit Scoring for the Unbanked — Powered by Zero-Knowledge Proofs

![ZKredit Banner](https://img.shields.io/badge/ZKredit-ZK%20Credit%20Protocol-blueviolet?style=for-the-badge)
![Polygon](https://img.shields.io/badge/Polygon-zkEVM-8247E5?style=for-the-badge&logo=polygon)
![Solidity](https://img.shields.io/badge/Solidity-0.8.20-363636?style=for-the-badge&logo=solidity)
![ZK](https://img.shields.io/badge/ZK-Circom%20%2F%20SnarkJS-00D395?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

> **"Prove you are creditworthy. Reveal nothing."**

Live Demo · Smart Contract · Documentation · Polygonscan

---

## The Problem

190 million Indians have no formal credit history — not because they are
financially irresponsible, but because the system was never built for them.

Yet these same individuals have **rich, verifiable financial behaviour**:

- ₹47 trillion in UPI transactions processed monthly
- Consistent utility bill payments
- Regular GST filings by micro-businesses
- Mobile wallet transaction histories

**Traditional credit systems ignore all of this.**
Banks demand full financial disclosure, creating two problems:

1. 🔒 **Privacy Risk** — Sensitive financial data is exposed to lenders,
   third parties, and data brokers
2. 🚫 **Exclusion** — Anyone outside the formal banking system is simply
   denied credit — no exceptions

---

## The Solution

**ZKredit** is a privacy-preserving, on-chain credit scoring protocol.

Users generate a **Zero-Knowledge Proof** of their financial behaviour
off-chain — cryptographically proving creditworthiness to lenders
**without revealing any underlying data.**

The result: a **Soulbound Credit NFT** — a non-transferable, on-chain
credit identity that any DeFi lending protocol can verify in real time.
No bank.
No data broker.
No intermediary.
Just math.

text

---

## How It Works
text
                ┌─────────────────────────────┐
                │         USER                │
                │  (UPI history, bills, GST)  │
                └────────────┬────────────────┘
                             │
                             ▼
                ┌─────────────────────────────┐
                │     OFF-CHAIN ZK PROVER      │
                │  (Circom circuit processes   │
                │   financial data locally)    │
                │                             │
                │  Raw data NEVER leaves      │
                │  the user's device          │
                └────────────┬────────────────┘
                             │
                      ZK Proof Generated
                      (proof.json + public signals)
                             │
                             ▼
                ┌─────────────────────────────┐
                │   ON-CHAIN ZK VERIFIER       │
                │   (Solidity smart contract)  │
                │                             │
                │   Verifies proof validity   │
                │   No raw data stored        │
                └────────────┬────────────────┘
                             │
                      Proof Valid ✅
                             │
                             ▼
                ┌─────────────────────────────┐
                │   SOULBOUND CREDIT NFT       │
                │   (ERC-5192 — Non-transfer.) │
                │                             │
                │   Score Band: A / B / C / D │
                │   Issued to user wallet     │
                │   Verifiable by any lender  │
                └─────────────────────────────┘
text

---

## Architecture

### ZK Circuit (Circom)

The core of ZKredit is a **Circom arithmetic circuit** that encodes
credit scoring logic as mathematical constraints.

```circom
// ZKredit Core Circuit — Simplified
pragma circom 2.0.0;

include "comparators.circom";
include "creditScore.circom";

template ZKreditScore() {
    // Private inputs — NEVER revealed on-chain
    signal private input upiTransactionCount;
    signal private input avgMonthlyBalance;
    signal private input billPaymentStreak;
    signal private input gstFilingCount;
    signal private input loanDefaultHistory;

    // Public outputs — only these go on-chain
    signal output creditScoreBand;    // 0=D, 1=C, 2=B, 3=A
    signal output isEligible;         // 1 = eligible for loan

    // Scoring constraints
    component scorer = CreditScoreCalculator();
    scorer.upi         <== upiTransactionCount;
    scorer.balance     <== avgMonthlyBalance;
    scorer.bills       <== billPaymentStreak;
    scorer.gst         <== gstFilingCount;
    scorer.defaults    <== loanDefaultHistory;

    creditScoreBand    <== scorer.band;
    isEligible         <== scorer.eligible;
}

component main = ZKreditScore();
The circuit takes 5 private financial signals as inputs.
It outputs only 2 public values — score band and eligibility.
The actual numbers never leave the user's device.

Smart Contracts
Contract	Purpose
ZKreditVerifier.sol	Auto-generated Solidity verifier from SnarkJS
ZKreditScore.sol	Core protocol — verifies proof, mints Soulbound NFT
ZKreditRegistry.sol	On-chain registry of verified credit identities
solidity
// ZKreditScore.sol — Core Contract
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "./ZKreditVerifier.sol";
import "@openzeppelin/contracts/token/ERC721/ERC721.sol";

contract ZKreditScore is ERC721 {

    ZKreditVerifier public immutable verifier;
    
    // Soulbound — non-transferable
    mapping(uint256 => bool) public soulbound;
    
    // Credit score metadata per token
    mapping(uint256 => CreditRecord) public creditRecords;

    struct CreditRecord {
        uint8  scoreBand;       // 0=D, 1=C, 2=B, 3=A
        bool   isEligible;
        uint256 issuedAt;
        uint256 expiresAt;      // Score valid for 6 months
    }

    uint256 private _tokenIdCounter;

    event CreditScoreIssued(
        address indexed user,
        uint256 tokenId,
        uint8   scoreBand,
        uint256 expiresAt
    );

    constructor(address _verifier) ERC721("ZKredit Score", "ZKCS") {
        verifier = ZKreditVerifier(_verifier);
    }

    /// @notice Submit ZK proof and mint a Soulbound credit score NFT
    function issueScore(
        uint256[2]    calldata _pA,
        uint256[2][2] calldata _pB,
        uint256[2]    calldata _pC,
        uint256[2]    calldata _pubSignals   // [scoreBand, isEligible]
    ) external {
        // Verify the ZK proof on-chain
        require(
            verifier.verifyProof(_pA, _pB, _pC, _pubSignals),
            "ZKredit: Invalid proof"
        );

        uint8  scoreBand  = uint8(_pubSignals[0]);
        bool   eligible   = _pubSignals[1] == 1;
        
        uint256 tokenId = _tokenIdCounter++;
        uint256 expiry  = block.timestamp + 180 days;

        _mint(msg.sender, tokenId);

        creditRecords[tokenId] = CreditRecord({
            scoreBand  : scoreBand,
            isEligible : eligible,
            issuedAt   : block.timestamp,
            expiresAt  : expiry
        });

        soulbound[tokenId] = true;

        emit CreditScoreIssued(msg.sender, tokenId, scoreBand, expiry);
    }

    /// @notice Soulbound — block all transfers
    function _beforeTokenTransfer(
        address from,
        address to,
        uint256 tokenId,
        uint256 batchSize
    ) internal override {
        require(from == address(0), "ZKredit: Score is non-transferable");
        super._beforeTokenTransfer(from, to, tokenId, batchSize);
    }

    /// @notice External lenders call this to verify credit eligibility
    function verifyCreditEligibility(
        address user,
        uint256 tokenId
    ) external view returns (bool eligible, uint8 band) {
        require(ownerOf(tokenId) == user, "ZKredit: Not token owner");
        CreditRecord memory record = creditRecords[tokenId];
        require(block.timestamp < record.expiresAt, "ZKredit: Score expired");
        return (record.isEligible, record.scoreBand);
    }
}
Tech Stack
Layer	Technology
ZK Circuits	Circom 2.0, SnarkJS
Proof System	Groth16 (zk-SNARK)
Smart Contracts	Solidity 0.8.20
Network	Polygon zkEVM
Token Standard	ERC-721 + ERC-5192 (Soulbound)
Frontend	React.js, Ethers.js
Wallet	MetaMask
Storage	IPFS (credential metadata)
Indexing	The Graph
Testing	Hardhat, Chai, Mocha
CI/CD	GitHub Actions
Project Structure
text

ZKredit/
├── circuits/
│   ├── creditScore.circom        # Core ZK circuit
│   ├── comparators.circom        # Helper circuits
│   └── build/
│       ├── creditScore.r1cs      # Compiled circuit
│       ├── creditScore.wasm      # WASM prover
│       ├── zkey/
│       │   └── creditScore.zkey  # Proving key
│       └── verificationKey.json  # Verification key
│
├── contracts/
│   ├── ZKreditVerifier.sol       # Auto-generated ZK verifier
│   ├── ZKreditScore.sol          # Core protocol contract
│   └── ZKreditRegistry.sol       # Credit identity registry
│
├── scripts/
│   ├── compile-circuit.sh        # Circom compilation
│   ├── setup-ceremony.sh         # Trusted setup (Powers of Tau)
│   ├── generate-verifier.js      # Auto-generate Solidity verifier
│   └── deploy.js                 # Contract deployment
│
├── test/
│   ├── circuit.test.js           # ZK circuit tests
│   └── ZKreditScore.test.js      # Smart contract tests
│
├── src/
│   ├── components/
│   │   ├── ConnectWallet.jsx
│   │   ├── ScoreForm.jsx         # User inputs financial data
│   │   ├── ProofGenerator.jsx    # Generates ZK proof in browser
│   │   ├── ScoreCard.jsx         # Displays Soulbound NFT
│   │   └── LenderVerify.jsx      # Lender verification portal
│   ├── utils/
│   │   ├── prover.js             # SnarkJS proof generation
│   │   ├── contract.js           # Ethers.js contract calls
│   │   └── ipfs.js               # IPFS metadata upload
│   └── App.jsx
│
├── hardhat.config.js
├── package.json
└── README.md
Getting Started
Prerequisites
bash
Node.js v18+
Rust (for Circom compiler)
MetaMask browser extension
MATIC tokens (Polygon zkEVM testnet)
Installation
bash
# Clone the repository
git clone https://github.com/AnoushkaSarkar/ZKredit.git

# Navigate into the project
cd ZKredit

# Install dependencies
npm install
Compile the ZK Circuit
bash
# Install Circom
curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
git clone https://github.com/iden3/circom.git
cd circom && cargo build --release && cargo install --path circom

# Compile circuit
cd circuits
circom creditScore.circom --r1cs --wasm --sym

# Trusted setup — Powers of Tau ceremony
snarkjs powersoftau new bn128 12 pot12_0000.ptau
snarkjs powersoftau contribute pot12_0000.ptau pot12_0001.ptau
snarkjs powersoftau prepare phase2 pot12_0001.ptau pot12_final.ptau

# Generate proving key
snarkjs groth16 setup creditScore.r1cs pot12_final.ptau creditScore.zkey

# Export verification key
snarkjs zkey export verificationkey creditScore.zkey verificationKey.json

# Generate Solidity verifier
snarkjs zkey export solidityverifier creditScore.zkey ../contracts/ZKreditVerifier.sol
Deploy Contracts
bash
# Set environment variables
cp .env.example .env
# Add PRIVATE_KEY and POLYGON_ZKEVM_RPC_URL to .env

# Deploy to Polygon zkEVM testnet
npx hardhat run scripts/deploy.js --network polygonZkEVM
Run Frontend
bash
npm start
Open http://localhost:3000

Generating a ZK Proof (How a User Gets Their Score)
javascript
// prover.js — runs entirely in the browser
import { groth16 } from "snarkjs";

export async function generateCreditProof(financialData) {

  // Private inputs — never leave the browser
  const input = {
    upiTransactionCount : financialData.upiCount,
    avgMonthlyBalance   : financialData.avgBalance,
    billPaymentStreak   : financialData.billStreak,
    gstFilingCount      : financialData.gstCount,
    loanDefaultHistory  : financialData.defaults,
  };

  // Generate ZK proof locally
  const { proof, publicSignals } = await groth16.fullProve(
    input,
    "/circuits/creditScore.wasm",
    "/circuits/creditScore.zkey"
  );

  // Format proof for Solidity verifier
  const calldata = await groth16.exportSolidityCallData(proof, publicSignals);

  return { proof, publicSignals, calldata };
  
  // publicSignals = [scoreBand, isEligible]
  // Raw financial data = never transmitted. Ever.
}
Running Tests
bash
# Smart contract tests
npx hardhat test

# ZK circuit tests
node test/circuit.test.js

# Full test coverage
npx hardhat coverage
Test Results
text
ZKreditScore Contract
  ✔ Should deploy with correct verifier address
  ✔ Should reject invalid ZK proof
  ✔ Should mint Soulbound NFT on valid proof
  ✔ Should block token transfer (soulbound)
  ✔ Should return correct score band
  ✔ Should expire score after 180 days
  ✔ Should allow lender eligibility verification
  ✔ Should reject expired credit score

8 passing (2.3s)
Contract Addresses
Network	Contract	Address
Polygon zkEVM Testnet	ZKreditVerifier	0x...
Polygon zkEVM Testnet	ZKreditScore	0x...
Polygon zkEVM Testnet	ZKreditRegistry	0x...
Key Design Decisions
Why Groth16?
Groth16 produces the smallest proof size and fastest verification
on-chain — critical for keeping gas costs minimal on Polygon zkEVM.

Why Soulbound (ERC-5192)?
A credit score represents personal financial identity — it must be
non-transferable. If scores could be sold or transferred, the entire
trust model collapses.

Why Polygon zkEVM?
Native ZK architecture aligns with the protocol's privacy model
Sub-₹1 gas fees make micro-loan use cases viable
EVM compatibility means full Solidity + Hardhat tooling support
Why Off-Chain Proving?
Running the proof generation in the browser means raw financial
data never touches any server. Not ZKredit's servers. Not anyone's.
This is a fundamental design guarantee.

Security Considerations
text
✅ ZK proof verification is the ONLY way to mint a score NFT
✅ No raw financial data stored on-chain or off-chain
✅ Soulbound prevents score trading / identity fraud
✅ Score expiry (180 days) prevents stale data exploitation
✅ Trusted setup uses Powers of Tau ceremony (publicly verifiable)
⚠️  Input data currently mocked — production requires UPI API integration
⚠️  Trusted setup ceremony should involve multiple independent parties
⚠️  Smart contracts pending formal audit
Roadmap
text
Phase 1 — MVP (Current)
├── ✅ Core Circom ZK circuit
├── ✅ Solidity verifier + scoring contracts
├── ✅ Soulbound NFT issuance
├── ✅ React frontend with MetaMask
└── ✅ Deployed on Polygon zkEVM Testnet

Phase 2 — Data Integration
├── [ ] NPCI UPI data integration (sandbox)
├── [ ] GSTN API for GST filing verification
├── [ ] Chainlink oracle for utility bill data
└── [ ] Multi-factor scoring model refinement

Phase 3 — Lending Integration
├── [ ] Aave V3 integration — NFT as collateral signal
├── [ ] Undercollateralized micro-loan protocol
├── [ ] Lender dashboard + verification portal
└── [ ] Mobile app (React Native)

Phase 4 — Scale
├── [ ] Multi-language support (Hindi, Tamil, Bengali)
├── [ ] ONDC / India Stack integration
├── [ ] Regulatory sandbox application (RBI)
└── [ ] DAO governance for scoring model updates
Why ZKredit Matters
text
190M Indians have no credit score
      ↓
They have rich UPI / utility / GST data
      ↓
But sharing it risks privacy + data exploitation
      ↓
ZKredit solves this with zero-knowledge cryptography
      ↓
Prove creditworthiness. Reveal nothing.
      ↓
Access DeFi loans. No bank. No intermediary.
ZKredit is not just a DeFi project.
It is financial infrastructure for people the system forgot.

Built With
Circom — ZK circuit compiler
SnarkJS — ZK proof generation
OpenZeppelin — Smart contract standards
Polygon zkEVM — L2 network
The Graph — On-chain data indexing
IPFS — Decentralized metadata storage
Hardhat — Development + testing framework
Author
Anoushka Sarkar
GitHub · LinkedIn · Twitter

License
This project is open source and available under the
MIT License.

Acknowledgements
iden3 for Circom and SnarkJS
0xPARC for ZK learning resources
Polygon Labs for zkEVM infrastructure
The global ZK research community for making this possible
