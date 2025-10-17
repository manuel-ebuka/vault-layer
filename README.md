# 🏗️ VaultLayer Protocol

### Unlock Bitcoin’s dormant value through verifiable collateral vaults

---

## **Overview**

**VaultLayer** is a **Bitcoin-collateralized lending protocol** built on **Stacks**, enabling BTC holders to unlock liquidity without sacrificing ownership or exposure to Bitcoin’s price appreciation.
By leveraging **Stacks’ Bitcoin settlement finality**, VaultLayer ensures verifiable, auditable, and tamper-proof collateral management — bridging the gap between long-term Bitcoin holding and on-chain capital efficiency.

Users can deposit BTC or STX as collateral, mint synthetic stablecoin positions, and maintain overcollateralized loan health with on-chain liquidation and settlement guarantees.

---

## **System Architecture**

### **Core Components**

| Component             | Description                                                                                |
| --------------------- | ------------------------------------------------------------------------------------------ |
| **Collateral Vaults** | Smart contract–based vaults holding user-deposited BTC/STX as verifiable collateral.       |
| **Loan Registry**     | Tracks loan positions, borrowers, collateral ratios, and interest accrual over time.       |
| **Oracle Module**     | Maintains BTC and other asset price feeds to compute real-time collateral ratios.          |
| **Risk Engine**       | Enforces minimum collateral ratios, initiates liquidation, and manages vault health.       |
| **Admin Controls**    | Controlled by protocol owner (DAO or governance key) to update parameters and price feeds. |

---

## **Contract Architecture**

### **1. Protocol Constants & Error Handling**

Defines global constants for:

* **Authorization & access control** (`CONTRACT-OWNER`)
* **Collateral assets** (`VALID-ASSETS`)
* **Error codes** for validation, loan operations, and oracle interactions.

This ensures predictable, gas-efficient error signaling across the contract.

---

### **2. State Variables**

| Variable                   | Purpose                                                 |
| -------------------------- | ------------------------------------------------------- |
| `platform-initialized`     | Tracks deployment readiness of the protocol.            |
| `minimum-collateral-ratio` | Minimum ratio (e.g., 150%) required to issue a loan.    |
| `liquidation-threshold`    | Ratio (e.g., 120%) triggering automatic liquidation.    |
| `platform-fee-rate`        | Protocol-level fee rate on loans.                       |
| `total-btc-locked`         | Aggregate BTC value currently locked across all vaults. |
| `total-loans-issued`       | Counter for total loans originated on-chain.            |

---

### **3. Data Maps**

| Map                     | Description                                                                                            |
| ----------------------- | ------------------------------------------------------------------------------------------------------ |
| **`loans`**             | Core registry storing borrower address, collateral amount, loan value, interest rate, and loan status. |
| **`user-loans`**        | Tracks a list of active loan IDs per borrower for easy indexing.                                       |
| **`collateral-prices`** | Oracle feed storing asset prices (`BTC`, `STX`, etc.) used in collateral calculations.                 |

---

### **4. Public Functions**

| Function                                                   | Description                                                  |
| ---------------------------------------------------------- | ------------------------------------------------------------ |
| `initialize-platform`                                      | One-time setup by protocol owner.                            |
| `deposit-collateral`                                       | Adds BTC/STX collateral to the system.                       |
| `request-loan`                                             | Opens a new overcollateralized loan position.                |
| `repay-loan`                                               | Allows users to repay outstanding loans and close positions. |
| `update-price-feed`                                        | Admin-only function to refresh BTC/STX price data.           |
| `update-collateral-ratio` / `update-liquidation-threshold` | Governance-level risk parameter tuning.                      |

---

### **5. Internal Mechanics**

#### **Collateral Ratio Calculation**

Determines if a loan is sufficiently collateralized:

```
ratio = (collateral_value / loan_amount) * 100
```

#### **Interest Accrual**

Interest is computed per block based on a fixed rate:

```
interest = (principal * rate * blocks_elapsed) / (100 * 144)
```

#### **Liquidation Flow**

1. Oracle updates BTC price.
2. `check-liquidation()` evaluates all active loans.
3. Loans below the threshold are marked `"liquidated"`, collateral is released, and user positions are cleared.

---

## **Data Flow**

```mermaid
flowchart TD
    A[User deposits BTC/STX] --> B[Collateral Vault Recorded]
    B --> C[Price Feed Oracle updates BTC price]
    C --> D[User requests loan]
    D --> E[Loan ID created & stored in registry]
    E --> F[Loan monitored by Risk Engine]
    F -->|Below threshold| G[Automatic Liquidation]
    F -->|Healthy| H[Loan remains active]
    H --> I[User repays loan]
    I --> J[Collateral released, loan closed]
```

---

## **Security & Governance**

* **Owner Role:** Restricted to protocol initialization and oracle updates.
* **Parameter Safety:** Collateral and liquidation ratios validated via assertions.
* **Immutable State Logic:** Critical variables and data maps leverage `unwrap!` and `asserts!` for deterministic behavior.
* **Upgradability:** Future governance or DAO module can replace `CONTRACT-OWNER` with a multisig or DAO address.

---

## **Deployment & Integration**

### **Network**

* **Layer:** Stacks smart contract layer
* **Settlement:** Anchored to Bitcoin L1 for finality
* **Language:** [Clarity](https://docs.stacks.co/write-smart-contracts/clarity-overview)

### **Prerequisites**

* `clarinet` for local testing and deployment
* Valid oracle feed setup for BTC and STX price data

### **Deployment Steps**

```bash
clarinet deploy
clarinet console
```

---

## **Future Enhancements**

* 🔒 **Multi-asset vaults:** Support for additional Bitcoin-pegged assets (e.g., sBTC, wBTC)
* ⚙️ **Dynamic interest models:** Adaptive rates based on collateral utilization
* 🧮 **ZK-proof integrations:** Privacy-preserving loan verification
* 🪙 **Stablecoin module:** Native issuance of BTC-collateralized synthetic assets
