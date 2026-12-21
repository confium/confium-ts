# `@confium/confium/wasm` — WASM verifier package for Confium

Browser / Node.js **verifier** surface for [Confium](https://www.confium.org/).
WASM-bindgen surface, verifier-only by design. It ships as the `@confium/confium/wasm`
subpath of the [`@confium/confium`](https://www.npmjs.com/package/@confium/confium) npm package:
the package root is the Node.js native addon (server-side signing), and
`@confium/confium/wasm` is this multi-variant WASM verifier (web, bundler, node).

This README (and everything else in this directory) is canonical in
[confium/confium-ts](https://github.com/confium/confium-ts); the Rust
crate lives in the engine at `crates/confium-wasm`, and CI overlays
this tree onto it for the build and conformance gates.

> **Design principle:** browsers verify, servers sign. This crate exposes
> only the operations that a browser-side consumer needs to validate
> signatures, certificates, CMS envelopes, composite signatures, and
> transparency proofs. Signing, threshold session participation, and
> PKCS#11/OpenSSL provider dispatch all stay server-side — they have no
> place in a browser context.

## What's inside

| Module | What it verifies |
|---|---|
| `CompositeSignature` | PQ-migration composite signatures (Ed25519 + future ML-DSA-65). |
| `MerkleTree`, `InclusionProof` | RFC 6962 transparency log proofs. |
| `Predicate` | Attribute-based threshold policy DSL. |

## Usage (from JS/TS)

```js
import init, { verify } from "@confium/confium/wasm";

await init();

const ok = verify("CMP20-ECDSA-P256", publicKey, message, signature);
```

Per-subsystem entrypoints are available as `@confium/confium/wasm/transparency`,
`@confium/confium/wasm/signatif`, `@confium/confium/wasm/pki`, `@confium/confium/wasm/composite`,
`@confium/confium/wasm/pqc`; raw framework bindings as `@confium/confium/wasm/web`,
`@confium/confium/wasm/bundler`, `@confium/confium/wasm/node`.

## Crate features

Each `verify-*` feature gates a verifier subtree so consumers can
tree-shake. All are on by default for out-of-the-box ergonomics.

| Feature | Gates |
|---|---|
| `verify-composite` | `CompositeSignature` |
| `verify-transparency` | `MerkleTree`, `InclusionProof` |
| `verify-attributes` | `Predicate` |
| `threshold-pqc` (off by default) | `MlDsaVerifier` — standard ML-DSA (FIPS 204) verification, empty context. Verify-side only: browsers verify, servers sign. |

## Building

```sh
wasm-pack build crates/confium-wasm --target web --release --scope confium
```

Output lands in `crates/confium-wasm/pkg/`; this repository's `release.yml`
installs it under `wasm/` in the `@confium/confium` npm package tarball.

## License

BSD-2-Clause, same as the rest of the Confium workspace.
