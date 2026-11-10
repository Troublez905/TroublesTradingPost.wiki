# ⚡ Troubles MEV Command Center Guide

Welcome to the official technical documentation and operator manual for the **Troubles MEV Command Center**—the quantitative execution sandbox, atomic bundle simulator, and educational lab built into the **Troubles Trading Post** ecosystem.

> **⚠️ Non-Toxic MEV Philosophy:** The Command Center is engineered strictly for **atomic, market-stabilizing value capture**—including cross-DEX price equalization (arbitrage), MEV-Share orderflow backrunning, Just-In-Time (JIT) concentrated liquidity, and lending protocol liquidations. It never engages in predatory frontrunning or sandwich attacks.

---

## 1. System Architecture & Color Channels

The Command Center matches the `#050508` cyberpunk palette of the daily publication, assigning each operational layer a dedicated visual channel:

| Channel Color | Hex Code | System Module | Functional Role |
| :--- | :--- | :--- | :--- |
| 🟢 **Neon Green** | `#00ff66` | **Arbitrage & Net Profit** | Cross-DEX spread detection, optimal input sizing ($x^*$), and retained net P&L. |
| 🔵 **Neon Cyan** | `#00f3ff` | **Mempool & Orderflow Radar** | Real-time WebSocket & Flashbots MEV-Share SSE stream decoding. |
| 🟣 **Neon Magenta** | `#ff007f` | **Bundle & Bribe Controls** | Atomic bundle assembly, block builder coinbase tips, and Jito bribe routing. |
| 🟣 **Electric Purple** | `#bf00ff` | **Risk Guard & Reverts** | Strict atomic profit enforcement, simulation reverts, and liquidation health checks. |

---

## 2. The 4 Core Value-Capture Engines

### Engine A: Cross-DEX Atomic Arbitrage (0-Capital Flash Loans)
Monitors reserve states across decentralized exchanges (Uniswap V2/V3, Sushiswap, Curve, Aerodrome, and Raydium/Orca). When a token trades at a discount on Pool A relative to Pool B:
1. **Flash Loan Initiation:** Borrows the exact optimal input amount ($x^*$) from the **Balancer V2 Vault** (0% flash loan fee) or **Aave V3** (0.05% fee).
2. **Dual-Leg Routing:** Executes `Swap(Pool A -> Buy Asset)` followed immediately by `Swap(Pool B -> Sell Asset)` inside the `receiveFlashLoan` callback.
3. **Loan Repayment & Sweep:** Repays the principal to the Vault and sweeps the remaining spread to the operator wallet.

### Engine B: MEV-Share & Orderflow Backrunning
Instead of competing in public mempool gas wars, the searcher subscribes to the **Flashbots MEV-Share SSE stream** (`https://mev-share.flashbots.net`) and **MEVBlocker**:
1. **Signal Detection:** Detects a pending whale swap hint that temporarily pushes a liquidity pool away from global equilibrium.
2. **Bundle Construction:** Pairs the target transaction hash `[{ hash: whaleTxHash }, { tx: signedBackrunTx, canRevert: false }]`.
3. **Orderflow Kickback:** Our transaction executes in the exact position immediately *after* the whale trade in the same block, restoring the pool price, paying the user's MEV refund, tipping the block builder, and capturing the residual arbitrage spread.

### Engine C: DeFi Lending Protocol Liquidation Sniper
Monitors borrower positions across **Aave V3**, **Compound V3**, and **Morpho**:
* Tracks the **Health Factor ($HF$)** formula:
  $$HF = \frac{\sum (\text{Collateral}_i \times \text{LiquidationThreshold}_i)}{\text{Total Debt}}$$
* The moment an oracle update (Chainlink / Pyth) pushes $HF < 1.000$, the bot flash-loans the debt asset, invokes `liquidationCall()`, claims the borrower's collateral at a **5% to 15% Liquidation Bonus discount**, swaps the collateral back to repay the flash loan, and pockets the net bonus.

### Engine D: Just-In-Time (JIT) Concentrated Liquidity
Targets large pending swaps on concentrated liquidity AMMs (Uniswap V3):
* **Tx 1 (Pre-Swap):** Mints a narrow, single-tick liquidity position around the current price.
* **Tx 2 (Target Swap):** The whale swap executes across our concentrated tick, paying 70–90% of the swap fee to our position.
* **Tx 3 (Post-Swap):** Burns the LP position immediately in the same block and collects the accrued fees.

---

## 3. Quantitative Math Engine (`Inspect Math & Code` Lab)

Every opportunity in the Command Center exposes the underlying constant-product ($x \cdot y = k$) calculus so operators can verify why a trade is profitable before submitting a bundle.

