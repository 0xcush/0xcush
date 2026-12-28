ML and applied cryptography, focused on verifiable inference: model outputs bound to Ed25519-signed DSSE receipts over RFC 9162 Merkle commitments, LP/MILP optimality and infeasibility certificates checked in exact rational arithmetic, and private inference under CKKS and two-party computation.

### Selected work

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
