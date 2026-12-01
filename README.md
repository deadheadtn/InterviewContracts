# InterviewContracts

A collection of Solidity (`>=0.6.0 <0.8.0`) smart contracts containing intentional security vulnerabilities and design flaws for smart-contract auditing practice and technical interviews.

> **Warning:** These contracts are intentionally vulnerable for security review exercises. Do **not** deploy them to production networks.

## Contract Inventory

| File | Description |
|------|-------------|
| [halborn.sol](halborn.sol) | Rebase/fee-on-transfer `HALBORN` token with LP staking and trading competition rewards |
| [MyToken.sol](MyToken.sol) | Variant of the `HALBORN` token bundled with inline `ERC20` and `SafeMath` |
| [HalbornPool.sol](HalbornPool.sol) | Upgradeable liquidity pool (`Pool`) supporting mint, burn, cross-pool swaps, and oracle pricing |
| [ERC.sol](ERC.sol) | Minimal `ERC20` implementation with `approveAndCall` |
| [Initializable.sol](Initializable.sol) | Proxy initializer guard base contract |
| [SafeMath.sol](SafeMath.sol) | Overflow-checked unsigned integer arithmetic library |
| [interfaces/](interfaces/) | Interfaces (`IERC20.sol`, `IFactory.sol`, `IOracle.sol`, `IPool.sol`, `ISettlement.sol`) |

## Screenshots

- [Halborn.png](Halborn.png)
- [MyToken.png](MyToken.png)

## Audit Review Template

When reviewing each contract, document findings using the following structure:

1. **Title & Severity** (Critical / High / Medium / Low / Informational)
2. **Risk Description** — Root cause and potential exploit impact
3. **Code Section** — File path, contract/function name, and line numbers
4. **Recommendation** — Concrete remediation and fixed code snippet

## License

[MIT](LICENSE)
