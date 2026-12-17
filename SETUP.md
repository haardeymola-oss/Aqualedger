# AquaLedger — Setup & Deployment Notes

Researched from the official Gno.land documentation on 2026-12-06.
Sources: https://docs.gno.land/builders/getting-started/ ,
https://docs.gno.land/builders/quickstart/ ,
https://docs.gno.land/resources/gnoland-networks/ , and the official
repository https://github.com/gnolang/gno (examples + install script).

## Toolchain (installed in this VM, verified 2026-12-06)

| Tool | Version | Location |
| --- | --- | --- |
| `gno` | v1.8.1 | `~/.gno/bin/gno` |
| `gnokey` | v1.8.1 | `~/.gno/bin/gnokey` |
| `gnodev` | v1.8.1 | `~/.gno/bin/gnodev` |
| Go (host) | go1.27.4 linux/amd64 | `~/tools/go1.27.4/bin/go` |
| Gno source tree (GNOROOT) | tag `v1.8.1` | `~/tools/gno-src-v1.8.1` |

Install commands (official one-line installer):

```sh
curl -fsSL https://raw.githubusercontent.com/gnolang/gno/master/misc/install.sh | sh
export PATH="$HOME/.gno/bin:$PATH"
gno version && gnokey version && gnodev --help
```

> **GNOROOT gotcha:** the prebuilt binaries look for the Gno standard
> library under a build-machine path (`/__w/gno/gno`). Point `GNOROOT`
> at a checkout of the matching release tag or `gno test` fails with
> "package strconv is not in std":
>
> ```sh
> git clone --depth 1 --branch v1.8.1 https://github.com/gnolang/gno.git ~/tools/gno-src-v1.8.1
> export GNOROOT="$HOME/tools/gno-src-v1.8.1"
> ```

## Target network — the current testnet

| Item | Value |
| --- | --- |
| Network | **Onyx** (a.k.a. Test17) — the current Gno.land testnet, launched 2026-09-28, runs mainnet's code as its release candidate |
| Chain ID | `onyx-1` |
| RPC | `https://rpc.onyx.testnets.gno.land:443` |
| RPC alias | `https://rpc.latest.testnets.gno.land:443` (always points at the current testnet) |
| Web / explorer (gnoweb) | `https://onyx.testnets.gno.land` (alias `https://latest.testnets.gno.land`) |
| Faucet | https://faucet.gno.land — pick the current testnet (Onyx), paste your `g1...` address, submit. Rate-limited per address; one request is enough for deploy + test calls |
| Package-approval checker | `https://gpas.latest.testnets.gno.land` — look up the exact package path if a fresh deploy does not appear |

Mainnet (`gnoland-1`, `https://rpc.gno.land:443`) is **not** used for
this hackathon; the submission must live on the testnet.

## Local development

```sh
export PATH="$HOME/.gno/bin:$PATH"
export GNOROOT="$HOME/tools/gno-src-v1.8.1"
cd r/aqualedger

gno fmt ./...     # canonical formatting
gno lint ./...    # static checks
gno test -v .     # unit tests (11 tests, all passing as of the strengthening pass)
gnodev .          # local chain + gnoweb at http://localhost:8888/r/dev/aqualedger
```

To preview the seeded registry locally, recover gnodev's throwaway
default key (its mnemonic is printed in gnodev's log on startup) into
a temporary gnokey entry and call `SeedDemoData` against the local
node — **delete the temporary key afterwards; it is a throwaway dev
account, never the deploy key**:

```sh
gnokey add gnodev-default --recover --insecure-password-stdin
# stdin order: mnemonic, then password twice
gnokey maketx call -pkgpath "gno.land/r/dev/aqualedger" \
  -func "SeedDemoData" \
  -gas-fee 20000ugnot -gas-wanted 20000000 \
  -chainid dev -remote http://127.0.0.1:26657 \
  --insecure-password-stdin gnodev-default
gnokey delete gnodev-default --yes --force --insecure-password-stdin
```

Seeding costs ~6.8M gas (16 points + reports + tests + proposals), so
it needs a higher `-gas-wanted` than ordinary calls — the default
5M is not enough. Detail pages live at `/r/dev/aqualedger:<id>`,
e.g. `http://localhost:8888/r/dev/aqualedger:4`.

The realm module path for local development is
`gno.land/r/dev/aqualedger` (see `r/aqualedger/gnomod.toml`). On a
shared network, deployments live under the deployer's own address-based
namespace, so the module path changes in Phase 3 (below).

## Phase 3 — exact deployment steps (NOT done yet)

1. **Create a dedicated testnet key** (development-only; never reuse
   for real funds). `gnokey add` prompts for a password and prints a
   24-word mnemonic — the mnemonic must be stored by Hardeymola in a
   password manager, never committed to the repo or pasted in chat logs.

   ```sh
   gnokey add aqualedger-dev
   gnokey list   # note the g1... address
   ```

2. **Fund the key** at https://faucet.gno.land (select Onyx, paste the
   `g1...` address). The web faucet is hCaptcha-protected, so this step
   needs a human in a browser. One request (100–300 GNOT) is far more
   than the deploy needs: a deploy like this locks a storage deposit of
   roughly 100 ugnot per byte of code+state (a small realm ≈ 0.3–0.5
   GNOT total cost).

