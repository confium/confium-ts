# Releasing `@confium/confium`

`@confium/confium` is one npm package with two surfaces: the napi-rs
Node.js native addon at the package root and the multi-variant WASM
verifier at `@confium/confium/wasm`. This repository's
`.github/workflows/release.yml` builds both — it checks out the pinned
Confium engine, builds the native binaries on every platform, overlays
this repository's `wasm/` tree onto `crates/confium-wasm` for the WASM
package, assembles them into `crates/confium-node`, and publishes with
npm **trusted publishing** (OIDC — no long-lived `NPM_TOKEN` secret).

## Trusted publisher

Configured on npmjs.com for `@confium/confium`
(<https://www.npmjs.com/package/@confium/confium/access>):

- **Organization**: `confium`
- **Repository**: `confium/confium-ts`
- **Workflow**: `.github/workflows/release.yml`
- **Environment**: `npm`

## Releasing

Dispatch the workflow against the engine ref to publish (a tag such as
`confium-wasm-v0.10.15`, or `main`):

```sh
gh workflow run Release --repo confium/confium-ts -f engine_ref=<engine-ref>
```

The 4-hourly schedule resolves the newest `confium-wasm-v*` engine tag
(`engine-ref.txt` = `latest`) and skips when that version is already on
npm or predates the combined package. The npm version is stamped from
the engine workspace version (version law: patch = runtime).

## Verifying a release

```sh
npm install @confium/confium
npm view @confium/confium --json | jq '.dist.attestation'
```
