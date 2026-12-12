# RWAz | When a private asset should move

Design note, 12 December 2026. Source baseline `0f69d94f0da4`.

**Decide which record settles a transfer before minting anything.** A collectible can follow the holder of a scarce coin. A title with restrictions needs a transition that checks the recipient, the current owner and the object's state. Those are different products.

| Use | Recommended representation | Required test |
| --- | --- | --- |
| Transferable collectible | One native shielded token type per item, one unit ever issued | Wrong issuer and second mint fail. A second wallet can discover and spend the item. |
| Restricted title | [Object registry](../contracts/rwa_registry.compact) with a transfer rule that consumes fresh [recipient authorization](../contracts/accredited_transfer.compact) | Unapproved, expired, frozen and encumbered cases cannot finalize a change of title. |
| Proof of a qualification | Holder-bound, revocable presentation | Transfer of a collectible cannot convey a person's qualification. |

## Experiment for a collectible

The [shielded token tutorial](https://docs.midnight.network/tokens/shielded-token) explains the coin operations. Choose a unique, opaque domain for each item. The issuer contract and domain determine the token color. A fresh coin nonce distinguishes outputs of the same type. It cannot by itself enforce scarcity. Require an authorized issuer, amount one, a permanent issuance guard and a review of every other mint or upgrade path. A burn must not silently reopen issuance.

Shielded transfers can travel directly between wallets. [The proposed native shielded standard](https://github.com/midnightntwrk/midnight-improvement-proposals/blob/443d8bae9510bd5d22c29a68895167b943feb530/mips/mip-0011-native-shielded-token.md) describes that behavior. If the asset must obey a restriction on every transfer, avoid issuing a bearer representation that bypasses the authoritative check. Keep an optional receipt separate from title.

Publishing a unique color, image or metadata event can identify a rare item. Keep sensitive object descriptions private. [The metadata proposal](https://github.com/midnightntwrk/midnight-improvement-proposals/blob/443d8bae9510bd5d22c29a68895167b943feb530/mips/mip-0018-on-chain-token-metadata.md) describes public display information. Verify support in the target wallet. For two-wallet delivery, test recipient encryption, independent synchronization, restart and onward spend.

## First transfer rehearsal

Bind the approval to the object, current state version, intended new holder, policy digest, network, contract, operation and deadline. Verify it in the authoritative transfer or an atomic composition. Require fresh freeze and status information. Show a successful transfer, then a rejected retry and unchanged title after failure. The accreditation skeleton and registry are separate source files. Their existence alone does not establish that enforcement.

All three original contracts stopped at their language declarations under [Compact 0.37.0](https://docs.midnight.network/relnotes/support-matrix). On temporary copies with updated language declarations, the registry and credential file compiled with `--skip-zk`. The accredited transfer still needs a curve-specific scalar migration in its signing dependency. No transaction or real asset was involved.
