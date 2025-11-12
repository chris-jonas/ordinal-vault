# **OrdinalVault: Bitcoin-Native NFT Treasury & Liquidity Protocol**

**A Bitcoin-secured platform for institutional-grade digital asset management and NFT-backed DeFi yield generation.**

---

## **Overview**

**OrdinalVault** is a next-generation protocol that fuses **Bitcoin’s immutability** with **DeFi programmability** through the **Stacks blockchain**. It introduces an **on-chain treasury and liquidity framework** for NFTs, enabling users to:

* Mint **collateral-backed NFTs** using STX as a security deposit.
* Participate in **trustless trading** via a decentralized marketplace.
* Unlock liquidity through **fractional ownership** and share transfers.
* Earn **Bitcoin-secured passive yield** by staking NFTs in a decentralized vault.

By leveraging **Stacks’ Clarity smart contracts**, every OrdinalVault transaction is **secured by Bitcoin finality** while enjoying **smart contract automation**, **yield optimization**, and **programmable treasury management**.

---

## **Key Features**

| Feature                                     | Description                                                                                             |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| **Collateral-Backed NFTs**                  | Mint NFTs with over-collateralization inspired by Bitcoin’s conservative security model (150% minimum). |
| **Trustless Marketplace**                   | Peer-to-peer NFT trading with automated fee routing and escrowless transfers.                           |
| **Fractional Ownership**                    | Tokenize NFT ownership into transferable share units for liquidity and capital efficiency.              |
| **Automated Yield Generation**              | Stake NFTs to earn periodic yield based on protocol-defined APY, distributed in STX.                    |
| **Immutable Bitcoin Security**              | All transactions and contract logic inherit Bitcoin’s security guarantees through Stacks anchoring.     |
| **Institutional-Grade Treasury Management** | Built for DAOs, funds, and collectors seeking composable, Bitcoin-secured NFT financialization.         |

---

## **System Overview**

OrdinalVault operates as a **modular Clarity protocol** composed of five tightly integrated subsystems:

1. **Collateral Vault** – Handles STX deposits backing each NFT mint.
2. **NFT Registry** – Maintains metadata, ownership, and staking state.
3. **Marketplace Engine** – Enables listing, buying, and automated fee distribution.
4. **Fractional Ownership Layer** – Tracks share ownership across principals.
5. **Yield System** – Calculates, accrues, and distributes staking rewards.

Each subsystem operates independently but interacts through **immutable on-chain maps** to ensure transparency, composability, and security.

---

## **Contract Architecture**

### **Core Modules**

| Module                                            | Responsibility                                                                               |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| **Token Registry (`tokens`)**                     | Records NFT ownership, metadata URI, collateral ratio, staking state, and fractional shares. |
| **Marketplace (`token-listings`)**                | Stores listings, prices, sellers, and listing state for P2P trading.                         |
| **Fractional Ownership (`fractional-ownership`)** | Maps owners to share allocations per NFT.                                                    |
| **Staking & Rewards (`staking-rewards`)**         | Tracks accrued yields, claim timestamps, and staking participation.                          |
| **Protocol Parameters (Data Vars)**               | Holds global constants such as `min-collateral-ratio`, `protocol-fee`, and `yield-rate`.     |

### **Key Public Entry Points**

| Function          | Purpose                                                    |
| ----------------- | ---------------------------------------------------------- |
| `mint-nft`        | Mint a collateral-backed NFT by locking STX.               |
| `transfer-nft`    | Transfer NFT ownership between principals.                 |
| `list-nft`        | List NFT for sale in the decentralized marketplace.        |
| `purchase-nft`    | Purchase listed NFT with automatic protocol fee deduction. |
| `stake-nft`       | Lock NFT to start earning yield.                           |
| `unstake-nft`     | Exit staking and claim accrued yield.                      |
| `transfer-shares` | Transfer fractional ownership units between addresses.     |

### **Security Utilities**

* **URI Validation**: Ensures all NFT metadata URIs are syntactically valid and within size constraints.
* **Recipient Validation**: Prevents transfers to the contract itself or invalid recipients.
* **Overflow Protection**: Implements safe arithmetic via `safe-add`.

---

## **Protocol Parameters**

| Parameter              | Description                                | Default     |
| ---------------------- | ------------------------------------------ | ----------- |
| `min-collateral-ratio` | Minimum over-collateralization for minting | 150%        |
| `protocol-fee`         | Marketplace fee (basis points)             | 2.5%        |
| `yield-rate`           | Annualized staking yield                   | 5%          |
| `total-staked`         | Global count of staked NFTs                | Dynamic     |
| `total-supply`         | Global NFT ID counter                      | Incremental |

---

## **Data Flow**

**1. Minting Phase**

1. User calls `mint-nft(uri, collateral)` →
2. Contract validates URI and collateral ratio →
3. Collateral transferred to contract →
4. NFT metadata recorded in `tokens` map.

**2. Marketplace Phase**

1. Owner lists NFT with `list-nft(token-id, price)` →
2. Buyer executes `purchase-nft(token-id)` →
3. Payment and protocol fee distributed atomically →
4. NFT ownership updated; listing deactivated.

**3. Fractionalization Phase**

1. NFT owner splits ownership into shares via internal logic →
2. Shares can be transferred using `transfer-shares`.

**4. Yield Phase**

1. Owner calls `stake-nft(token-id)` →
2. Rewards accrue per block using protocol yield rate →
3. Owner unstakes via `unstake-nft` to auto-claim rewards.

---

## **Security Model**

* **Bitcoin Anchoring:** All contract state changes are ultimately secured by Bitcoin via the Stacks chain.
* **Immutable Logic:** No upgradable proxies; contract immutability ensures predictable behavior.
* **Collateralization:** Every NFT is over-collateralized, mitigating liquidation risk.
* **Overflow and Reentrancy Protections:** Built-in arithmetic checks and transaction isolation.

---

## **Intended Use Cases**

* **Institutional Digital Asset Treasuries** – Secure NFT-backed portfolios with yield generation.
* **DeFi Collectors & Traders** – Enable liquidity and market depth through fractional NFT ownership.
* **DAOs & Communities** – Manage shared NFT assets transparently with automated staking and rewards.

---

## **Deployment Notes**

* **Language:** [Clarity](https://docs.stacks.co/write-smart-contracts/clarity-language)
* **Blockchain:** [Stacks](https://stacks.co/)
* **Bitcoin Security Layer:** Final settlement and transaction anchoring secured by Bitcoin mainnet.
* **Owner:** `CONTRACT-OWNER` (deployment principal)

---

## **Future Enhancements**

* Dynamic collateral ratios and oracle-driven pricing.
* Cross-vault composability for NFT-based DeFi products.
* Layer-2 fractional share trading and liquidity pools.
* Multi-asset collateral support beyond STX.

---

## **License**

MIT License © OrdinalVault Protocol Contributors.
Use at your own risk. Smart contracts are immutable and irreversible once deployed.
