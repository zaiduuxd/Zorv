# Troubleshooting

This guide covers common setup and sync problems in Zorv, the local-first peer-to-peer collaborative code and Markdown studio.

## Peers do not connect

1. Confirm the signaling server in `signaling/` is running and reachable.
2. Check that `VITE_SIGNALING_URL` points to the deployed signaling service when testing across devices.
3. If peers are behind a strict NAT or firewall, configure a TURN relay with `VITE_TURN_URL`, `VITE_TURN_USER`, and `VITE_TURN_PASS`.

## The web app does not load the engine

Rebuild the WebAssembly engine with `./engine/build_wasm.sh` and confirm that `web/src/worker/wasm/crdt_engine.js` and `crdt_engine.wasm` exist. Then run `npm run typecheck` from `web/` before starting the dev server.

## Local data looks stale

Zorv persists documents locally with IndexedDB. Reload the page first. If a test document is corrupt, clear site data for the local origin and rejoin the session so peers can sync a fresh copy.

## Reporting a sync bug

Include the browser, the number of peers, whether a TURN relay was used, and the smallest set of edits that reproduces the problem.
