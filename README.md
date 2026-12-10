# BountyProof — Frontend dApp

A single-page web client for the **`BountyProofVerifier`** GenLayer Intelligent Contract. Community bounties are posted on-chain and proofs are judged by AI-validator consensus, not by a centralized moderator. This repository holds the frontend only: plain HTML, CSS and JavaScript with no build step.

- **Live dApp:** https://dn0574.github.io/genlayer-bounty-verifier/
- **Contract (GenLayer Studionet):** `0x2Ce11a26f375D3b71A5369bB6112CE0D8812522E`
- **Backend contract repository:** https://github.com/dn0574/genlayer-bounty-verifier

## What the app does

| Panel | Purpose |
| --- | --- |
| Contract overview | Live contract address, owner, read latency and last sync time, with a shortcut into the Studio explorer. |
| Stats | Total bounties, open bounties, submissions evaluated by consensus, and the approval rate. |
| Bounty board | Lists every bounty with id, title, status and submission counts. Filter by id or title, refresh on demand, open a row for criteria and counts. |
| Submission lookup | Opens a single submission and shows the validator verdict together with the reasoning it returned. |
| Wallet | Connects an EIP-1193 wallet on Studionet (chain id `61999`), offers to add/switch the network, and shows the connected account. |
| Forms | Create a bounty, submit a proof, and close a bounty — each action is simulated first, then signed and sent from the wallet. |

## How it talks to the chain

- **Reads** — direct JSON-RPC `gen_call` to `https://studio.genlayer.com/api`. The GenVM calldata codec is implemented in `app.js`, so the whole read path runs with zero dependencies.
- **Simulation** — `gen_call` with `{ type: "write" }` performs a real leader execution without writing state, so a user sees the would-be verdict before spending a transaction.
- **Writes** — [`genlayer-js`](https://cdn.jsdelivr.net/npm/genlayer-js@2.2.0/+esm) loaded from a CDN plus the user's wallet, signed on Studionet. Studionet requires transaction fees to be supplied explicitly, and the client does that.

No API keys, no backend server, no cookies — everything is read from the public RPC endpoint, and every write is signed by the visitor's own wallet.

## Files

```
index.html   markup, metadata and the inline SVG icon
styles.css   the whole visual system (dark grid/glow theme, responsive layout)
app.js       config, GenVM calldata codec, RPC read layer, wallet + write layer, UI wiring
```

## Run locally

```bash
# any static server works — the page only needs ./styles.css and ./app.js
python3 -m http.server 8000
# then open http://localhost:8000
```

Opening `index.html` straight from the filesystem works for browsing, but wallet injection and module loading expect an `http(s)` origin.

## Deploying

The site is served by GitHub Pages from the `docs/` folder of the contract repository. To serve it from this repository instead, enable Pages for the branch root (Settings → Pages) and keep the three files at the top level, which is how they are laid out here.

## Related

- Contract source, tests and Studio deployment evidence: https://github.com/dn0574/genlayer-bounty-verifier
- GenLayer: https://genlayer.com · Studio: https://studio.genlayer.com

## License

MIT
