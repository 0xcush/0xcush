# What a signed answer receipt proves, and what it doesn't

*December 2026. Code: [clara-receipts](https://github.com/0xcush/clara-receipts). Context: the
[Clara paper](https://www.ladp.io/papers/a-small-open-model-for-public-decisions.pdf), §6.*

Clara answers budget and policy questions with a small model that is not allowed to produce a figure of its
own. Every number comes from a tool call over a snapshot of World Bank and V-Dem data, or from a
deterministic solver. A receipt is what lets someone other than us check that afterwards. This note is about
the line between what the receipt actually proves and what it only records, because that line is easy to
blur and the blurred version is the one that gets quoted.

## The format

A receipt is an in-toto Statement v1 inside a DSSE envelope, signed with Ed25519. The statement's subject is
the SHA-256 of the answer's canonical text. The predicate binds the question digest, the snapshot (Merkle root,
tree size and a snapshot id over the whole manifest), each cited chunk with an inclusion proof, the model and
adapter digests, the code commit, and for every solver call the digests of its input, output and certificate.

Three choices matter more than they look:

- **DSSE signs `PAE(payloadType, payload)` over the exact payload bytes.** No canonicalisation step sits
  between the signature and the content, so producer and verifier can't disagree about what was signed. The
  payload is still RFC 8785 JSON, but that's for reproducibility, not for the signature.
- **No timestamp.** Ed25519 is deterministic, so the same inputs and key give byte-identical envelopes. That
  makes receipts reproducible and testable. It also means a receipt says nothing about *when*, which comes
  back below.
- **The verifier shares no code with the producer.** It has its own JCS, its own Merkle code and its own
  DSSE parsing. A test checks both packages' imports by AST and runs the verifier with the producer made
  unimportable. A bug that both sides share is the one a test suite can't see, so the only defence is to not
  share code.

## What is proven

Assume Ed25519 is EUF-CMA secure, SHA-256 is collision resistant, and the verifier has the signer's real
public key. Then two things hold.

**Integrity and origin of every bound field.** A verifying receipt was signed by the key holder over exactly
these bytes. Changing any field without the key is a forgery. Given the artefacts (question, answer, solver
input, output and certificate), each bound digest pins its file up to a SHA-256 collision.

**Inclusion of each cited chunk.** For every citation the verifier recomputes the leaf hash from the chunk id
and chunk digest, then checks the inclusion proof against the *signed* root and *signed* tree size with the
algorithm of RFC 9162 §2.1.3.2, applied strictly: a tree size of 0, a negative or out-of-range index, or a
path with elements left over or missing all fail.

The tree size being signed is not a formality. An inclusion proof on its own doesn't always pin the size of
the tree it came from. Leaves 0 to 3 of a 5-leaf tree have the same proof shape in trees of 6, 7 and 8
leaves. If the receipt signed only the root, the proof would still be checked against a size the verifier
had to assume. Signing root and size together closes that gap. With the full manifest, the verifier also
recomputes the leaves, their order, the root and the snapshot id.

## What is not proven

This list is longer than the first one, and it should be.

- **That the answer is right.** A citation shows that a chunk was in the snapshot. It doesn't show that the
  answer follows from it, or that the right chunks were cited.
- **That the named model produced it.** `weights_sha256`, `adapter_sha256` and `code_commit` are the signer's
  statement of what it ran. Nothing checks that this model and commit produced the answer. Proving that
  would take something like a zkVM proof of inference, which is out of scope here.
- **When.** There is no timestamp, freshness, ordering or revocation. A receipt can be replayed, and an old
  one for the same question can't be told apart from a new one.
- **Anything after key compromise.** Whoever holds the key can sign anything, including backdated
  receipts. Without a transparency log or a trusted timestamp, receipts made before and after a compromise
  look the same.
- **Optimality of the solver result.** The receipt binds the certificate's bytes. Checking the certificate
  is the solver verifier's job, which replays it in exact rational arithmetic, separately.
- **Where the sources came from.** The snapshot proves what was hashed, not that the documents are
  authentic.

One more category is worth naming on its own: **fields only the signer asserts.** A dishonest key holder can
change, undetected, anything nothing outside the receipt pins: the model name, the code commit, which chunks
are cited and in what order, and spans within a chunk. The tamper suite asserts this split instead of
hiding it. Re-signed mutations of those fields are expected to verify, and re-signed mutations of
everything else must not.

## How the checks are tested

The tamper suite generates its mutations from the JSON schemas, so a field added to the schema is mutated
without anyone remembering to write a test for it. There are 2,335 mutations in all: every envelope,
statement and predicate field (unsigned, and re-signed with the real key), artefact bytes, the snapshot
manifest, and the inclusion proofs. The Merkle code is also checked against transparency-dev/merkle's
inclusion probes, and the JCS code against the RFC 8785 reference vectors.

None of this is a separate claim. The proofs above are arguments on paper, not machine-checked, and the
tests are evidence that the code implements the checks the arguments assume.

## What it costs

Measured on the 224 receipted answers of the 9B adapter on the held-out set, with a throwaway key on a shared
VPS CPU (paper, Table 9):

| | median | p95 |
|---|---|---|
| Envelope size | 2,908 bytes | 5,120 bytes |
| Sign | 1.65 ms | 3.76 ms |
| Verify, including recomputing the snapshot manifest | 45 ms | 74 ms |

Those receipts bind 114 solver outputs that were computed on the A100 training host and recomputed on the
VPS to the same output hash. That is a small but real piece of evidence that the solver is deterministic
across machines, which the rest of the design assumes.

## What would close the gaps

The two cheapest additions are a trusted timestamp and an append-only log of issued receipts. Together they
would cover time, replay and post-compromise ambiguity, without changing the receipt format: an in-toto
Statement in DSSE is what Sigstore bundles already carry. Proving which weights ran is a different and much
harder problem, and the honest position for now is to say so in the receipt's own documentation, which this
note does.
