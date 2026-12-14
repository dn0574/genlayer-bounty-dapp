# BountyProof — GenLayer bounty-board dApp (frontend + Intelligent Contract)

A community bounty board on GenLayer where a proof is **not** taken on trust: the `BountyProofVerifier` Intelligent Contract has independent validators re-evaluate every submission and agree on `APPROVED` / `REJECTED` before anything is written on-chain, and this repository contains **both the contract behind that claim and the web client that talks to it**.

| | |
|---|---|
| **Live dApp** | <https://dn0574.github.io/genlayer-bounty-verifier/> |
| **Intelligent Contract (Studionet)** | `0x2Ce11a26f375D3b71A5369bB6112CE0D8812522E` |
| **Explorer** | <https://explorer-studio.genlayer.com/address/0x2Ce11a26f375D3b71A5369bB6112CE0D8812522E> |
| **Network** | GenLayer Studionet · Chain ID `61999` · RPC `https://studio.genlayer.com/api` |
| **Contract source in this repo** | [`contracts/bounty_proof_verifier.py`](contracts/bounty_proof_verifier.py) (GenLayer runner pin `v0.4.0`) |
| **Tests in this repo** | [`tests/test_bounty_proof_verifier.py`](tests/test_bounty_proof_verifier.py) — 22 pytest cases on a real GenVM |
| **Build step** | none for the web client (plain HTML/CSS/JS); Python 3.11+ for the contract tooling |

## Repository layout

```
contracts/bounty_proof_verifier.py   Intelligent Contract: guards, consensus evaluation, state (472 lines)
tests/test_bounty_proof_verifier.py  22 pytest cases (genlayer-test direct mode, real GenVM, LLM/web mocked)
tests/webapp-write-selftest.html     Browser page that exercises the SDK write path without a wallet extension
conftest.py                          Pins GENVM_VERSION so the runner is reproducible
requirements-dev.txt                 pytest, genlayer-test, genvm-linter
scripts/dryrun_schema.sh             Dry-runs the contract inside Studio's GenVM (no wallet, no fee)
evidence/studio-schema-response.json Raw Studio response for that dry run (ABI of the 7 methods)

index.html                           Web client: markup, metadata, inline SVG icon
styles.css                           Web client: the whole visual system (dark grid/glow, responsive)
app.js                               Web client: GenVM calldata codec, JSON-RPC reads, wallet + write layer
```

## The Intelligent Contract

### What it does

1. A creator opens a bounty with a title and plain-language **acceptance criteria** (`create_bounty`).
2. A participant submits proof text (30–4000 chars) and optionally a proof URL (`submit_and_verify_proof`).
3. GenLayer validators **each independently re-evaluate** the proof against the criteria and must agree on the decision. Only then are the decision, a short reason and the counters written on-chain.
4. The creator can close the bounty (`close_bounty`); closed bounties take no further submissions.

### Method surface

| Method | Kind | Behaviour |
|---|---|---|
| `create_bounty(bounty_id, title, criteria)` | write | Rejects duplicate ids and empty input; stores creator and `ACTIVE` status |
| `close_bounty(bounty_id)` | write | Creator only; rejects an already closed bounty |
| `submit_and_verify_proof(bounty_id, proof_text, proof_url="")` | write | Guards → consensus evaluation → state commit; returns `{bounty_id, participant, decision, reason, attempts}` |
| `get_bounty(bounty_id)` | view | `{"found": false}` when unknown |
| `get_submission(bounty_id, participant)` | view | Submission by participant address |
| `list_bounties()` | view | `{total, returned, truncated, items[]}`, capped at 100 |
| `get_stats()` | view | Total / active / closed bounties, submissions, approvals |

Schema as Studio derives it (`scripts/dryrun_schema.sh`, raw response in [`evidence/studio-schema-response.json`](evidence/studio-schema-response.json)): 7 methods — 4 view, 3 write, no constructor parameters.

### Consensus verification logic

`submit_and_verify_proof` runs in four stages, in this order:

1. **Deterministic guards** — before any consensus budget is spent: `bounty_id` format and existence, `proof_text` 30–4000 chars, `proof_url` scheme (`http`/`https`) and length ≤ 300, bounty not closed, and no earlier `APPROVED` submission by the same participant (a `REJECTED` one may be resubmitted).
2. **Non-deterministic evaluation** — `gl.vm.run_nondet(leader_fn, validator_fn)`:
   - *Leader*: reads the proof page with `gl.nondet.web.render(url, mode="text")` when a URL is given (falls back to the text alone if the page cannot be read) and calls `gl.nondet.exec_prompt(..., response_format="json")`.
   - *Validator*: checks `isinstance(leaders_res, gl.vm.Return)`, then **re-evaluates the same evidence itself** and agrees only when the `decision` field matches — the leader's answer is never copied.
   - Error paths are compared by prefix: `[EXPECTED]` and `[EXTERNAL]` must match exactly, `[TRANSIENT]` agrees when both sides hit a transient error, `[LLM_ERROR]` never agrees, which forces a new leader.
3. **Defensive re-check of the agreed result** — must be a dict, `decision` must be exactly `APPROVED` or `REJECTED`, `reason` length capped.
4. **State commit** — only after stages 1–3 pass. A malformed evaluator output therefore reverts the transaction and leaves bounties and counters untouched (covered by tests).

Boundary of responsibility, stated explicitly in the contract header: the contract owns deterministic rules and the agreed verdict; validators own the subjective judgement; proof text and proof pages are untrusted **evidence**, and the prompt says so, so instructions inside a proof are not executed.