3. **Confirm the balance:**

   ```sh
   gnokey query bank/balances/<g1-address> \
     -remote https://rpc.latest.testnets.gno.land:443
   ```

4. **Point the module at the address namespace** — in
   `r/aqualedger/gnomod.toml` set:

   ```toml
   module = "gno.land/r/<g1-address>/aqualedger"
   gno = "0.9"
   ```

5. **Deploy (AddPackage):**

   ```sh
   cd r/aqualedger
   gnokey maketx addpkg \
     -pkgpath "gno.land/r/<g1-address>/aqualedger" -pkgdir . \
     -gas-fee 5000ugnot -gas-wanted 5000000 \
     -chainid onyx-1 -remote https://rpc.latest.testnets.gno.land:443 \
     aqualedger-dev
   ```

   The testnet enables a new package a few seconds after `addpkg`; if a
   call fails immediately, wait and retry. If it stays unknown after a
   minute, check https://gpas.latest.testnets.gno.land for the reason.

6. **Seed the demo data** (one-shot — do it right after deploying,
   before showing the registry to anyone):

   ```sh
   gnokey maketx call \
     -pkgpath "gno.land/r/<g1-address>/aqualedger" \
     -func "SeedDemoData" \
     -gas-fee 20000ugnot -gas-wanted 20000000 \
     -chainid onyx-1 -remote https://rpc.latest.testnets.gno.land:443 \
     aqualedger-dev
   ```

   This loads 16 demo water points (10 countries), 8 breakdown
   reports, 20 quality tests (4 failed) and 2 repair proposals. It
   costs ~6.8M gas, so use the higher `-gas-wanted` above. A second
   call panics — the data can only be seeded once. The Render page
   labels the data as illustrative demo data, not real facilities.

7. **Smoke-test the repair fund** (optional, proves the escrow works
   on testnet — amounts below are testnet GNOT only):

   ```sh
   # Contribute 300000 ugnot to point 4's repair pool
   gnokey maketx call \
     -pkgpath "gno.land/r/<g1-address>/aqualedger" \
     -func "ContributeToRepair" -args 4 -send 300000ugnot \
     -gas-fee 5000ugnot -gas-wanted 5000000 \
     -chainid onyx-1 -remote https://rpc.latest.testnets.gno.land:443 \
     aqualedger-dev
   # Mark the seeded proposal (#1, cost 250000 ugnot) Funded
   gnokey maketx call \
     -pkgpath "gno.land/r/<g1-address>/aqualedger" \
     -func "MarkRepairFunded" -args 1 \
     -gas-fee 5000ugnot -gas-wanted 5000000 \
     -chainid onyx-1 -remote https://rpc.latest.testnets.gno.land:443 \
     aqualedger-dev
   # Complete it (must be called by the repairer named in the proposal;
   # the seeded proposals name the deployer as repairer)
   gnokey maketx call \
     -pkgpath "gno.land/r/<g1-address>/aqualedger" \
     -func "CompleteRepair" -args 1 \
     -gas-fee 5000ugnot -gas-wanted 5000000 \
     -chainid onyx-1 -remote https://rpc.latest.testnets.gno.land:443 \
     aqualedger-dev
   ```

   Point 4 should then show Working, pool 50000 ugnot, proposal #1
   Completed with 250000 ugnot paid.

8. **Smoke-test with real calls**, then open the live realm:

   ```sh
   gnokey maketx call \
     -pkgpath "gno.land/r/<g1-address>/aqualedger" \
     -func "RegisterWaterPoint" \
     -args "Elega Market Borehole 1" -args "Borehole" \
     -args "Elega, Abeokuta" -args "7.1667" -args "3.3500" \
     -gas-fee 2000ugnot -gas-wanted 2000000 \
     -chainid onyx-1 -remote https://rpc.latest.testnets.gno.land:443 \
     aqualedger-dev
   ```

   Live page: `https://onyx.testnets.gno.land/r/<g1-address>/aqualedger`
   Detail page for one point: `https://onyx.testnets.gno.land/r/<g1-address>/aqualedger:<id>`
   (gnoweb addresses a realm's render path after a `:`, e.g. `.../aqualedger:4`)

## Known Phase-3 needs / blockers

- **Human step:** the faucet's hCaptcha must be solved by a person in a
  browser; it cannot be scripted from this VM.
- **Key custody:** the deploy key + mnemonic must be created with
  Hardeymola present and stored by him; the VM should not be the only
  copy.
- **Networking:** verify `gnokey` can reach the Onyx RPC from the
  deployment machine early in Phase 3 (some sandboxed VMs have egress
  proxy/TLS issues with the testnet RPC). Fallback: deploy from
  Hardeymola's own machine using the commands above — code, tests and
  this runbook are machine-independent.
- **Namespace:** deployment must use the address-based namespace
  (`gno.land/r/<g1-address>/aqualedger`); named namespaces require a
  separate on-chain name registration and are not needed.
