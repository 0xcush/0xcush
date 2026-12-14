ML and applied cryptography, focused on verifiable inference: model outputs bound to Ed25519-signed DSSE receipts over RFC 9162 Merkle commitments, LP/MILP optimality and infeasibility certificates checked in exact rational arithmetic, and private inference under CKKS and two-party computation.

### Selected work

**[clara](https://github.com/0xcush/clara)**, with the paper [A Small Open Model for Public and Investment Decisions in Latin America](https://www.ladp.io/papers/a-small-open-model-for-public-decisions.pdf) (53 pp., Nov 2026)
Qwen3.5-9B with LoRA, trained to take every figure from a tool over a content-addressed snapshot of World Bank and V-Dem data.
- Each answer carries an Ed25519-signed DSSE receipt over RFC 9162 Merkle snapshots of its sources, checked by a verifier that shares no code with the producer. Its test suite runs 2,335 tamper mutations against it.
- Budget allocations come from a deterministic core; LP optima carry certificates checked in exact rational arithmetic.
- 0.880 strict accuracy on 300 held-out items vs 0.597 for the base model and 0.893 for Claude Opus with the same tools (95% interval of the difference includes zero).
- CKKS and two-party inference of a small classifier, measured on CPU.
- Trained on a shared A100 testbed whose operators can read every session, so every output left it age-encrypted.

**[clara-receipts](https://github.com/0xcush/clara-receipts)**
The receipt layer from Clara as a standalone package: an in-toto Statement v1 in a DSSE envelope, signed with Ed25519, binding an answer to RFC 9162 inclusion proofs for each cited chunk, the model and adapter digests, the code commit and the solver's inputs, outputs and certificates.
- Strict RFC 8785 canonical JSON and RFC 9162 inclusion checking, both tested against external vectors.
- The verifier shares no code with the producer, enforced by an AST import test.
- A tamper suite of 2,335 schema-derived mutations: every one is rejected unless it re-signs a field only the signer asserts.

**[futuros-platform](https://github.com/0xcush/futuros-platform)**
An open data layer for 25 Latin American countries in which the build fails if a rendered number has no citation id. The same baked indicator files (260, no query database) serve a static site, a versioned OpenAPI 3.1 API and an MCP server.
- Sources whose licence forbids redistribution are cite-only; a gate fails the build if a baked value names one, has no citation, or is marked synthesised.
- The chat assistant compares every quoted value with its tool results before replying. Web text is sanitised and fenced so it cannot carry a corpus citation.
- A pre-registered 2x2 evaluation (prereg hash in the repo), blinded judges from two other model families, Holm-Bonferroni over a 17-test primary family. 707 rows scored, 10 unscorable rows dropped and counted.

### Notes

- [What a signed answer receipt proves, and what it doesn't](notes/what-a-signed-answer-receipt-proves.md)

### More

**[verified-discovery](https://github.com/0xcush/verified-discovery)**
A research pipeline on public biotech data where code, not a model, decides what is accepted.
- A deterministic verifier with 14 checks: every number in the prose must exist in the result, intervals must contain their estimates, randomness must be seeded, DOIs must resolve.
- An exact re-run from a clean directory, diffed at rtol 1e-6.
- Two reviewers from different model families, advisory only.
- 40 analyses so far (35 pre-registered) over ChEMBL, PubChem, gnomAD, ClinicalTrials.gov and others.
- An offline mode that refuses any request not already in the cache, so a replay provably used the original inputs.
