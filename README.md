I build AI systems whose outputs can be checked, and the cryptography that does the checking: signed receipts, Merkle commitments, certificates that a separate verifier replays, and encrypted computation.

### Selected work

**[A Small Open Model for Public and Investment Decisions in Latin America](https://www.ladp.io/papers/a-small-open-model-for-public-decisions.pdf)** (paper, 53 pp., Nov 2026; [summary](https://www.ladp.io/en/insights/a-small-open-model-for-public-decisions))
A 9B open model (Qwen3.5-9B with LoRA) that takes every figure from a tool over a content-addressed snapshot of World Bank and V-Dem data.
- Every answer carries an Ed25519-signed DSSE receipt over RFC 9162 Merkle snapshots of its sources. The verifier shares no code with the producer.
- Budget allocations come from a deterministic core whose LP optima carry certificates checked in exact rational arithmetic.
- 0.880 strict accuracy on 300 held-out items, against 0.597 for the base model and 0.893 for Claude Opus given the same tools (the 95% interval of the difference includes zero).
- Also measures CKKS and two-party inference of a small classifier.
- Trained on a shared public A100 testbed whose operators can read every session, so every output left it as age-encrypted files.

**[qvac-wdk-bridge](https://github.com/0xcush/qvac-wdk-bridge)**: lets a small on-device model operate a self-custodial wallet without being trusted with it.
- The model proposes and deterministic code decides: amount and recipient must appear in the user's own message, then policy caps apply, then the user confirms, and only then does the wallet sign.
- x402 payments go through a signer that accepts exactly one EIP-3009 authorization shape and refuses any other typed data.
- Zero runtime dependencies, 65 tests.