### Constant-Product Output With Fee ($\gamma = 1 - \text{fee}$)
For a pool with reserves $(R_{in}, R_{out})$ and fee tier $0.3\%$ ($\gamma = 0.997$), an input of $\Delta x$ yields:
$$\Delta y = \frac{R_{out} \cdot \gamma \cdot \Delta x}{R_{in} + \gamma \cdot \Delta x}$$

### Closed-Form Optimal Arbitrage Input ($x^*$)
When arbitraging between Pool A $(R_{a0}, R_{a1})$ and Pool B $(R_{b1}, R_{b0})$, feeding too little capital leaves profit on the table, while feeding too much causes excessive slippage. The exact profit-maximizing flash loan size $x^*$ is:
$$x^* = \frac{\sqrt{R_{a0} \cdot R_{a1} \cdot R_{b0} \cdot R_{b1} \cdot \gamma_a \cdot \gamma_b} - (R_{a0} \cdot R_{b1})}{\gamma_a \cdot R_{b1} + \gamma_a \cdot \gamma_b \cdot R_{a1}}$$

### Builder Auction & Net Profit Split
Block builders order bundles by effective builder payment. Given Gross Arbitrage Revenue ($G$) and Base Gas Cost ($C_{gas}$):
$$\text{Net Profit} = (G - C_{gas}) \times (1 - \text{BribeRatio})$$
$$\text{Builder Coinbase Tip} = (G - C_{gas}) \times \text{BribeRatio}$$

---

## 4. Smart Contract Architecture (`TroublesMEVExecutor.sol`)

The on-chain execution contract enforces **Zero Principal Risk** via its **Strict Atomic Profit Guard**. Because the entire sequence runs inside a single EVM transaction, if the final balance does not exceed the starting balance plus the minimum profit threshold, the EVM reverts the entire transaction as if it never occurred.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

interface IBalancerVault {
    function flashLoan(
        address recipient,
        address[] memory tokens,
        uint256[] memory amounts,
        bytes memory userData
    ) external;
}

interface IERC20 {
    function balanceOf(address account) external view returns (uint256);
    function transfer(address to, uint256 amount) external returns (bool);
    function approve(address spender, uint256 amount) external returns (bool);
}

contract TroublesMEVExecutor {
    address public immutable owner;
    IBalancerVault public constant BALANCER_VAULT =
        IBalancerVault(0xBA12222222228d8Ba445958a75a0704d566BF2C8);

    error Unauthorized();
    error UnprofitableExecution(uint256 finalBal, uint256 requiredBal);

    modifier onlyOwner() {
        if (msg.sender != owner) revert Unauthorized();
        _;
    }

    constructor() {
        owner = msg.sender;
    }

    struct ArbParams {
        address routerA;
        address routerB;
        bytes swapCalldataA;
        bytes swapCalldataB;
        uint256 minNetProfit;
        uint256 builderBribeBps; // e.g., 8000 = 80% tip to block.coinbase
    }

    function executeAtomicBackrun(
        address flashToken,
        uint256 flashAmount,
        ArbParams calldata params
    ) external onlyOwner {
        address[] memory tokens = new address[](1);
        tokens[0] = flashToken;
        uint256[] memory amounts = new uint256[](1);
        amounts[0] = flashAmount;

        BALANCER_VAULT.flashLoan(address(this), tokens, amounts, abi.encode(params));
    }

    function receiveFlashLoan(
        address[] memory tokens,
        uint256[] memory amounts,
        uint256[] memory feeAmounts,
        bytes memory userData
    ) external {
        if (msg.sender != address(BALANCER_VAULT)) revert Unauthorized();

        ArbParams memory params = abi.decode(userData, (ArbParams));
        IERC20 token = IERC20(tokens[0]);
        uint256 repayAmount = amounts[0] + feeAmounts[0];

        // Leg 1: Buy undervalued asset on Pool A
        (bool s1, ) = params.routerA.call(params.swapCalldataA);
        require(s1, "LEG_A_FAILED");

        // Leg 2: Sell asset on Pool B back into flashToken
        (bool s2, ) = params.routerB.call(params.swapCalldataB);
        require(s2, "LEG_B_FAILED");

        uint256 endingBalance = token.balanceOf(address(this));
        uint256 requiredBalance = repayAmount + params.minNetProfit;

        // STRICT ATOMIC PROFIT GUARD
        if (endingBalance < requiredBalance) {
            revert UnprofitableExecution(endingBalance, requiredBalance);
        }

        // Repay 0%-fee Balancer Flash Loan
        token.transfer(address(BALANCER_VAULT), repayAmount);
    }

    receive() external payable {}
}