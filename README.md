# Tavern Quests — a quest board realm for the Gnome Tavern

**Tavern Quests** is a Gno.land realm that turns the tavern's notice board
into an on-chain quest board:

1. **Post a quest** — anyone posts a quest title and stakes a GNOT bounty.
   The bounty is escrowed by the realm itself.
2. **Claim it** — a travelling gnome claims the open quest (the poster
   can't claim their own).
3. **Complete it** — the poster confirms the work and the escrowed bounty
   is paid to the claimer in the same transaction.
4. **Or cancel it** — while a quest is still open, the poster can cancel
   and get the full bounty refunded.

Every state change is a real transaction on the Gno.land testnet, and the
board is readable by anyone in a browser through the realm's `Render`
function on gnoweb — no wallet needed to look.

Built for the **Gnome Tavern Hackathon** (Gno.land, on DoraHacks) by
DoraHacks user `nianxu039`.

## Layout

```
r/tavernquests/
  tavernquests.gno        the realm (post / claim / complete / cancel / render)
  tavernquests_test.gno   unit tests: full quest cycle, cancel-refund, render
  gnomod.toml             module gno.land/r/g1qpg4sq9gx7eh9hps93zg6hv064ntxdh43t73c6/tavernquests (deployed path)
```

## Run the tests

Requires the Gno toolchain v1.8.0 (`gno`, `gnokey`, `gnodev` binaries and
a git checkout of gnolang/gno as `GNOROOT` — the release tarball omits
`gnovm/stdlibs/std` via export-ignore, so use `git clone --branch v1.8.0`).

```sh
export PATH="$HOME/.gno/bin:$PATH"
export GNOROOT=/path/to/gno-checkout
gno test ./r/tavernquests/
```

## Deploy to the Onyx testnet

```sh
# 1. Create a key (local)
gnokey add tavernquests-deployer

# 2. Fund it from the faucet: https://faucet.gno.land (Onyx testnet)

# 3. Claim a user namespace / deploy under your address, then:
gnokey maketx addpkg \
  -pkgpath "gno.land/r/<your-address>/tavernquests" \
  -pkgdir ./r/tavernquests \
  -gas-fee 1000000ugnot -gas-wanted 5000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
  tavernquests-deployer
```

Network: Onyx testnet, chain ID `onyx-1`, RPC
`https://rpc.onyx.testnets.gno.land`.

## Status

- [x] Realm written (escrowed bounties, claim/complete/cancel lifecycle)
- [x] Unit tests for the full lifecycle
- [x] Testnet deployment (Onyx testnet, deployed 2026-12-09; full
      post / escrow / claim / complete / payout cycle verified on-chain)
- [x] Demo video (72s, English subtitles)
- [x] DoraHacks submission (https://dorahacks.io/build/55147)

## License

MIT