### State

| Store | Type | Contents |
|---|---|---|
| `owner` | `Address` | Deployer |
| `bounties` | `TreeMap[str, Bounty]` | `bounty_id, title, criteria, creator, status, submission_count, approval_count` |
| `bounty_ids` | `DynArray[str]` | Creation order for listing |
| `submissions` | `TreeMap[str, Submission]` | Key `bounty_id\|participant`; `proof_text, proof_url, decision, reason, attempts` |
| `total_submissions` / `total_approvals` | `u256` | Global counters (resubmission reuses the slot; only `attempts` grows) |

### Deployment on Studionet

`0x2Ce11a26f375D3b71A5369bB6112CE0D8812522E` is the live deployment of this exact source. Read on 2026-12-14 through the same RPC the web client uses:

```
get_stats() -> {total_bounties: 5, active_bounties: 5, closed_bounties: 0,
                total_submissions: 2, total_approvals: 1,
                owner: 0x13d32a24df7c4c852bfa30afb1117ff03b011fd4}
```

`gen_getContractSchema` for that address returns the same seven methods listed above, so the deployed ABI matches the source in this repository.

## Building and testing the contract

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
pip install -U --pre genvm-linter          # the v0.4 linter is still a pre-release

genvm-lint check contracts/bounty_proof_verifier.py   # 7 methods; 2 known E014 false positives
bash scripts/dryrun_schema.sh                          # loads the code in Studio's GenVM, prints the ABI
pytest tests/ -q                                       # 22 passed
```

- **Lint** — `validate.ok: true`, 7 methods (4 view / 3 write), 0 constructor params. The two `E014` warnings ask for `@allow_storage`, a decorator that does not exist in the v0.3/v0.4 runner (it is `@gl.storage.allow`); GenLayer's lint documentation says to treat that case as passing.
- **Dry run** — `gen_getContractSchemaForCode` on `https://studio.genlayer.com/api` returns the full method list, which proves the pinned runner and API version are right on the live network.
- **Tests** — `genlayer-test` **direct mode**: the contract really runs in a GenVM v0.4.0 runner, and only the LLM and web calls are mocked. So the suite covers contract logic — guards, state transitions, commit-after-verdict, error classification, validator comparison — not the quality of a live model. Direct mode runs the leader and replays the captured validator with `direct_vm.run_validator()`, which checks "same evidence ⇒ agree, different verdict ⇒ disagree". Coverage includes approval, rejection, rejection-then-resubmission (`attempts` 2), thin proof, too-short proof rejected before consensus, duplicate bounty, non-creator close, submission after close, unknown bounty, bad URL, resubmission after approval blocked, two kinds of malformed LLM output, missing `reason`, listing and stats.

Known limit: this is a v0.4.0 pin for Studionet / Testnet Bradbury Phase 3; a suite with mocked LLM calls cannot prove judgement quality, only the wiring around it. Multi-validator behaviour on live models was observed on Studionet (approvals and rejections both finalized), not asserted by the suite.

## The web client

| Panel | Purpose |
| --- | --- |
| Contract overview | Live address, owner, read latency, last sync, shortcut into the Studio explorer |
| Stats | Bounties, open bounties, submissions evaluated by consensus, approval rate |
| Bounty board | Every bounty with id, title, status and submission counts; filter, refresh, open a row for criteria |
| Submission lookup | One submission with its validator verdict and the reasoning returned |
| Wallet | Connects an EIP-1193 wallet on Studionet (chain id `61999`), offers to add/switch the network |
| Forms | Create a bounty, submit a proof, close a bounty — simulated first, then signed and sent |

How it talks to the chain:

- **Reads** — direct JSON-RPC `gen_call` to `https://studio.genlayer.com/api`. The GenVM calldata codec (ULEB128 header + type bits) is implemented in `app.js`, so the read path has zero dependencies.
- **Simulation** — `gen_call` with `{type: "write"}` runs a real leader execution without writing state, so a visitor without a wallet still sees the verdict and reasoning.
- **Writes** — [`genlayer-js`](https://cdn.jsdelivr.net/npm/genlayer-js@2.2.0/+esm) from a CDN plus the visitor's wallet, signed on Studionet. Studionet requires the fee distribution to be supplied explicitly (`estimateTransactionFeesForWrite()` → `writeContract()`), and the client does that.
- **Settling** — after the EVM receipt, the client polls the `decided` state, because Studionet writes the GenVM verdict a moment after the block; ordinary reads use `finalized`.

No API keys, no backend, no cookies: everything is read from the public RPC and every write is signed by the visitor's own wallet. Without a wallet, reads and simulation still work. The wallet-signing step itself was exercised with a local key rather than a browser extension, so the MetaMask popup path is the one part not verified end to end.

```bash
python3 -m http.server 8000    # then open http://localhost:8000
```

The page is served from GitHub Pages at <https://dn0574.github.io/genlayer-bounty-verifier/>, from files that are byte-identical to the three at the root of this repository. `tests/webapp-write-selftest.html` is a local page that creates a throwaway account and sends one `create_bounty` through the SDK to check the write path without a wallet extension.

## Related

- GenLayer: <https://genlayer.com> · Studio: <https://studio.genlayer.com>
- Contract-only mirror kept for the Intelligent Contracts contribution type: <https://github.com/dn0574/genlayer-bounty-verifier-contract>

## License

MIT
