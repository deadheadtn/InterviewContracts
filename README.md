<p align="center">
  <img src="docs/banner.jpg" alt="InterviewContracts" width="100%" />
</p>

# InterviewContracts

![Solidity 0.6.x-0.7.x](https://img.shields.io/badge/Solidity-0.6.x--0.7.x-363636.svg)
![Security Auditing](https://img.shields.io/badge/focus-Smart%20Contract%20Auditing-crimson.svg)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A collection of Solidity (`>=0.6.0 <0.8.0`) smart contracts containing intentional security vulnerabilities and design flaws for smart-contract auditing practice and technical interviews.

> **Warning:** These contracts are intentionally vulnerable for security review exercises. Do **not** deploy them to production networks.

---

## Contract Inventory

| File | Description | Key Review Areas |
|---|---|---|
| [halborn.sol](halborn.sol) | Rebase/fee-on-transfer `HALBORN` token with LP staking and trading competition rewards | Reflection accounting, LP staking rewards, privileged admin controls |
| [MyToken.sol](MyToken.sol) | Variant of the `HALBORN` token bundled with inline `ERC20` and `SafeMath` | Transfer hooks, reward distribution, exclusion logic |
| [HalbornPool.sol](HalbornPool.sol) | Upgradeable liquidity pool (`Pool`) supporting mint, burn, cross-pool swaps, and oracle pricing | Upgrade initialization, oracle manipulation, swap accounting, emergency withdraw |
| [ERC.sol](ERC.sol) | Minimal `ERC20` implementation with `approveAndCall` | Allowance race conditions, callback safety |
| [Initializable.sol](Initializable.sol) | Proxy initializer guard base contract | Initialization front-running / re-initialization |
| [SafeMath.sol](SafeMath.sol) | Overflow-checked unsigned integer arithmetic library | Rounding / division precision |
| [interfaces/](interfaces/) | Protocol interfaces (`IERC20.sol`, `IFactory.sol`, `IOracle.sol`, `IPool.sol`, `ISettlement.sol`) | Interface & external call assumptions |

---

## Quick Audit Setup

```bash
# Static analysis with Slither
slither .

# Flatten / inspect storage layout or compile with Foundry
forge build --use 0.6.12
```

---

## Call Graphs

### `HalbornPool.sol`
![HalbornPool Call Graph](Halborn.png)

### `MyToken.sol`
![MyToken Call Graph](MyToken.png)

---

## Audit Review Template

When reviewing each contract, document findings using the following structure:

1. **Title & Severity** (Critical / High / Medium / Low / Informational)
2. **Risk Description** — Root cause and potential exploit impact
3. **Code Section** — File path, contract/function name, and line numbers
4. **Recommendation** — Concrete remediation and fixed code snippet

## License

[MIT](LICENSE)
