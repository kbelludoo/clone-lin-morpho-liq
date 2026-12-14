# clone-lin-morpho-liq

Experimental **LIN** clone of Morpho Blue `liquidate` leftover
(uint64-scale LIF compose + `_isHealthy` maxBorrow + seize from repaid assets).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [morpho-org/morpho-blue](https://github.com/morpho-org/morpho-blue) `a4e7e59d1260200a3e40ada6de1a4414d151ac25`
  - `src/Morpho.sol` sha256 `bc0f0e49d54ccc94557b20b1a1d962f6b64bb3cd7c57c1e74f76e51a47ffa0f6` blob `ab064b646bf161b1510e2575a99412cdc2a43ebb` (GPL-2.0-or-later)
  - `src/libraries/ConstantsLib.sol` sha256 `d6010ca18f06c16d82fbf8c798ee0e59c7af0ff603f5a63234b33d8254cf6c89` blob `4545b657b5c3b1ed1497aa949960d5434c554bfc` (MIT)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_morpho_liq.lin`](src/lin_morpho_liq.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/morpho_liq_c11.c`](test/oracles/morpho_liq_c11.c)
- **Transpilable kernel:** [`test/oracles/morpho_liq_kernel.c`](test/oracles/morpho_liq_kernel.c)
- **Proofs (lin-open only):** `examples/morpho_liq/` and `make morpho-liq-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/uint128/mapping/Yul/keccak/ecrecover/unchecked/SharesMathLib/ORACLE_PRICE_SCALE=1e36. Not a production Morpho Blue liquidator.

Named goldens (uint64-scale leftover of `liquidate`):

| id | inputs | result |
|---|---|---|
| lif(0) | leftover of MAX_LIF cap of raw 14285 | **11500** |
| lif(7700) | leftover of 77% LLTV | **10741** |
| lif(8600) | leftover of 1/(1-0.3*(1-0.86)) | **10438** |
| lif(9150) | leftover of 91.5% LLTV | **10261** |
| lif(9999) | leftover of near-WAD inner floor 0 | **10000** |
| lif(10000) | leftover of MAX_LLTV_EXCEEDED | **0** |
| inner(8600) | leftover of CURSOR.wMulDown(WAD-lltv) | **420** |
| denom(8600) | leftover of WAD-inner | **9580** |
| quoted(1000, 10000) | leftover of price 1.0 | **1000** |
| maxb(1000, 10000, 8600) | leftover of 86% LTV | **860** |
| healthy 860 / 861 | leftover of HEALTHY_POSITION invert | **1 / 0** |
| seize(1000, 8600, 10000) | leftover of 4.38% incentive | **1043** |
| apply unhealthy 1721 borrowed | leftover of seize<=coll | **1043** |
| WAD / I64MIN / healthy / underflow | leftover of uint256 | **ok=0** |

collateral, price, lltv, borrowed and repaid are function arguments (Solidity uses storage + oracle + shares).
Distinct from SharesMathLib leftover, MathLib wTaylorCompounded leftover, and AdaptiveCurveIRM leftover.

## Reproduce proofs (in lin-open)

```
make morpho-liq-proof
```

## Not claimed

uint256 / uint128 / mapping / Yul / keccak256 / ecrecover / unchecked / SharesMathLib virtual shares / oracle 1e36.
LIN replacing Morpho or the EVM. TVL or dollar savings. zk soundness.
