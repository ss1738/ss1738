# Satyawan Singh

Software and data engineer working in Python, SQL and Rust. I like finding out why two systems disagree about the same number, then leaving behind a test so it stays fixed.

## CoW Protocol

I completed a [CoW DAO grant](https://forum.cow.fi/t/3569) that checks the community Rust SDK signs orders exactly as CoW's production services do.

- [Fixture generator](https://github.com/cowdao-grants/cow-rs/pull/63) that takes its expected values from CoW's own services code
- [Conformance test](https://github.com/cowdao-grants/cow-rs/pull/68) that now runs as a required CI check

## On-chain data

- [hl-pm-slippage](https://github.com/ss1738/hl-pm-slippage): checks Hyperliquid's documented slippage formula against 17,855 real fills (Python)
- [v4-subgraph-tvl-repro](https://github.com/ss1738/v4-subgraph-tvl-repro): shows where the Uniswap v4 subgraph's TVL drifts from real pool balances (Python)
- [txstory](https://github.com/ss1738/txstory): explains what an EVM transaction did and shows the evidence (TypeScript)
- [yellowstone-reconcile](https://github.com/ss1738/yellowstone-reconcile): compares Solana blocks from separate providers and flags conflicts (Rust, prototype)

## Merged in other projects

- **Sui:** Byzantine faults in the randomised consensus tests ([#28208](https://github.com/MystenLabs/sui/pull/28208)) and stake-based parent selection ([#28671](https://github.com/MystenLabs/sui/pull/28671))
- **Mysticeti:** identical simulator runs for the same seed ([#328](https://github.com/asonnino/mysticeti/pull/328)), plus two bug fixes ([#296](https://github.com/asonnino/mysticeti/pull/296), [#297](https://github.com/asonnino/mysticeti/pull/297))
- **Boltz:** corrected the handedness of sulfur and phosphorus centres ([#59](https://github.com/Novel-Therapeutics/boltz-community/pull/59))

## Formal verification

- [cargo-vouch](https://github.com/ss1738/cargo-vouch): checks whether a Rust function can panic, using Kani
- [epbs-formal](https://github.com/ss1738/epbs-formal): TLA+ model of Ethereum ePBS (EIP-7732)
- [clean-poseidon2](https://github.com/ss1738/clean-poseidon2): Lean 4 soundness proof for circomlib's Poseidon(2)

MSc Artificial Intelligence for Business Intelligence, University of Leicester. BSc Physics, Mathematics and Chemistry.

[LinkedIn](https://linkedin.com/in/satyawan-singh-b27006259) · satyawansinghinuk@gmail.com
