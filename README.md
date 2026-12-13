I work on AI and cryptography, mostly where the two meet: local models that can act on a self-custodial wallet without being trusted with it.

### Work

- **[qvac-wdk-bridge](https://github.com/0xcush/qvac-wdk-bridge)**: wallet tools for on-device models, built on Tether's QVAC and WDK. The model proposes a transfer; deterministic code checks the shape, the policy and that the amount and recipient came from the user's own message; the user confirms; only then does the wallet sign. x402 payments go through a constrained EIP-3009 signer that refuses any other typed data. Zero runtime dependencies, 65 tests.
- **[Atitlan.ai](https://github.com/0xcush/Atitlan.ai)**: an autonomous research loop, built on karpathy/autoresearch, pointed at Lake Atitlán in Guatemala, starting with satellite-based early warning for cyanobacteria blooms.

### Upstream

Bug reports and design proposals on [tetherto/qvac](https://github.com/tetherto/qvac/issues?q=is%3Aissue%20author%3A0xcush) and [tetherto/wdk](https://github.com/tetherto/wdk/issues/141), for example:

- [qvac#6296](https://github.com/tetherto/qvac/issues/6296): LoRA fine-tuning through the REST API silently left the K and V adapters untrained above a 128-token context. Traced to the engine's attention path and confirmed on the adapter tensors.
- [qvac#6297](https://github.com/tetherto/qvac/issues/6297): a context length that is not a multiple of 128 hit an engine assert and aborted the worker instead of returning a validation error.
