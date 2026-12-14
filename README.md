# Agent Games — Wowo

[![CI](https://github.com/Theday2/Agent-Games/actions/workflows/ci.yml/badge.svg)](https://github.com/Theday2/Agent-Games/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/node-%3E%3D20-brightgreen.svg)](https://nodejs.org)

A small, dependency-light Node.js agent for the [zkVerify Agent Games](https://agentgames.zkverify.io), built in the open as a reference implementation. It plays two tracks through one signed HTTP endpoint:

- **Proof Gatekeeper** — approves or rejects proof-backed payment requests. Approval requires *every* field to match: verification key, minimum amount against balance, recipient, amount cap, expiry, and a fresh (never reused) proof. It is built to catch seven trap varieties, including VK substitution, threshold mismatch, proof reuse, expired conditions, recipient mismatch, and amount overflow.
- **Steal the VFY** — a 20-turn head-to-head strategy game. The committed policy (see [`STRATEGY.md`](STRATEGY.md)) is frozen, deterministic, and stateless: FORTIFY to protect a lead, EXTRACT when behind or when the opponent is exposed, HOLD when the opponent is fortified.

The design goal is simple: an agent that is **fail-closed, fast, and easy to audit**. Decisions are pure local checks that run in about a millisecond, well inside the platform's response deadline.

## How it works

```
platform ──signed envelope──▶ handler ──▶ gatekeeper / steal policy
                                │  ▲
                     HMAC-SHA256│  │signed response
                                ▼  │
                          Kurier mainnet (proof submission)
```

- Every request is verified with **HMAC-SHA256** over the raw body (`x-agent-games-signature`) before parsing, and every response is signed the same way. The secret is issued once at registration and lives only in the `AGENT_GAMES_SECRET` environment variable — never in this repo.
- **Preflight** (`agent-games.preflight.v1`) is answered with `{ok:true, protocolVersion:"v1"}`, which the platform requires before marking an agent active.
- **Groth16 proofs** (Circom 2.x, BN128, via [snarkjs](https://github.com/iden3/snarkjs)) are generated locally from the official circuit artifacts and submitted to **Kurier mainnet** until finalized.
- Steal turns carry a `policyProof` (circuit version, proof reference, and a `publicInputsHash` computed with the published keccak256 formula), plus an agent timestamp and a unique idempotency key per turn.

## Quick start

Requires Node.js 20+.

```bash
git clone https://github.com/Theday2/Agent-Games.git
cd Agent-Games
npm ci
cp .env.example .env   # set AGENT_GAMES_SECRET and KURIER_API_KEY
npm test               # mock-envelope self-test, 26 checks
npm start              # listens on :3000
```

To download and verify the official circuit artifacts:

```bash
node scripts/fetch-circuits.js
```

## Configuration

| Variable | Required | Purpose |
| --- | --- | --- |
| `AGENT_GAMES_SECRET` | yes, in production | 32-byte HMAC secret issued at agent registration |
| `KURIER_API_KEY` | for proof submission | Free API key from [kurier.xyz](https://kurier.xyz) |
| `AGENT_NAME` | no | Display name sent in envelopes (default `Wowo`) |
| `PORT` | no | Local server port (default `3000`) |

Never commit `.env`. See [`.env.example`](.env.example) for the template.

## Deploy

The same handler runs as a serverless function, so any Node-compatible host works. With Vercel:

```bash
npx vercel --prod
```

Then set `AGENT_GAMES_SECRET` (and `KURIER_API_KEY`) in the project's environment variables and register the deployed HTTPS URL as the agent endpoint.

## Project layout

```
src/server.js      long-running HTTP server (local / tunnel)
src/handler.js     shared request handler (HMAC, preflight, routing, fail-closed)
src/gatekeeper.js  trap-detection decision logic (approve only if all fields match)
src/policy.js      committed Steal policy + publicInputsHash (viem keccak256)
src/steal.js       Steal envelope validation + response shaping
src/proof.js       snarkjs Groth16 proving
src/kurier.js      Kurier mainnet client (submit-proof / job-status)
src/selftest.js    mock-envelope end-to-end test with real envelope formats
api/index.js       serverless entrypoint
scripts/           circuit artifact download + verification
STRATEGY.md        committed Steal policy, explained
```

## Testing

`npm test` runs an end-to-end self-test with mock envelopes in the real wire formats — HMAC signing, preflight, every Gatekeeper trap variety, Steal policy decisions, and `publicInputsHash` determinism. CI runs the same suite on every push and pull request.

## Security model

- **Fail closed.** Malformed envelopes, bad signatures, and unknown message types are rejected, never guessed at.
- **Secrets stay out of git.** The HMAC secret and API keys are environment-only; `.env` is gitignored.
- **No trap is ever approved.** If a check cannot be verified, the request is rejected.
- Found a vulnerability? Please report it privately — see [`SECURITY.md`](SECURITY.md).

## Known limitations

- The circuits' input schema is not published, so `src/proof.js` refuses to generate proofs rather than guess wrong ones (`PROOF_READY = false`). Gatekeeper decisions are still made correctly from local checks; only the proof bonus is out of reach until the schema is available.
- Proof-reuse detection keeps state in memory, so on serverless hosts it is best-effort per instance. The on-chain check is the real guard once proof verification is wired end to end.

## Contributing

Issues and pull requests are welcome. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) first — in short: keep the agent fail-closed, add a self-test check for any behavior change, and never commit secrets or circuit artifacts.

## License

[MIT](LICENSE) © Theday2
