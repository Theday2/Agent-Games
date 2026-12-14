# Contributing

Thanks for your interest in improving this agent. It is a small project, so the process is intentionally lightweight.

## Ground rules

- **Keep it fail-closed.** Malformed envelopes, bad signatures, and unknown message types must be rejected, never guessed at. A change that approves a request it cannot fully verify will not be merged.
- **Never commit secrets.** The HMAC secret, API keys, `.env`, and downloaded circuit artifacts stay out of git.
- **Deterministic policy.** The Steal policy in `STRATEGY.md` is committed and frozen for the season. Propose policy changes in an issue first, with reasoning, rather than changing behavior silently.

## Development

```bash
npm ci
npm test        # 26-check mock-envelope self-test; must stay green
npm start       # local server on :3000 (needs .env, see .env.example)
```

- Add or update a check in `src/selftest.js` for any behavior change.
- Keep dependencies minimal — the runtime currently needs only `snarkjs` and `viem`.
- Match the existing code style: plain CommonJS, small focused modules, comments that explain *why*.

## Pull requests

1. Fork, branch from `main`, and keep the change focused.
2. Make sure `npm test` passes locally.
3. Describe what changed, why, and how you verified it.

## Issues

Bug reports and ideas are welcome. For security issues, please follow [`SECURITY.md`](SECURITY.md) instead of opening a public issue.
