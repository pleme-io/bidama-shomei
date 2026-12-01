# The bidama name ledger

Every bidama and level in this repository has a row here, carried from pleme-io/blue's `bidamas/NAMES.md` when the bidama moved.

## The ledger

| name | kanji | gloss | swept | verdict | note |
|---|---|---|---|---|---|
| `shomei` | 署名 | signatures and hash chains — Ed25519 sign/verify, BLAKE3 hashes, tamper-evident chains, over the runtime's pure `crypto` layer | 2026-09-24 | KEEP_WITH_NOTE | The plain noun for the subject (署名 = signature, as in 電子署名). Clean with controls (`shikumi` = 1467 files, `caixa` = 138 dirs): `shomei` 0 content hits, 0 repo dirs, 0 design docs, 0 `keywords.tlisp` or `org.yaml` rows; near-homophone `shoumei` (証明, proof) 0 and 証明 0; `署名` appears once, in vendored `ansible-ui` Japanese locale strings (the same gloss, not a claim). **Sibling to `angou` by contrast:** angou (暗号, cipher) is the classical curriculum and says none of it is secure; shomei encrypts nothing, so a cipher word would teach a falsehood. **Near-homophone inside the distribution:** `seimei` (生命, cellular automata) shares the `-mei` ending; the first mora differs (sho/sei) and neither is a substring of the other, so search separates them. **Adjacent SENSE, recorded rather than merged:** `tameshi` (Rust attestation library: layer types, 3-leaf Merkle, Ed25519, HeartbeatChain) and the fleet's `OutcomeReceipt` chains chose the same pair (BLAKE3 + Ed25519) independently; shomei is the blue primitive surface, not an attestation model. `sign` is kazu's, so every definition names its role (`sign_message`, `hash_message`, `chain_*`). |
