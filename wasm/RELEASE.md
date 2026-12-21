# Releasing the WASM verifier

The WASM verifier is not a separate npm package: it ships as the
`confium/wasm` subpath of the `confium` npm package (whose root is the
Node.js native addon). The engine's `confium/confium` workflow
`.github/workflows/node-publish.yml` builds this tree (overlaid onto
`crates/confium-wasm`), installs it under `crates/confium-node/wasm/`,
and publishes `confium` with npm **trusted publishing** — no long-lived
`NPM_TOKEN` secret.

## First-time setup (do this once)

1. **First publish of `confium` on npm** — done manually by the
   package owner (npm trusted publishing cannot create a new package):

   ```sh
   cd crates/confium-node
   npm version "$(grep -m1 '^version = ' ../../Cargo.toml | cut -d'"' -f2)" --no-git-tag-version
   npm publish --access public
   ```

2. **Configure trusted publishing** on npm for `confium`:
   - Visit <https://www.npmjs.com/package/confium/access>
   - Under **Configured GitHub Actions**, add:
     - **Repository**: `confium/confium`
     - **Workflow**: `.github/workflows/node-publish.yml`
     - **Environment**: `npm`

## Subsequent releases

Every engine release (the Release workflow) triggers `node-publish.yml`;
the version guard skips a version that is already on npm, otherwise the
workflow builds the native binaries and this WASM verifier and publishes
`confium@<workspace version>`.

## Verifying a release

```sh
npm install confium
npm view confium --json | jq '.dist.attestation'
```
