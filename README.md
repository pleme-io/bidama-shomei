# bidama-shomei

shomei (署名): signatures and hash chains — Ed25519 sign/verify, BLAKE3 hashes, tamper-evident chains, over the runtime's pure `crypto` layer

shomei (署名): a blue bidama: signatures and hash chains — Ed25519 sign/verify, BLAKE3 hashes, tamper-evident chains, over the runtime's pure `crypto` layer

## Use

In a project's Bluefile:

```
source("bidama-shomei", "github:pleme-io/bidama-shomei", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("shomei", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/shomei/shomei.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/shomei` with its history.
