# AquaLedger — Phase 3 Checklist (deploy → repo → video → submit)

**Target:** submit ~16 Dec 2026. **Hard deadline:** 18 Dec 2026, 02:00
Africa/Lagos. Work the steps in order; verify each one before moving on.

> ⚠️ Steps 1–2 need Hardeymola present. The deploy key's 24-word
> mnemonic must be stored **by him** (password manager / written down)
> — never committed to the repo, never pasted in chat.

## 1. Create the deploy key

```sh
gnokey add aqualedger-dev
gnokey list   # note the g1... address — it becomes the realm's namespace
```

**Verify:** `gnokey list` shows the new `aqualedger-dev` key and its
`g1...` address. **Store the mnemonic now, before anything else.**

## 2. Fund the key (human step)

Go to **https://faucet.gno.land** in a browser, select the **Onyx**
testnet, paste the `g1...` address, solve the hCaptcha, submit. One
request is enough for the whole deployment.

**Verify:**

```sh
gnokey query bank/balances/<g1-address> \
  -remote https://rpc.latest.testnets.gno.land:443
```

Balance should be > 0 (one faucet request is 100–300 GNOT; the deploy
costs roughly 0.3–0.5 GNOT total).

## 3. Check the deployment machine can reach the testnet RPC

```sh
gnokey query bank/balances/<g1-address> \
  -remote https://rpc.latest.testnets.gno.land:443
```

**Verify:** the query returns (it doubles as the step-2 check). If the
RPC is unreachable from this VM, fall back to deploying from
Hardeymola's own machine using the same commands — the code and this
runbook are machine-independent.

## 4. Point the module at the address namespace

In `r/aqualedger/gnomod.toml`, set:

```toml
module = "gno.land/r/<g1-address>/aqualedger"
gno = "0.9"
```

**Verify:** `gno test -v .` still passes after the change (run from
`r/aqualedger/` with `GNOROOT` set per SETUP.md).

## 5. Deploy (AddPackage)

```sh
cd r/aqualedger
gnokey maketx addpkg \
  -pkgpath "gno.land/r/<g1-address>/aqualedger" -pkgdir . \
  -gas-fee 5000ugnot -gas-wanted 5000000 \
  -chainid onyx-1 -remote https://rpc.latest.testnets.gno.land:443 \
  aqualedger-dev
```

**Verify:** the transaction succeeds (hash returned). The testnet enables
a new package a few seconds after `addpkg`; if a call fails immediately,
wait and retry. If it stays unknown after a minute, check
https://gpas.latest.testnets.gno.land for the reason.

## 6. Seed the demo data (one-shot — immediately after deploying)

```sh
gnokey maketx call \
  -pkgpath "gno.land/r/<g1-address>/aqualedger" \
  -func "SeedDemoData" \
  -gas-fee 20000ugnot -gas-wanted 20000000 \
  -chainid onyx-1 -remote https://rpc.latest.testnets.gno.land:443 \
  aqualedger-dev
```

**Verify:** open `https://onyx.testnets.gno.land/r/<g1-address>/aqualedger`
— it should show 16 points, 10 countries, 9 Working / 4 Needs Repair /
3 Broken, 8 breakdown reports, 20 quality tests (4 failed), 2 repair
proposals. **Note:** seeding costs ~6.8M gas — the 20,000,000
`-gas-wanted` above is required; the standard 5,000,000 fails. A second
call panics — the data can only be seeded once.

## 7. Smoke-test the repair fund on testnet (optional but recommended)

Exact commands in SETUP.md §7: contribute 300,000 ugnot to point 4,
`MarkRepairFunded` proposal #1, `CompleteRepair` #1.

**Verify:** point 4 shows Working, pool 50,000 ugnot, proposal #1
Completed with 250,000 ugnot paid.

## 8. Smoke-test with a real call (optional)

Register one extra point (exact command in SETUP.md §8) and confirm it
appears on the live page. Detail pages live at
`https://onyx.testnets.gno.land/r/<g1-address>/aqualedger:<id>`.

## 9. Create the public GitHub repo and push

- Create a **public** repo on GitHub (name: `aqualedger`).
- Push this folder's contents: `README.md`, `SETUP.md`, `DEMO_SCRIPT.md`,
  `PHASE3_CHECKLIST.md`, `LICENSE`, `.gitignore`, `r/aqualedger/`.
- **Verify:** the repo is public, the README renders, the live testnet
  link in the README works (replace the `[TODO]` placeholder with the
  real URL), and no key/mnemonic/secret is in the repo (check
  `git log` and the file list — `.gitignore` blocks key files).
- Add the repo URL to the DoraHacks submission (step 11).

## 10. Record the final demo video

Follow [DEMO_SCRIPT.md](DEMO_SCRIPT.md). **Record against the LIVE
testnet link**, not local gnodev (a local recording is only a rehearsal
draft). Upload (unlisted YouTube link is fine).

**Verify:** video is ≤ ~3 minutes, shows the live URL on screen, covers
problem → registry → repair fund → why on-chain, and the link plays
without a login.

Then replace the demo-video `[TODO]` placeholder in README.md with the
real link.

## 11. Submit on DoraHacks

Go to the Gnome Tavern Hackathon page on DoraHacks and submit the entry
with: the live testnet link, the public GitHub repo link, the README,
and the demo video link.

**Verify:** the submission confirmation appears, and the entry is listed
under the hackathon's builds. **Submit by ~16 Dec** — not on deadline
day (18 Dec, 02:00 Africa/Lagos).

## After submission

- Keep the deploy key + mnemonic safe — the realm may need updates
  during judging (18–21 Dec).
- Do not re-seed or re-deploy over the submitted realm without noting
  it; if a fix is needed, make it a new, clearly-labelled update.
