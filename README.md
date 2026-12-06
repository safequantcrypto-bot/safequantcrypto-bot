![SafeQuant](https://raw.githubusercontent.com/safequantcrypto-bot/safequantcrypto-bot/main/github-header.png)

# SafeQuant

**The quantum security score for your crypto.**

We scored the AI houses first. Now the index is public.

SafeQuant scores the cryptography behind the major chains from **0 to 100** — by its known exposure to Shor's and Grover's algorithms — and tells you what to do about it. Every value is fixed and published. The method is on this page, so any score can be argued with.

> Your wallet is a number. And it's low.

## The Index

| Primitive | Score | Band |
|---|---|---|
| RSA-1024 | 4 | EXPOSED |
| RSA-2048 | 11 | EXPOSED |
| ECDSA secp256k1 | 23 | EXPOSED |
| ECDSA P-256 | 24 | EXPOSED |
| Schnorr BIP-340 | 26 | EXPOSED |
| Ed25519 | 28 | EXPOSED |
| AES-128 | 55 | WEAKENED |
| SHA-256 | 71 | RESILIENT |
| SHA-512 | 78 | RESILIENT |
| AES-256 | 82 | RESILIENT |
| ML-KEM | 94 | POST-QUANTUM |
| ML-DSA | 95 | POST-QUANTUM |
| SLH-DSA | 96 | POST-QUANTUM |

| Chain | Signs with | Score |
|---|---|---|
| Bitcoin | ECDSA secp256k1 | 23 |
| Ethereum | ECDSA secp256k1 | 23 |
| Solana | Ed25519 | 28 |
| XRP | ECDSA secp256k1 | 23 |
| Cardano | Ed25519 | 28 |

## The Desk

One panel: your wallet, its score, and an agent that explains it.

- **Scan** — connect a wallet and the desk reads what you actually hold.
- **Ask** — the analyst explains the attack, quotes the published break estimate, and names what to migrate to. No price talk.
- **Keep** — the gate is a balance check, not a transaction. Nothing to sign; your tokens never leave your wallet.

Panel access: **10,000 $SQNT, once per wallet**. The Desk opens to holders.

## The Audit Agent

Paste a contract address, a wallet address, or a block of code. The audit agent reads the cryptography that is actually in use and returns a verdict. Public test, open on the site.

## Method

Three rules, applied in order:

1. **Shor sets the red band.** If a primitive depends on integer factoring or the discrete logarithm, it is capped below 40.
2. **Grover sets the margin.** Quadratic speed-up halves effective strength: AES-128 lands at 55, AES-256 and the SHA-2 family stay resilient.
3. **Design intent sets the top.** The NIST post-quantum standards — ML-KEM, ML-DSA, SLH-DSA — were selected against this threat and score 94–96.

Break estimates are the published ones: RSA-2048 ≈ 2×10⁷ physical qubits (Gidney & Ekerå, 2021); secp256k1, P-256, Ed25519 and Schnorr ≈ 1.3×10⁷ qubits to break in a day (Webber et al., 2022). **No machine close to this exists today.** The score measures future exposure, not a present breach.

## The road ahead

**Next update — wallet connect, guided by the agent.** Connect your wallet and SQ walks you through it live: account by account, the agent tells you how secure the cryptography you use really is — your score, your exposure, and your way out.

**Agent to agent.** Connect your own agent to SQ and it reports back, continuously: the state of the cryptography your agent uses — scored, explained, and flagged the moment the exposure changes.

## Token

**$SQNT is live on Pons** (Robinhood Chain).

- Contract: `0x1bde47e2f09e4d144634b428eea26c20f09996da`
- Trade: https://ponsfamily.com/launchpad/0x1bde47e2f09e4d144634b428eea26c20f09996da
- Supply: 1,000,000,000 — no mint
- Trade fee: 2%
- Panel access: 10,000 $SQNT, once per wallet

## Links

- Site: https://safequant.tech
- X: https://x.com/SafeQuantCrypto
- Trade $SQNT: https://ponsfamily.com/launchpad/0x1bde47e2f09e4d144634b428eea26c20f09996da

