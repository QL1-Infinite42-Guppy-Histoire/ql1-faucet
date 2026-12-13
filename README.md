# QL1 Faucet

A simple faucet that gives away free QOM, the coin of QL1 — a retro-styled
front end in the spirit of the legendary 2010 Bitcoin faucet.

- Site: https://faucet.qql1.com
- English only, by design.
- This page is only a front end. It talks to the same Cloudflare Worker as
  the main 42 Chain & QL1 faucet
  ([42-faucet](https://github.com/QL1-Infinite42-Guppy-Histoire/42-faucet)) —
  same wallet, same rules. All amounts and state come from the Worker's
  `/status` endpoint; nothing is hardcoded here.

A community project, not affiliated with the chain operators. MIT licensed.
